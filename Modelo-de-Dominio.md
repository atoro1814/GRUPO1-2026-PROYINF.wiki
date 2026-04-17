!["Modelo de Dominio"](https://github.com/user-attachments/assets/0401020d-f435-4067-8b81-1d87e2d325a4)

## SUPUESTOS DEL MODELO 
Con el fin de minimizar las ambiguedades que puedan surgir, se indica lo siguiente:

- Se asume que el cliente podrá hacer solamente una solicitud a la vez, pues no se contempla el hecho de mostrar varias vistas en simultáneo como para realizar más de una solicitud.

- Se cambió la cardinalidad de la asociación Cliente-Campaña. Ahora se refleja el hecho de que un cliente PUEDA O NO haber sido influenciado a recurrir a los servicios de la plataforma mediante alguna campaña publicitaria.

- La cardinalidad de la asociación entre Solicitud-Prestamo es de esa forma, pues al someter la solicitud a la evaluación puede darse el caso de que esta sea rechazada y que en consecuencia no se proceda con un préstamo formal.

- La cardinalidad entre Prestamo - Banco Externo se explica dado que un préstamo debería poder finaciarse por una única entidad financiera. De la misma manera se explica la cardinalidad entre Procesador de Pagos Externo - Prestamo.

---

<img width="1814" height="1948" alt="Modelo de Dominio" src="https://github.com/user-attachments/assets/6f70a898-c3b6-4ee0-95e3-a11f7da314fa" />


# Fundamentación: Actualización del Modelo de Dominio (v2.0)

## Contexto y Motivación
El presente documento justifica las modificaciones realizadas al Modelo de Dominio original del "Servicio Digital de Préstamos de Consumo". 

La evolución de la arquitectura responde a la introducción de nuevos requerimientos de negocio orientados a transformar el sistema de un flujo puramente transaccional (basado en la entrada manual del usuario) a un sistema inteligente y proactivo. Los dos pilares de esta actualización son:
1. [cite_start]**Simulación y Oferta Personalizada:** Recomendación automatizada de montos y plazos[cite: 216].
2. [cite_start]**Captura Digital de Antecedentes:** Extracción automatizada de datos desde documentos adjuntos (OCR/Parsing)[cite: 247].

---

## Detalle de los Cambios Arquitectónicos

### 1. Incorporación de la Entidad `SIMULACIÓN`
* **Cambio:** Se ha agregado la entidad `SIMULACIÓN` con una relación de `1 a muchos` desde `CLIENTE`, y de `1 a 0..1` hacia `SOLICITUD`.
* **Atributos Clave Añadidos:** `Monto sugerido`, `Plazo recomendado`, `Probabilidad de aprobación`, `Modalidad (Manual/Sugerida)`.
* [cite_start]**Fundamentación:** El sistema ahora debe calcular y sugerir de forma anticipada las mejores condiciones del préstamo basándose en el historial del cliente[cite: 216]. Separar la simulación de la solicitud formal permite registrar los escenarios generados por el motor de recomendaciones antes de que exista un compromiso o evaluación de riesgo definitiva.

### 2. Creación de la Entidad `DOCUMENTO` y Actor `EXTRACTOR EXTERNO`
* **Cambio:** Se descompone la carga de antecedentes de la `SOLICITUD` en una nueva entidad `DOCUMENTO`. Se introduce un nuevo servicio externo (ej. Motor OCR) asociado a esta entidad.
* **Atributos Clave Añadidos:** `Tipo de documento` (ej. Cédula, Liquidación), `Estado de captura`, `Datos extraídos`.
* [cite_start]**Fundamentación:** El flujo requiere escanear, digitalizar y extraer datos automáticamente de los archivos subidos para autocompletar el formulario de evaluación[cite: 247]. [cite_start]Además, el sistema externo debe validar la consistencia e integridad de estos documentos[cite: 248]. Aislar el "Documento" permite gestionar el estado de su procesamiento digital de forma independiente a la Solicitud general.

### 3. Refactorización de la Entidad `SOLICITUD`
* **Cambio:** Se agregó el atributo `Modalidad de ingreso` (Autocompletado vs. Manual) a la `SOLICITUD`.
* [cite_start]**Fundamentación:** Dado que el sistema ahora maneja un flujo híbrido, es imperativo registrar a nivel de dominio si la solicitud fue completada exitosamente mediante el escaneo de documentos o si, ante una captura incompleta, requirió intervención manual del usuario para rellenar los datos faltantes[cite: 249].

---

## Impacto en el Dominio
Estos ajustes garantizan que el Modelo de Dominio sea capaz de soportar la persistencia y la lógica de negocio de un flujo asíncrono y guiado por datos. El sistema ya no asume que la información llega estructurada desde el cliente, sino que delega la responsabilidad de estructuración e inferencia al backend y sus integraciones.


