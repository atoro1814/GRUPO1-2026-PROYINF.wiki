# Proceso Descrito por el Cliente (Flujo End-to-End)

El siguiente flujo describe el ciclo de vida completo de un Préstamo de Consumo Digital desde la perspectiva del proceso de negocio, integrando tanto los requerimientos base como las nuevas capacidades de automatización e inteligencia del sistema.

### 1. Campaña Preventiva (Paso Opcional)
El proceso puede iniciar de forma proactiva mediante una **Campaña**. El sistema realiza una evaluación masiva utilizando un Modelo de Scoring para pre-aprobar montos a clientes potenciales. El cliente es notificado a través de canales digitales y puede decidir aceptar la oferta para iniciar el otorgamiento. Si el cliente no tiene oferta, puede iniciar el proceso por iniciativa propia.

### 2. Simulación Inteligente (Híbrida)
El cliente accede al simulador, el cual ahora opera en dos modalidades:
* **Modalidad Tradicional:** El cliente define manualmente el monto que necesita y elige las opciones de plazo y cuota.
* **Modalidad Personalizada (Nuevo):** El sistema actúa como un asesor. A partir de los antecedentes históricos del cliente y algunos datos ingresados manualmente (como remuneración y deudas), el sistema recomienda el monto óptimo, el plazo sugerido y calcula la probabilidad de aprobación antes de enviar la solicitud.

### 3. Solicitud con Extracción Digital Automática
Una vez simulado el crédito, el cliente avanza a la **Solicitud**. Al igual que en la simulación, existen dos modalidades:
* **Captura Digital (Nuevo):** El cliente sube sus documentos (Cédula de Identidad, liquidaciones, etc.). El sistema escanea, digitaliza y extrae la información de los documentos automáticamente para completar los datos de la evaluación. Además, el sistema valida la integridad y consistencia de dichos documentos.
* **Completado Manual / Fallback:** En caso de que la captura automática no logre extraer toda la información, el cliente puede completar manualmente los datos faltantes.
Finalmente, el sistema valida las Reglas de Admisibilidad antes de permitir el envío de la solicitud.

### 4. Evaluación de Riesgo
Con los datos y documentos capturados, se ejecuta la **Evaluación de Riesgo** para decidir la aprobación o rechazo. El sistema aplica un Modelo de Scoring analizando los antecedentes financieros del cliente junto con información consultada a fuentes externas (como DICOM o CCS). Basado en este puntaje y en las Reglas de Evaluación, el préstamo se aprueba o se rechaza.

### 5. Autenticación y Firma Digital
Si es aprobado, el cliente procede a la firma del Contrato y el Pagaré. Primero, el cliente se autentica de forma segura (mediante Biometría Facial o Clave Única). Posteriormente, se aplica una **Firma Digital Avanzada** a través de una Entidad Certificadora externa (ej. eCert).

### 6. Activación y Desembolso
Una vez firmados y validados los documentos, se realiza la **Activación**, creando la operación en el Sistema Core de la institución. Inmediatamente después, ocurre el **Desembolso**, transfiriendo los fondos de forma online a la cuenta bancaria indicada por el cliente.

### 7. Cobranza y Pago de Cuotas
Durante la vida del préstamo, el sistema gestiona la **Cobranza** notificando al cliente sobre vencimientos futuros o atrasos a través de diversos canales digitales (SMS, WhatsApp, Mail, App). El cliente realiza el **Pago de Cuotas** a través de portales de pago externos integrados (como Transbank o Servipag), tras lo cual el pago es validado según las reglas de negocio e informado al Sistema Core.

---

<img width="850" height="548" alt="imagen" src="https://github.com/user-attachments/assets/839350e8-a4f8-4344-984d-1638baad6bec" />
