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