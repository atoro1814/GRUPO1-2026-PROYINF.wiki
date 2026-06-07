# Iteración HU-10 — Carga de Antecedentes de Ingresos

## Versión anterior

**Descripción original:**
Como Cliente solicitante de un préstamo quiero subir mis últimas 3 liquidaciones de sueldo para que la aplicación extraiga y cargue mi ingreso neto promedio automáticamente para simplificar la acreditación de ingresos y agilizar la evaluación de mi capacidad de pago por parte del banco.

**Criterios de aceptación originales:**
- Dado que el cliente carga los archivos de sus últimas 3 liquidaciones, cuando el sistema procesa los documentos, entonces debe identificar y extraer el monto de "ingreso neto" o "alcance líquido" de cada uno, con la posibilidad de editar si un dato fue mal identificado.
- Dado que se han obtenido los montos individuales, cuando se genera el resumen financiero de la solicitud, entonces el sistema debe mostrar el promedio calculado de los ingresos de forma automatizada.

## Decisión: Modificar

## Justificación (Rationale)

La modificación se justifica en base a tres tipos de evidencia:

**1. Bugs detectados durante pruebas (Hito 3):**
Durante la ejecución de la colección de pruebas Postman se detectaron y corrigieron tres defectos en la implementación original:
- Orden incorrecto de validaciones en el controller: el chequeo de archivos ocurría antes del chequeo de `applicantId`, devolviendo un mensaje de error incorrecto cuando faltaba el solicitante.
- Captura estática del `income_record_id`: el test hardcodeaba el valor `'1'` en lugar de leer el ID real generado por la BD en cada ejecución, haciendo que los tests del `PATCH` fallaran en entornos limpios.
- Comparación de tipo incorrecta en el monto corregido: el campo `amount` devuelto por PostgreSQL llega como string, pero el test lo comparaba como número sin conversión previa (`parseFloat`).

Estos defectos evidencian que los criterios de aceptación originales no especificaban con suficiente precisión el comportamiento esperado del sistema ante condiciones de borde.

**2. Cambio arquitectónico posterior:**
A solicitud del equipo de frontend, el endpoint `POST /api/ocr/income` fue modificado para hacer `applicantId` opcional. Esto habilita un flujo de previsualización donde el OCR procesa los documentos y devuelve los resultados sin persistirlos, permitiendo al cliente revisar los datos antes de asociarlos a su solicitud. El flag `persisted` en la respuesta indica si los datos fueron guardados o no. Este comportamiento no estaba contemplado en los criterios de aceptación originales y debe quedar registrado en la HU.

**3. Hallazgo arquitectónico (Evaluación de Arquitectura — Hito 4):**
El análisis de arquitectura identificó que la persistencia condicional introduce un riesgo: si el frontend llama al endpoint sin `applicantId` en el flujo real, el OCR se ejecuta y el usuario confirma los resultados, pero `income` queda como `NULL` en BD sin que el sistema lo informe. Los criterios de aceptación deben reflejar explícitamente que la confirmación final requiere `applicantId` para ser válida.

## Versión actualizada (se registra en Issues y aquí)

**Descripción (sin cambios):**
Como Cliente solicitante de un préstamo quiero subir mis últimas 3 liquidaciones de sueldo para que la aplicación extraiga y cargue mi ingreso neto promedio automáticamente para simplificar la acreditación de ingresos y agilizar la evaluación de mi capacidad de pago por parte del banco.

**Criterios de aceptación actualizados:**

- Dado que el cliente carga entre 1 y 3 archivos de liquidaciones de sueldo, cuando el sistema procesa los documentos, entonces debe extraer el monto de ingreso neto de cada uno e incluir un nivel de confianza por campo (valor entre 0.0 y 1.0).

- Dado que el sistema ha procesado los documentos, cuando algún monto extraído tiene una confianza menor a 0.75, entonces ese campo debe marcarse con `needs_review: true` para que el frontend lo destaque visualmente y el cliente sea notificado de que debe revisarlo.

- Dado que el cliente detecta un monto extraído incorrectamente, cuando lo corrige manualmente, entonces el sistema debe actualizar ese registro marcándolo como corregido manualmente (`manually_corrected: true`) y recalcular el promedio de forma automática.

- Dado que el cliente desea previsualizar los resultados del OCR antes de asociarlos a su solicitud, cuando el sistema procesa los documentos sin recibir un `applicantId`, entonces debe devolver los resultados con `persisted: false` sin guardar ningún dato en la base de datos.

- Dado que el cliente confirma los datos extraídos y corregidos, cuando el sistema recibe un `applicantId` válido junto con los archivos, entonces debe persistir los registros individuales en `income_records`, calcular el promedio y actualizar el campo `income` del solicitante dentro de una transacción atómica, devolviendo `persisted: true`.

- Dado que se han persistido los montos individuales, cuando se genera el resumen financiero de la solicitud, entonces el sistema debe mostrar el promedio calculado de los ingresos de forma automatizada.

## Cambios en artefactos

| Artefacto | Cambio |
|---|---|
| `src/controllers/ocr.controller.js` | `applicantId` pasó a ser opcional; se agregó lógica de persistencia condicional y flag `persisted` en la respuesta |
| `src/models/income.model.js` | Nuevo modelo con métodos `saveMany`, `correct`, `findByApplicant` y `calculateAverage` |
| `src/models/db.model.js` | Nueva tabla `income_records` con campos `liquidacion_number`, `amount`, `confidence` y `manually_corrected` |
| `src/routes/ocr.routes.js` | Nuevas rutas `POST /api/ocr/income` y `PATCH /api/ocr/income/:id` |
| `GRUPO1-API.postman_collection.json` | 7 casos de prueba nuevos para los endpoints de HU-10; corrección de 3 bugs detectados durante ejecución |
| Documentación de Servicios (wiki) | Secciones 10 y 11 añadidas; actualización de sección 10 para reflejar persistencia condicional |

---

# Iteración HU-07 — Carga Automatizada de Datos Personales

## Versión anterior

**Descripción original:**
Como Cliente solicitante de un préstamo quiero subir una imagen de mi cédula de identidad (anverso y reverso) para que la aplicación complete mis datos personales automáticamente para agilizar el proceso de solicitud, reducir errores de digitación y evitar el ingreso manual de información.

**Criterios de aceptación originales:**
- Dado que el cliente se encuentra en el paso de identificación, cuando sube las imágenes de su cédula (anverso y reverso), entonces el sistema debe ejecutar el proceso de reconocimiento óptico de caracteres automáticamente.
- Dado que el proceso de extracción ha finalizado, cuando se detectan con éxito el Nombre, RUT y Dirección, entonces estos campos deben aparecer precargados en el formulario de la solicitud.
- Dado que un campo no fue bien identificado, cuando se suben los archivos de datos personales, entonces esos campos deben ser marcados visualmente para que el usuario sea notificado de este problema.

## Decisión: Modificar

## Justificación (Rationale)

La modificación se justifica en base a dos tipos de evidencia:

**1. Inconsistencia de umbral de confianza entre HU-07 y HU-10:**
El criterio de aceptación original de HU-07 mencionaba un umbral del 80% para marcar campos con baja confianza (implementado en el frontend como `confidence < 0.80`). Sin embargo, durante la implementación de HU-10 se definió arquitectónicamente un umbral de **0.75** como constante `CONFIDENCE_THRESHOLD` en `ocr.controller.js`, aplicado de forma consistente para ambas HUs. Mantener dos umbrales distintos para el mismo atributo de calidad en el mismo sistema es una inconsistencia que debe resolverse. El umbral de 0.75 queda como el valor canónico del sistema.

**2. Hallazgo arquitectónico — mock con valores fijos:**
El análisis de arquitectura del Hito 4 identificó que el mock de HU-07 devuelve siempre los mismos valores fijos (`fullname: "JUAN PEREZ SOTO"`, `rut: "11.111.111-1"`, `address: "AV SIEMPRE VIVA 742"` con confianzas fijas de 0.98, 0.99 y 0.65 respectivamente), a diferencia del mock de HU-10 que simula variación aleatoria de confianza. Esto limita la capacidad de probar el comportamiento del sistema ante distintos escenarios de confianza en el frontend. Los criterios de aceptación deben reflejar explícitamente que el sistema opera con datos simulados y que el campo de dirección se usa deliberadamente como caso de baja confianza para validar el marcado visual.

## Versión actualizada (se registra en Issues y aquí)

**Descripción (sin cambios):**
Como Cliente solicitante de un préstamo quiero subir una imagen de mi cédula de identidad (anverso y reverso) para que la aplicación complete mis datos personales automáticamente para agilizar el proceso de solicitud, reducir errores de digitación y evitar el ingreso manual de información.

**Criterios de aceptación actualizados:**

- Dado que el cliente se encuentra en el paso de identificación, cuando sube las imágenes de su cédula (anverso y reverso), entonces el sistema debe ejecutar el proceso de reconocimiento óptico de caracteres automáticamente y devolver los campos extraídos con su nivel de confianza individual (valor entre 0.0 y 1.0).

- Dado que el proceso de extracción ha finalizado, cuando se detectan el Nombre, RUT y Dirección, entonces estos campos deben aparecer precargados en el formulario de la solicitud.

- Dado que un campo extraído tiene una confianza menor a **0.75**, entonces ese campo debe marcarse visualmente para que el usuario sea notificado de que debe revisarlo antes de continuar. Este umbral es consistente con el definido para HU-10.

- Dado que el cliente desea corregir un campo mal identificado, cuando edita el valor manualmente, entonces el sistema debe priorizar el valor ingresado por el usuario sobre el dato extraído por el OCR.

- Dado que el servicio OCR externo no está integrado en la etapa actual de desarrollo, cuando el sistema procesa las imágenes de la cédula, entonces devuelve datos simulados con un retardo de 2 segundos, donde el campo de dirección tiene deliberadamente confianza baja (0.65) para permitir validar el comportamiento de marcado visual en el frontend.

## Cambios en artefactos

| Artefacto | Cambio |
|---|---|
| `src/controllers/ocr.controller.js` | Sin cambios en código. Se documenta explícitamente que el mock es intencional y que el campo `address` con confianza 0.65 sirve como caso de prueba de baja confianza |
| Criterios de aceptación | Umbral corregido de 80% a 75% para consistencia con HU-10; agregado criterio explícito sobre comportamiento con mock; agregado criterio de edición manual |
| Documentación de Servicios (wiki) | Sección 9 ya documenta correctamente el endpoint y sus respuestas; sin cambios requeridos |

---

# Iteración HU-06 — Notificaciones Automáticas del Proceso de Préstamo

## Versión anterior

**Descripción original**
Como cliente, quiero recibir notificaciones automáticas por correo electrónico acerca del estado de mi préstamo, para mantenerme informado sobre los avances del proceso y estar al día con los pagos y vencimientos.

**Criterios de aceptación originales:**

- Dado un cliente que ha enviado una solicitud de préstamo, cuando la solicitud cambia de estado (por ejemplo: “en evaluación”, “aprobada” o “rechazada”), entonces el sistema debe enviar automáticamente una notificación informando el nuevo estado del préstamo.
- Dado un cliente con cuotas pendientes, cuando se acerca la fecha de vencimiento (por ejemplo, 1 semana antes), entonces el sistema debe enviar un recordatorio automático indicando el monto y la fecha límite de pago.
- Dado un cliente que ha realizado un pago, cuando la transacción se confirma correctamente, entonces el sistema debe enviar una notificación confirmando el pago exitoso.
- Dado un cliente que ha finalizado el pago total del préstamo, cuando el préstamo queda completamente pagado, entonces el sistema debe enviar una notificación de cierre indicando que la deuda ha sido saldada.

## Decisión: Modificar

## Justificación (Rationale)

La modificación se fundamenta en los hallazgos de la evaluación de arquitectura (Hito 4):

**1. Hallazgo Arquitectónico — Concern 2 (Confiabilidad) y Trade-off 2 (Garantía de entrega vs. Desacoplamiento):**
El análisis arquitectónico evidenció que las notificaciones se ejecutan fuera de la transacción principal de la base de datos (usando .catch()) para proteger las operaciones de negocio críticas. Si bien esto cumple con evitar que un error de red o del proveedor de correo revierta un cambio de estado válido (ej. aprobación del préstamo), el diseño actual "ignora silenciosamente" las notificaciones fallidas.

**2. Mitigación de Riesgos:**
El riesgo identificado indica que un cliente podría avanzar en el flujo sin recibir el correo correspondiente, generando incertidumbre y posible carga al área de soporte. Para abordar completamente el Concern 2, se propuso la necesidad de incorporar una "cola de reintentos" o registrar las notificaciones pendientes para garantizar su entrega eventual. Los criterios de aceptación originales asumían un entorno ideal ("el sistema debe enviar automáticamente") y no contemplaban el manejo de fallos ni la naturaleza asíncrona de la operación impuesta por la arquitectura.

## Versión actualizada (se registra en Issues y aquí)

**Descripción (sin cambios):**
Como cliente, quiero recibir notificaciones automáticas por correo electrónico acerca del estado de mi préstamo, para mantenerme informado sobre los avances del proceso y estar al día con los pagos y vencimientos.

**Criterios de aceptación actualizados:**

- Dado un cliente que ha enviado una solicitud de préstamo, cuando la solicitud cambia de estado, entonces el sistema debe gatillar asíncronamente el envío de una notificación informando el nuevo estado del préstamo.

- Dado un cliente con cuotas pendientes, cuando se acerca la fecha de vencimiento, entonces el sistema debe gatillar un recordatorio automático indicando el monto y la fecha límite de pago.

- Dado un cliente que ha realizado un pago, cuando la transacción principal se confirma correctamente en la base de datos, entonces el sistema debe gatillar el envío de una notificación confirmando el pago exitoso.

- Dado un cliente que ha finalizado el pago total del préstamo, cuando el estado del préstamo se actualiza a cerrado, entonces el sistema debe gatillar el envío de una notificación indicando que la deuda ha sido saldada.

- Dado que el sistema intenta enviar cualquier notificación automática, cuando el servicio de correo falla o no responde, entonces la operación principal de negocio (ej. cambio de estado o registro de pago) no debe revertirse, y el sistema debe encolar o registrar la notificación como "pendiente" para ejecutar reintentos posteriores, garantizando la entrega eventual.

## Cambios en artefactos

| Artefacto | Cambio |
| ---|--- |
src/controllers/ (controladores de negocio) | Se verifica que los llamados al servicio de notificación mantengan el bloque .catch() para no bloquear la respuesta HTTP ni interrumpir transacciones.
src/services/notification.service.js | Modificación del servicio para capturar errores de envío y guardar un registro en base de datos en lugar de descartarlos silenciosamente.
src/models/notification.model.js (Nuevo/Modificado) | Creación o ajuste de la tabla/modelo para soportar estados de notificación (sent, failed, pending) y almacenar el payload del correo.
Tareas / Issues en GitHub | Se agrega tarea técnica (Spike o Task) para implementar un worker o un cron job básico que procese la cola de notificaciones pendientes/fallidas.

---


| Artefacto | Cambio |
| ---|--- |
src/controllers/admin.controller.js (o controlador de estados) | Implementación de validación de máquina de estados en el endpoint de actualización (POST /admin/status o equivalente) para rechazar transiciones hacia disbursed si no provienen de signed.
src/services/disbursement.service.js (o equivalente) | Asegurar que la actualización del estado y el registro del desembolso ocurran dentro de un bloque de transacción (BEGIN/COMMIT).
src/services/notification.service.js | Asegurar que la llamada a la notificación del depósito esté encapsulada con un .catch() fuera de la transacción principal.
Criterios de aceptación | Redacción actualizada para incluir explícitamente la validación de la transición de estado y el desacoplamiento de la notificación.

---

# Iteración HU-05 — Desembolso del Préstamo

## Versión anterior

**Descripción original:**
Como Cliente, quiero que el monto de mi préstamo aprobado sea depositado automáticamente en mi cuenta bancaria para disponer de los fondos de forma rápida y sin trámites adicionales.

**Criterios de aceptación originales:**

- Dado un cliente su solicitud de préstamo ha sido aprobada por la institución financiera, cuando se cumplen todas las condiciones, entonces el sistema inicia el proceso de transferencia bancaria al cliente.
- Dado que el desembolso ha sido iniciado, cuando la transferencia se realiza exitosamente, entonces el sistema notifica al cliente (ej. por email o SMS) sobre el depósito de los fondos.

## Decisión: Modificar

## Justificación (Rationale)

La modificación se justifica basándose en dos hallazgos críticos de la evaluación de arquitectura (Hito 4):

**1. Hallazgo Arquitectónico — Concern 2 (Confiabilidad y transiciones de estado):**
El criterio de aceptación original indica vagamente "cuando se cumplen todas las condiciones". El análisis ATAM reveló que el sistema actual posee una vulnerabilidad en la confiabilidad del flujo: el endpoint que actualiza los estados (POST /admin/status) no valida que la transición sea legal, permitiendo saltos inconsistentes. El flujo estricto definido es submitted → approved → signed → disbursed → closed. Por lo tanto, el desembolso no puede ejecutarse solo porque está "aprobado", sino que debe validar algorítmicamente que la solicitud se encuentra en el estado inmediatamente anterior válido (ej. signed o firmado).

**2. Hallazgo Arquitectónico — Trade-off 2 (Notificaciones desacopladas):**
Al igual que en otras etapas del flujo, el envío de la notificación (email o SMS) de que los fondos fueron depositados no debe comprometer la transacción principal de la base de datos. Si el proveedor de SMS/Email falla, el sistema no debe revertir el cambio de estado a disbursed ni la confirmación de la transferencia.

## Versión actualizada (se registra en Issues y aquí)

**Descripción (sin cambios):**
Como Cliente, quiero que el monto de mi préstamo aprobado sea depositado automáticamente en mi cuenta bancaria para disponer de los fondos de forma rápida y sin trámites adicionales.

**Criterios de aceptación actualizados:**

- Dado un cliente cuya solicitud de préstamo se encuentra lista para desembolso, cuando el sistema intenta iniciar el proceso de transferencia, entonces debe validar la transición de estado, asegurando que la solicitud provenga estrictamente del estado anterior requerido (ej. signed) y rechazando la operación si el estado actual es inválido.

- Dado que la validación de estado es exitosa, cuando se realiza la confirmación de la transferencia bancaria, entonces el sistema debe actualizar el estado de la solicitud a disbursed dentro de una transacción atómica en la base de datos para garantizar la consistencia.

- Dado que el sistema ha registrado el desembolso exitosamente, cuando actualiza el estado a disbursed, entonces debe gatillar la notificación al cliente (email o SMS) de forma asíncrona, asegurando que un fallo en el servicio de mensajería no revierta la operación principal de desembolso.

---

# Iteración HU-04 — Pago de Cuotas

## Versión Anterior

**Descripción original:** 
Como cliente, quiero pagar las cuotas de mi préstamo a través del portal de pagos habilitado, para mantenerme al día y evitar deudas pendientes.

**Criterios de aceptación originales:**
  - Dado un cliente que desea pagar su cuota, cuando ingresa al portal de pago y selecciona la cuota pendiente, entonces el sistema procesa la transacción y confirma el pago exitoso con un comprobante electrónico.
  - Dado un cliente que intenta realizar un pago, cuando la transacción es rechazada (por fondos insuficientes o error en el medio de pago), entonces el sistema notifica al cliente el motivo de rechazo y mantiene la cuota como pendiente.
  - Dado un cliente que completó un pago exitoso, cuando se finaliza la transacción, entonces el sistema actualiza automáticamente el estado de la cuota en su historial de pagos.

## Decisión: Modificar

## Justificación (Rationale)

La revisión del código real implementado y de las pruebas unitarias expuso brechas severas respecto de los atributos de calidad definidos:

1. **Fragilidad y Acoplamiento en Pruebas Automatizadas (Hito 3):** Al analizar `tests/test_pay_installment.py`, se evidenció que los tests dependen de IDs de registros estáticos "quemados" en el código (`cls.valid_installment_id = 12`, `cls.already_paid_id = 8`). Si la base de datos se limpia o se ejecuta en entornos de integración continua, las pruebas fallan. Esto demuestra que los criterios de aceptación no especificaban la creación o resolución dinámica de cuotas.

2. **Defecto de Atomicidad Crítico en el Controlador (Hito 4):** El método `payInstallment` en `src/controllers/applicant.controller.js` realiza múltiples mutaciones secuenciales en la base de datos: invoca `InstallmentModel.markPaid`, cuenta las cuotas restantes con `countPending`, y si llega a 0, muta el estado general del solicitante a `'closed'`. Sin embargo, **no utiliza un bloque de transacción SQL (`BEGIN/COMMIT`)**. Si la base de datos falla a mitad de la ejecución, el cliente quedará con su última cuota pagada pero con el crédito abierto eternamente.

## Versión Actualizada
**Descripción (sin cambios):** 
Como cliente, quiero pagar las cuotas de mi préstamo a través del portal de pagos habilitado, para mantenerme al día y evitar deudas pendientes.

**Criterios de aceptación actualizados:**

- Dado un cliente que solicita efectuar el pago de una cuota (`POST /pay-installment`), cuando el sistema recibe la transacción, entonces debe validar dinámicamente que el identificador existe en PostgreSQL y rechazar con un error HTTP 400 si el estado de la cuota ya figura como `'paid'`.
- Dado que un cliente realiza el pago exitoso de su cuota, cuando el sistema procesa la actualización, entonces debe marcar la cuota como pagada y validar las cuotas remanentes del solicitante de forma unificada **bajo una transacción atómica exclusiva (`BEGIN / COMMIT / ROLLBACK`)**, revirtiendo cualquier cambio parcial si ocurre una desconexión.
- Dado que un cliente paga la última cuota pendiente asociada a su crédito, cuando la cuenta de cuotas pendientes llega a cero dentro de la transacción, entonces el sistema debe actualizar de forma automática el estado global del solicitante a `'closed'`.
- Dado que el sistema guardó el pago y actualizó los estados de forma exitosa en la base de datos, cuando se emite el comprobante electrónico, entonces el sistema debe delegar el llamado asíncronamente con un aislamiento `.catch()`, previniendo que un fallo en el servicio de notificaciones altere el flujo financiero.

#### Cambios en Artefactos
| Artefacto | Cambio |
| :--- | :--- |
| `src/controllers/applicant.controller.js` | Reestructuración completa del método `payInstallment` para incorporar un cliente de conexión dedicada desde el pool que ejecute `BEGIN`, `COMMIT` y `ROLLBACK` ante fallos de integridad. |
| `tests/test_pay_installment.py` | Refactorización de la suite de pruebas unitarias en Python, sustituyendo las variables estáticas por inyecciones dinámicas de datos para garantizar la repetibilidad del test en ambientes limpios. |

---

# Iteración HU-03 — Firma Digital del Contrato

## Versión Anterior

**Descripción original:** 
Como Cliente, quiero firmar digitalmente el contrato de préstamo y el pagaré mediante firma digital avanzada, para formalizar el otorgamiento del préstamo de manera segura y con validez legal.

**Criterios de Aceptación originales:**
- Dado un Cliente que se autenticó con biometría facial o clave única, cuando accede al contrato y al pagaré, entonces el sistema le permite iniciar el proceso de firma digital avanzada.
- Dado un Cliente en proceso de firma digital, cuando completa exitosamente la firma mediante el proveedor certificado, entonces el sistema confirma que los documentos fueron firmados correctamente con un mensaje de éxito.
- Dado un Cliente que firmó sus documentos, cuando finaliza el proceso, entonces los documentos quedan almacenados en la carpeta digital de la institución y se envían al correo del cliente con un enlace para su descarga.

## Decisión : Modificar

## Justificación (Rationale)

1. **Brecha entre los Criterios Originales y la Implementación Real (MVP):** Los criterios de aceptación iniciales exigían integraciones de alta complejidad legal y biométrica (biometría facial, clave única, almacenamiento físico de archivos PDF certificados). Sin embargo, el código del controlador real en `src/controllers/applicant.controller.js` revela que el sistema se encuentra en etapa de Producto Mínimo Viable (MVP), donde la firma digital se simula a nivel lógico a través de un cambio de estado en la columna de control (`ApplicantModel.updateStatus(applicantId, 'signed')`). Los criterios deben sincerar esta restricción técnica.

2. **Formalización de la Máquina de Estados de Negocio:** El código implementado cuenta con una excelente validación arquitectónica: `if (!applicant || applicant.status !== 'approved') return res.status(400)`. Esta regla de negocio crítica que impide que un cliente firme un crédito rechazado o inexistente debe ser plasmada de manera oficial en los criterios de aceptación para mantener la trazabilidad de los requerimientos.

## Versión Actualizada

**Descripción (sin cambios):** 
Como Cliente, quiero firmar digitalmente el contrato de préstamo y el pagaré mediante firma digital avanzada, para formalizar el otorgamiento del préstamo de manera segura y con validez legal.

**Criterios de aceptación actualizados:**

- Dado un cliente que solicita iniciar el proceso de firma digital (`POST /sign`), cuando el sistema procesa la petición, entonces debe validar de forma estricta en la base de datos que la solicitud se encuentra en estado `'approved'`, bloqueando la operación con un código de error 400 si el crédito está en cualquier otro estado.

- Dado que los servicios externos de firmas notariales avanzadas y biometría no están acoplados en esta fase de desarrollo (MVP), cuando el cliente confirma la aceptación del contrato en el portal, entonces el sistema simulará la formalización legal actualizando atómicamente el estado del solicitante a `'signed'`.

- Dado que la firma lógica se registra correctamente en PostgreSQL, cuando el sistema dispara la notificación de confirmación, entonces debe invocar al servicio de mensajería de forma asíncrona mediante un manejador `.catch()`, asegurando que la validez del estado firmado no dependa de la disponibilidad del servidor de correos.

## Cambios en Artefactos

| Artefacto | Cambio |
| :--- | :--- |
| `src/controllers/applicant.controller.js` | Sin modificaciones funcionales en código, ya que la validación de estado preexistente se alinea con la arquitectura, pero se actualiza su documentación interna y mapeo de requerimientos. |
| Criterios de aceptación | Redacción corregida por completo para sincerar el alcance del MVP, formalizar la restricción de estados previos (`'approved'`) y reflejar el desacoplamiento de notificaciones. |

# Iteración HU-02 — Completar Solicitud de Préstamo

## Versión anterior

**Descripción original:**
Como Cliente, quiero ingresar mis antecedentes personales y adjuntar la documentación requerida, para poder completar correctamente la solicitud de préstamo.

**Criterios de aceptación originales:**

- Dado un cliente que accede al formulario de solicitud, cuando ingresa sus datos personales obligatorios (ej. nombre, RUT, correo), entonces el sistema los guarda y valida que no falte información requerida.
- Dado un cliente que está completando la solicitud, cuando adjunta los documentos requeridos, entonces el sistema los almacena correctamente y confirma su carga con un mensaje de éxito.
- Dado un cliente que completó el formulario y subió sus documentos, cuando intenta enviar la solicitud, entonces el sistema valida las reglas de admisibilidad antes de permitir el envío.

## Decisión: Modificar

## Justificación (Rationale)

La modificación se justifica en base a dos tipos de evidencia:

**1. Resultados de pruebas (Hito 3) — ambigüedad en el criterio de admisibilidad:**
Las pruebas implementadas en `tests/test_apply_loan.py` validaron dos casos: éxito con plazo mínimo (meses = 1, valor límite inferior) y rechazo por RUT duplicado (HTTP 400). El tercer criterio original menciona "reglas de admisibilidad" sin especificar cuáles. En la implementación real, la única regla de admisibilidad activa en `POST /apply` es la **unicidad del RUT**: si el RUT ya existe en la tabla `applicants`, se rechaza con `400 Bad Request`. No existe integración con servicios externos de scoring, DICOM ni validación de ingresos mínimos en este endpoint. Esta ambigüedad puede llevar a interpretar que el sistema valida más de lo que realmente hace, generando expectativas incorrectas.

**2. Hallazgo arquitectónico (Hito 4 — Concern 1, Concern 2 y Trade-off 1):**
El análisis ATAM identificó dos hallazgos relevantes para HU-02. Primero, el endpoint `POST /apply` acepta cualquier RUT sin verificar la identidad del solicitante: no existe autenticación previa que confirme que quien envía el formulario es el titular del RUT ingresado. Esto constituye el Trade-off 1 documentado (Simplicidad de autenticación vs. Seguridad). Segundo, la creación de la solicitud es atómica: el controlador ejecuta la inserción del solicitante, sus documentos y su calendario de cuotas dentro de una transacción PostgreSQL (`BEGIN / COMMIT / ROLLBACK`), garantizando que no existan solicitudes en estado parcial ante un fallo. Este comportamiento correcto no estaba reflejado explícitamente en los criterios originales y debe quedar documentado.

## Versión actualizada (se registra en Issues y aquí)

**Descripción (sin cambios):**
Como Cliente, quiero ingresar mis antecedentes personales y adjuntar la documentación requerida, para poder completar correctamente la solicitud de préstamo.

**Criterios de aceptación actualizados:**

- Dado un cliente que accede al formulario de solicitud (`POST /apply`), cuando ingresa sus datos personales, entonces el sistema valida que los campos obligatorios estén presentes (nombre completo, RUT, correo electrónico, monto y plazo en meses) y rechaza la solicitud con HTTP 400 si alguno falta.
- Dado un cliente que intenta enviar una solicitud, cuando el sistema detecta que ya existe un registro con el mismo RUT en la base de datos, entonces rechaza el envío con HTTP 400 y el mensaje "Ya existe una solicitud con este RUT". Esta es la regla de admisibilidad implementada en el MVP; la validación de ingresos mínimos, scoring y consulta a DICOM quedan pendientes para etapas posteriores.
- Dado un cliente que adjunta documentos al formulario, cuando envía la solicitud exitosamente, entonces el sistema almacena los archivos como `BYTEA` en la tabla `documents` de PostgreSQL, asociados al solicitante creado.
- Dado que el sistema recibe una solicitud válida, cuando procesa el envío, entonces crea el solicitante, persiste sus documentos y genera su calendario de cuotas dentro de una **transacción atómica** (`BEGIN / COMMIT / ROLLBACK`), garantizando que ningún registro parcial quede en la base de datos ante un fallo durante el proceso.
- Dado que no existe autenticación de identidad en la etapa actual de desarrollo (Trade-off 1 documentado en la Evaluación de Arquitectura), cuando un cliente envía su solicitud, entonces el sistema confía en los datos ingresados sin verificar que el RUT pertenece al solicitante; esta limitación de seguridad debe resolverse antes del despliegue en producción mediante la implementación de JWT o equivalente.

## Cambios en artefactos

| Artefacto | Cambio |
|-----------|--------|
| `src/controllers/applicant.controller.js` | Sin cambios en código. Se documenta que la transacción `BEGIN/COMMIT/ROLLBACK` ya presente en el método `apply` cubre correctamente la atomicidad de la operación. |
| `tests/test_apply_loan.py` | Sin cambios. Los tests existentes (`test_apply_success_min_months`, `test_apply_error_duplicate_rut`) validan el flujo exitoso y la regla de admisibilidad de RUT único. |
| Criterios de aceptación | Actualizados: enumeración explícita de campos obligatorios; especificación de la única regla de admisibilidad activa en MVP (RUT único); agregado criterio de atomicidad transaccional; documentada la limitación de seguridad por ausencia de autenticación de identidad con referencia al Trade-off 1 del ATAM. |
| Documentación de Servicios (wiki) | La sección "2. Envío de Solicitud de Préstamo (HU-02)" ya documenta correctamente el endpoint; sin cambios requeridos. |


# Iteración HU-01 — Simulación de Préstamo

## Versión anterior

**Descripción original:**
Como Cliente, quiero simular distintos escenarios y condiciones de un préstamo para conocer sus características y elegir la opción que mejor se adapte a mis necesidades.

**Criterios de aceptación originales:**

- Dado un cliente que ingresa al simulador de préstamos, cuando selecciona un monto, plazo y tasa de interés, entonces el sistema muestra el detalle del préstamo (cuota mensual, total a pagar, intereses).
- Dado un cliente que ya generó una simulación, cuando modifica alguna condición (ej. el plazo), entonces el sistema recalcula automáticamente las nuevas condiciones del préstamo.
- Dado un cliente que está en el simulador, cuando compara distintos escenarios, entonces el sistema permite visualizar al menos dos opciones lado a lado para facilitar la elección.
- Dado un cliente que obtiene una simulación válida, cuando decide continuar, entonces el sistema lo lleva directamente al proceso de solicitud del préstamo.

## Decisión: Modificar

## Justificación (Rationale)

La modificación se justifica en base a dos tipos de evidencia:

**1. Brecha entre criterio original e implementación real — tasa de interés:**
El criterio original menciona que el cliente "selecciona un monto, plazo y **tasa de interés**". Sin embargo, la implementación actual en `public/index.html` define la tasa como una constante fija (`const rate = 0.015`) y la muestra al usuario únicamente como dato informativo ("Tasa de interés fija: 1.5%"). El cliente no puede modificarla. Este comportamiento responde a una decisión de arquitectura y negocio del MVP: la institución define una tasa única para el producto, por lo que no tiene sentido que el usuario la configure. El criterio debe actualizarse para reflejar que la tasa es fija y conocida, no un parámetro seleccionable.

**2. Ausencia de pruebas automatizadas — HU puramente de frontend:**
El Hito 3 produjo casos de prueba únicamente para endpoints backend (`/apply`, `/pay-installment`). HU-01 no generó ningún test porque su implementación es íntegramente client-side (JavaScript en el navegador, sin endpoint de backend). El "Diseño de Casos de Prueba Unitarios" de la wiki no incluye HU-01. Los criterios deben reconocer explícitamente que la lógica de cálculo reside en el frontend y no en un servicio backend, lo que implica que su validación es responsabilidad de pruebas de interfaz (no de las pruebas de API del proyecto).

## Versión actualizada (se registra en Issues y aquí)

**Descripción (sin cambios):**
Como Cliente, quiero simular distintos escenarios y condiciones de un préstamo para conocer sus características y elegir la opción que mejor se adapte a mis necesidades.

**Criterios de aceptación actualizados:**

- Dado un cliente que ingresa al simulador de préstamos, cuando selecciona un monto y un plazo, entonces el sistema calcula y muestra en tiempo real la cuota mensual y el total a pagar, aplicando la tasa de interés fija institucional del 1.5% mensual (tasa no configurable por el usuario).
- Dado un cliente que ya generó una simulación, cuando modifica el monto o el plazo, entonces el sistema recalcula automáticamente las nuevas condiciones del préstamo sin necesidad de recargar la página.
- Dado un cliente que está en el simulador, cuando guarda un escenario, entonces el sistema permite visualizar y comparar hasta dos opciones simultáneamente lado a lado, mostrando para cada una el monto, plazo, cuota mensual y total a pagar.
- Dado un cliente que obtiene una simulación válida, cuando decide continuar con ella, entonces el sistema transfiere automáticamente el monto y el plazo seleccionados al formulario de solicitud y lo lleva directamente al paso de completar la solicitud (HU-02).
- Dado que la lógica de simulación se ejecuta íntegramente en el navegador del cliente (`public/index.html`), entonces no existe un endpoint de backend asociado a esta HU y su validación queda fuera del alcance de las pruebas de API del proyecto.

## Cambios en artefactos

| Artefacto | Cambio |
|-----------|--------|
| `public/index.html` | Sin cambios en código. Se documenta explícitamente que `const rate = 0.015` es la tasa fija institucional y que la lógica de cálculo (`calculateScenario`) es client-side. |
| Criterios de aceptación | Eliminada la referencia a "selecciona una tasa de interés" reemplazada por "tasa fija institucional del 1.5% mensual"; agregado criterio explícito sobre arquitectura frontend-only y su implicancia para las pruebas. |

---

