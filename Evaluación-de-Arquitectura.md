## Metodología

La evaluación se realizó aplicando los principios del método ATAM (Architecture Tradeoff Analysis Method), identificando los *concerns* más relevantes del cliente, analizando cómo el diseño actual los aborda y determinando los *trade-offs* y riesgos asociados.

---

## 1. Concerns, Atributos de Calidad y Decisiones de Arquitectura

### Concern 1 — Seguridad y confidencialidad de datos sensibles

**Descripción:** El sistema procesa y almacena información altamente sensible: RUTs, correos electrónicos, montos de ingresos, imágenes de cédulas de identidad y liquidaciones de sueldo. Desde la perspectiva del cliente (el banco), una filtración de estos datos implica consecuencias legales bajo la Ley 19.628 de Protección de Datos Personales, pérdida de confianza del cliente final y daño reputacional irreparable.

**Atributo de calidad impactado:** Seguridad (confidencialidad, integridad).

**Decisiones de arquitectura relacionadas:**
- Los documentos adjuntos (cédulas, liquidaciones) se almacenan como `BYTEA` directamente en PostgreSQL, centralizando el acceso y evitando exposición en el sistema de archivos del servidor.
- La separación en capas MVC limita el acceso directo a la BD: solo los modelos interactúan con PostgreSQL, reduciendo la superficie de ataque.
- No existe actualmente autenticación por token (JWT u OAuth). El endpoint `/login` devuelve los datos del usuario directamente sin establecer una sesión segura.

---

### Concern 2 — Confiabilidad del flujo de solicitud

**Descripción:** El proceso de solicitud de préstamo sigue un flujo estrictamente encadenado: `submitted → approved → signed → disbursed → closed`. Cada transición depende del estado anterior. Si una operación falla a mitad de camino (por ejemplo, se insertan las cuotas pero falla la notificación), la solicitud puede quedar en un estado inconsistente, lo que requeriría intervención manual y generaría desconfianza en el sistema.

**Atributo de calidad impactado:** Confiabilidad (reliability), consistencia de datos.

**Decisiones de arquitectura relacionadas:**
- Las operaciones críticas que involucran múltiples tablas (creación de solicitante + documentos + cuotas en `/apply`; inserción de liquidaciones + actualización de income en `/api/ocr/income`) se ejecutan dentro de transacciones PostgreSQL con `BEGIN / COMMIT / ROLLBACK`, garantizando atomicidad.
- Las notificaciones se crean fuera de la transacción principal con `.catch()` para que un fallo en la notificación no revierta una operación de negocio exitosa. Esto es una decisión explícita de priorizar la confiabilidad del flujo sobre la garantía de notificación.

---

### Concern 3 — Precisión del OCR y calidad del dato de entrada

**Descripción:** El sistema basa una decisión financiera crítica —la evaluación de capacidad de pago del cliente— en datos extraídos automáticamente por OCR desde documentos PDF. Si el ingreso promedio extraído es incorrecto y no se detecta ni corrige, el banco puede aprobar un préstamo basado en información errónea, asumiendo un riesgo crediticio no evaluado correctamente.

**Atributo de calidad impactado:** Exactitud (accuracy), modificabilidad.

**Decisiones de arquitectura relacionadas:**
- Cada campo extraído por OCR incluye un nivel de `confidence` (0.0 a 1.0). Los campos con confianza menor a 0.75 se marcan con `needs_review: true`, transfiriendo la responsabilidad de validación al usuario antes de que el dato se persista definitivamente.
- El campo `manually_corrected` en `income_records` registra si un monto fue corregido por el usuario, dejando trazabilidad para que el ejecutivo (HU-11) distinga entre datos OCR originales y datos intervenidos manualmente.
- El servicio OCR externo aún no está integrado (se simula). Esto implica que la confiabilidad real del dato de entrada es desconocida hasta que se conecte un proveedor real (ej. AWS Textract, Google Vision).

---

## 2. Diseño y Requisitos Derivados de los Concerns

### Concern 1 — Seguridad

**Cómo el diseño actual lo aborda:**
La centralización de datos en PostgreSQL y la separación MVC reducen la superficie de exposición. Los documentos no quedan en el sistema de archivos del servidor, lo que elimina el riesgo de acceso directo por rutas de archivos.

**Qué cambios haría falta para abordarlo completamente:**
- **Autenticación con token:** El endpoint `/login` actualmente devuelve todos los datos del usuario sin establecer una sesión. Sería necesario implementar JWT para que cada request posterior se valide con un token firmado, evitando que cualquier cliente conozca el ID de otro solicitante y acceda a sus datos via `GET /applicant/:id`.
- **Cifrado de documentos en reposo:** Los archivos almacenados como `BYTEA` en PostgreSQL no están cifrados. Para datos de esta sensibilidad, se debería aplicar cifrado a nivel de columna o usar un servicio de almacenamiento con cifrado gestionado.
- **HTTPS obligatorio:** En el entorno Docker actual no hay capa TLS. En producción, todas las comunicaciones deberían forzarse sobre HTTPS.

**Escenario QAS:**
| Componente | Descripción |
|---|---|
|**Fuente de estímulo**| Un usuario solicitante malintencionado o un atacante externo |
|**Estímulo**| Intenta acceder a los datos sensibles de otra postulación modificando manualmente el parámetro del ID numérico en la URL del endpoint `GET /applicant/:id`|
|**Entorno**| Sistema operando en producción bajo condiciones normales de ejecución|
|**Artefacto**| El controlador de solicitantes (`applicant.controller.js`), el enrutador (`applicant.routes.js`) y la tabla `applicants` de PostgreSQL|
|**Respuesta**| El sistema procesa la solicitud, pero debido a la falta de un token de sesión firmado (JWT), es incapaz de validar si el solicitante es el dueño legitimo de esos datos. Actualmente, el diseño responde devolviendo toda la información personal, cuotas y notificaciones asociadas a ese ID aleatorio|
|**Medida de respuesta**| **Fallo en el atributo de seguridad:** El sistema expone la confidencialidad de los datos. Para mitigar este gap en la arquitectura, la medida esperada tras implementar los cambios sugeridos (JWT) debe ser del 0% de solicitudes expuestas a usuarios no autorizados y el rechazo de petición con un error `403 Forbidden` en menos de 1 segundo|

### Concern 2 — Confiabilidad

**Cómo el diseño actual lo aborda:**
El uso de transacciones en las operaciones críticas garantiza que no existan estados parciales en la BD. La separación de notificaciones fuera de la transacción es una decisión correcta que evita que fallos en sistemas periféricos afecten el flujo principal.

**Qué cambios haría falta para abordarlo completamente:**
- **Validación de transiciones de estado:** Actualmente `POST /admin/status` acepta cualquier string como `status`, sin validar que la transición sea legal (por ejemplo, pasar de `closed` a `approved`). Sería necesario implementar una máquina de estados que rechace transiciones inválidas.
- **Reintentos para notificaciones:** Las notificaciones fallidas se ignoran silenciosamente. Para un sistema bancario, sería preferible una cola de reintentos (ej. con un worker o una tabla de notificaciones pendientes) que garantice la entrega eventual.

**Escenario QAS:**
|Componente | Descripción|
|---|---|
|**Fuente del estímulo**| El propio sistema o un evento del usuario|
|**Estímulo**| El servicio de correo electrónico o el proveedor de mensajería externo se cae o arroja un `timeout` justo en el momento en que se confirma el pago de una cuota (`payInstallment`) o se aprueba un estado|
|**Entorno**| Sistema operando en producción bajo una carga normal de usuarios|
|**Artefacto**| El controlador de solicitantes (`applicant.controller.js`), el servicio de mensajería (`notificaction.service.js`) y la tabla `notifications` de PostgreSQL|
|**Respuesta**| Gracias al aislamiento con `.catch()`, la transacción principal de la base de datos no se cae y el pago de la cuota se registra con éxito. Sin embargo, el fallo de proveedor de correos es capturado de manera silenciosa: el sistema continúa la ejecución sin alerta al administrados y el cliente nunca recibe la información de su pago, quedando a ciegas sobre el estado de su transacción|
|**Medida de respuesta**| **Fallo parcial en la confiabilidad de entrega:** Integridad de datos en la BD del 100% (evitando estados inconsistentes), pero con un 100% de pérdida del mensaje de notificación afectado. Para mitigar este gap tras los cambios sugeridos, la medida esperada es que el sistema encole automáticamente la notificación fallida en estado 'pending' para reintentos automáticos posteriores en menos de 5 minutos|

### Concern 3 — Precisión del OCR

**Cómo el diseño actual lo aborda:**
El sistema implementa una capa de control de calidad a través del umbral de confianza y la posibilidad de corrección manual antes de persistir los datos. La trazabilidad via `manually_corrected` permite auditoría posterior.

**Qué cambios haría falta para abordarlo completamente:**
- **Integración con servicio OCR real:** La simulación actual genera valores aleatorios, lo que hace imposible validar el comportamiento real del sistema. La integración con un proveedor externo es condición necesaria para que HU-07 y HU-10 cumplan sus criterios de aceptación en un entorno de producción.
- **Validación de formato de campos extraídos:** El OCR podría devolver un RUT con formato incorrecto o un monto con caracteres no numéricos. Actualmente no hay validación del contenido extraído antes de persistirlo.

**Escenarios QAS:**

| Componente | Descripción|
|---|---|
|**Fuente de estímulo**| El cliente solicitante al interactuar con el frontend|
|**Estímulo**| El usuario sube un liquidación de sueldo dañada o con tipografía inusual mediante el endpoint `POST /api/ocr/income`. Además, el frontend comete el error de invocar la ruta omitiendo el parámetro `applicantId` en el flujo definitivo
|**Entorno**| Sistema operando en el entorno Docker bajo el flujo real de postulación financiera|
|**Artefacto**| El controlador de OCR (`ocr.controller.js`), el modelo de ingresos (`income.model.js`) y la tabla `applicants` de PostgreSQL|
|**Respuesta**| El motor de OCR procesa el documento y, al no contar con un validador de formato nativo posterior, lee un valor alfanumérico erróneo o un RUT corrupto. Adicionalmente, al no recibir el `applicantId`, el backend calcula el promedio financiero y responde con un código de éxito `200 OK`, pero la base de datos ignora la persistencia de forma silenciosa, dejando la solicitud con el campo `income` en `NULL` sin alertar al usuario|
|**Medida de respuesta**|**Fallo crítico en la exactitud (Accuracy) e Integridad:** Los datos financieros no se guardan en la base de datos a pesar de que el sistema emitió una respuesta exitosa. Para mitigar este gap arquitectónico antes del despliegue en producción, la medida esperada tras aplicar las validaciones sugeridas es que el backend rechace la confirmación final si detecta formatos corruptos o si el `applicantId` está ausente en el flujo definitivo, impidiendo que el registro quede en `NULL`|

---

## 3. Trade-offs y Riesgos

### Trade-off 1 — Simplicidad de autenticación vs. Seguridad

**Descripción:** Se optó por un mecanismo de login mínimo (búsqueda por RUT sin sesión) para simplificar el desarrollo en etapa de prototipo. Esto acelera el desarrollo y reduce la complejidad del frontend, pero deja el sistema sin control de acceso real.

**Riesgo asociado:** Cualquier usuario que conozca el ID numérico de otro solicitante puede acceder a todos sus datos personales, cuotas y notificaciones a través de `GET /applicant/:id`. En un entorno de producción esto constituye una vulnerabilidad crítica.

---

### Trade-off 2 — Notificaciones desacopladas del flujo principal vs. Garantía de entrega

**Descripción:** Las notificaciones se crean fuera de la transacción principal para no comprometer la operación de negocio ante un fallo periférico. Esto prioriza la confiabilidad del flujo sobre la garantía de notificación.

**Riesgo asociado:** Un cliente podría completar exitosamente una etapa del proceso (firma, pago, desembolso) sin recibir la notificación correspondiente, lo que genera incertidumbre sobre el estado de su solicitud y potencialmente aumenta la carga de soporte del banco.

---

### Trade-off 3 — OCR simulado vs. Validación real del flujo

**Descripción:** Mantener el OCR simulado durante el desarrollo permite avanzar en el resto del flujo sin depender de un servicio externo de pago, reduciendo costos y complejidad en etapa de prototipo.

**Riesgo asociado:** El comportamiento simulado (confianza aleatoria entre 0.60 y 1.00, montos aleatorios entre $600.000 y $900.000) no representa la variabilidad real de documentos de identidad y liquidaciones. Cuando se integre el servicio real, el sistema podría comportarse de formas no anticipadas: campos no encontrados, formatos inesperados, timeouts, o tasas de error superiores al umbral definido. Esto podría requerir ajustes significativos en la lógica de procesamiento y en el umbral de confianza.

---

### Trade-off 4 — Persistencia condicional en OCR de ingresos vs. Integridad del MVP

**Descripción:** A solicitud del equipo de frontend, el endpoint `POST /api/ocr/income` fue modificado para hacer `applicantId` opcional, permitiendo previsualización de resultados OCR sin persistir datos. Esto mejora la experiencia de usuario en el flujo de modo automático.

**Riesgo asociado:** Si el frontend llama al endpoint sin `applicantId` en el flujo real de solicitud, el OCR se ejecuta, el usuario ve y confirma los resultados, pero los datos nunca se guardan en BD. La solicitud quedaría con `income = NULL` sin que el usuario ni el sistema lo detecten, ya que el endpoint devuelve `200 OK` en ambos casos. Este riesgo es controlado en tanto el OCR permanezca simulado y el equipo esté alineado, pero debe resolverse antes de conectar un servicio OCR real.