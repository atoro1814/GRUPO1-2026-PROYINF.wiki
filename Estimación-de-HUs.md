## Definición de la escala de Story Points

Usamos una escala basada en la secuencia de Fibonacci (1, 2, 3, 5, 8). 
Los puntos representan **esfuerzo relativo**, considerando trabajo, complejidad técnica y nivel de incertidumbre.

| Puntos | Definición en nuestro proyecto |
| :---: | :--- |
| **1** | Historia **mínima**. Cambios muy acotados en una sola parte del sistema (solo frontend *o* solo backend), sin lógica nueva relevante ni impacto en otros módulos. Riesgo prácticamente nulo. |
| **2** | Historia **simple**. Implementa una funcionalidad clara en una capa (o una integración muy directa), reutilizando patrones que ya tenemos. Poca complejidad, dependencias limitadas y bajo riesgo. |
| **3** | Historia de **complejidad media**. Involucra coordinación entre frontend y backend, o varias validaciones, pero usando tecnologías y patrones que el equipo ya conoce. Puede requerir varias tareas y el riesgo es moderado. |
| **5** | Historia **compleja**. Afecta a varias partes del sistema (frontend, backend, datos, flujos de usuario), o requiere refinar diseño/API, pruebas más extensas y manejo de casos borde. Tiene más dependencias y puede tomar varios días de trabajo de una persona. |
| **8** | Historia **muy grande o muy incierta**. Integra servicios externos, flujo crítico de negocio o reglas complejas. Tiene alta incertidumbre técnica o funcional. Probablemente convenga dividirla en historias más pequeñas, pero si se mantiene unida, la marcamos con este valor. |

### Estimación de HUs con escala de Story Points

| HU | Puntos | Justificación resumida |
| --- | :---: | --- |
| HU-07: Carga Automatizada de Datos Personales | **8** | Historia grande que combina subida de PDFs de CI, integración con sistema de verificación/extracción de datos, manejo de niveles de confianza y visualización de datos personales. Toca frontend, backend y un servicio externo con alta incertidumbre. |
| HU-08: Verificación de Datos Extraídos | **3** | Historia de complejidad media centrada en mostrar los datos ya extraídos, indicar visualmente su estado y controlar la confirmación del usuario. Reutiliza datos existentes y tiene poco riesgo técnico. |
| HU-09: Edición de Datos Extraídos Incorrectamente | **3** | Historia de complejidad media que permite editar campos precargados y guardar los cambios antes de confirmar la solicitud. Involucra lógica de formulario y actualización de datos, con tecnologías conocidas y riesgo moderado. |
| HU-10: Carga de Antecedentes de Ingresos | **8** | Historia grande que incluye subida de hasta 3 PDFs de liquidaciones, integración con OCR de ingresos, extracción de campos específicos, cálculo del ingreso promedio y verificación por parte del usuario. Alta complejidad y dependencia de un servicio externo. |
| HU-11: Revisión de Solicitud Automatizada | **5** | Historia compleja que extiende la vista de detalle de la solicitud para mostrar una sección de captura automatizada, distinguiendo entre datos OCR y corregidos manualmente, y dando acceso a documentos originales. Afecta varias capas del sistema, pero con menos incertidumbre que las HUs de carga + OCR. |



### HU de mayor prioridad: HU-07 — Carga Automatizada de Datos Personales

Seleccionamos la HU-07 como la historia de mayor prioridad para este hito porque representa el inicio del flujo principal del sistema: el ingreso de datos personales del cliente solicitante de un préstamo.

Sin esta HU, el usuario debe ingresar toda su información manualmente, lo que hace el proceso más lento, más propenso a errores de digitación y aumenta la probabilidad de abandono temprano. En cambio, al permitir la carga automatizada de datos desde la cédula de identidad, el sistema:

- Reduce de forma significativa el esfuerzo inicial del cliente.
- Alinea directamente con el objetivo del proyecto de automatizar y agilizar la solicitud de crédito.
- Entrega al banco datos personales más consistentes, facilitando las etapas posteriores de validación y evaluación.

Además, varias de las otras HUs definidas (verificación y edición de datos extraídos, revisión por parte del ejecutivo) dependen conceptualmente de que exista primero una carga automatizada razonablemente confiable de los datos personales. Por esto, consideramos que implementar HU-07 aporta el mayor valor al MVP en esta etapa del proyecto.


### Descomposición en tareas — HU-07

- [ ] **T1 – Diseño de la vista de carga de CI**
  - Diseñar la pantalla o sección donde el cliente sube el anverso y reverso de la cédula (formato PDF).
  - Definir mensajes de ayuda y validaciones básicas (tamaño, formato).

- [ ] **T2 – Implementar subida de archivos en frontend**
  - Implementar los campos de subida de archivos (anverso y reverso).
  - Manejar estados básicos: sin archivo, archivo seleccionado, error de validación.
  - Mostrar nombre del archivo seleccionado.

- [ ] **T3 – Endpoint/backend para recibir y enviar archivos al sistema de verificación**
  - Crear o adaptar el endpoint que reciba los PDFs de la CI.
  - Desde el backend, llamar al sistema de verificación / OCR de identidad.
  - Manejar errores de respuesta del servicio externo (timeout, error, formato no válido).

- [ ] **T4 – Procesamiento de la respuesta del OCR**
  - Mapear los campos devueltos por el OCR a los datos personales requeridos (Nombre completo, RUT, etc.).
  - Incorporar el nivel de confianza entregado por el OCR en cada campo.
  - Definir qué se considera “alto nivel de confianza” y qué queda marcado para revisión.

- [ ] **T5 – Mostrar datos personales precargados en la UI**
  - Mostrar en la interfaz los datos personales extraídos desde la CI.
  - Marcar visualmente los campos con baja confianza para que el usuario sepa que debe revisarlos con más atención.

- [ ] **T6 – Guardar datos personales en el sistema**
  - Persistir los datos personales extraídos (y sus niveles de confianza) en el modelo de la solicitud.
  - Asegurar que esta información quede disponible para las etapas de verificación y edición (otras HUs).

- [ ] **T7 – Pruebas y ajustes**
  - Probar el flujo completo con distintos archivos de CI.
  - Verificar el comportamiento ante errores del OCR y archivos no válidos.
  - Ajustar mensajes de error y textos de ayuda según sea necesario.