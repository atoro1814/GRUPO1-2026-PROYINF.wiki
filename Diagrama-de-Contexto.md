
<img width="2012" height="1130" alt="DibujoV2" src="https://github.com/user-attachments/assets/1704a869-6685-4859-83fb-e8bf056d212c" />

---

# Actualización (Hito 2 - 2026.01)
Las actualizaciones reflejan el cambio en las fronteras del sistema introducido por los nuevos requerimientos. El sistema deja de ser un receptor pasivo de información y pasa a requerir integraciones tempranas para nutrir su motor de recomendaciones, así como nuevos servicios externos para automatizar el procesamiento de documentos adjuntos.

---

<img width="1791" height="1081" alt="DCV2 0 1 drawio" src="https://github.com/user-attachments/assets/43283e50-46b0-485a-8308-822095f43907" />

---

## Detalle de los Cambios Arquitectónicos

### 1. Incorporación de Nuevo Actor: `Servicio de Digitalización y Extracción de Datos (OCR)`
* **Cambio:** Se agrega un nuevo sistema externo encargado de procesar los documentos aportados por el usuario.
* **Flujo de Salida (Sistema -> Actor):** El sistema envía los archivos crudos subidos por el cliente (imágenes o PDFs de cédula de identidad, liquidaciones de sueldo, etc.).
* **Flujo de Entrada (Actor -> Sistema):** El actor devuelve los datos estructurados extraídos de los documentos y el resultado de la validación de integridad y consistencia.
* **Fundamentación:** Para cumplir con el requerimiento de "Captura Digital de Antecedentes" y reducir el ingreso manual y los errores de digitación, el sistema central delega el procesamiento de imágenes y la extracción de texto a un servicio especializado. Esto define una nueva frontera de integración obligatoria durante el proceso de Solicitud.

### 2. Modificación de Interacción: `Entidades Externas de Información Crediticia`
* **Cambio:** Se amplía el momento y el propósito con el que el sistema interactúa con este actor (ej. Equifax/DICOM, CCS).
* **Fundamentación:** En el flujo original, la consulta a estas entidades operaba casi exclusivamente durante la etapa de "Evaluación de Riesgo", una vez que la solicitud ya estaba formalmente ingresada. Con el nuevo requerimiento de "Simulación y Oferta Personalizada", el sistema debe invocar el flujo de *Pedir Antecedentes del Cliente* de manera anticipada (durante la simulación). Esto es indispensable para conocer el comportamiento histórico y la deuda financiera del cliente antes de generar la oferta preaprobada, el monto óptimo y calcular la probabilidad de éxito.

