# Documentación de Servicios (API)

Esta página documenta la API RESTful para el prototipo de Préstamos de Consumo Digitales. Los servicios aquí descritos son la contraparte "backend" de las funcionalidades presentadas en el prototipo `index.html`.

---

## 1. Simulación de Préstamo

Este servicio se encarga de calcular los detalles de un préstamo basándose en el monto y el plazo proporcionados por el cliente en la vista de simulación.

* **Endpoint:** `/api/simulaciones`
* **Verbo HTTP:** `POST`
* **Descripción:** Recibe un monto y un plazo, y devuelve la cuota mensual calculada, el total a pagar y el total de intereses.

### Entrada (Request Body)

El cliente (prototipo `index.html`) debe enviar un objeto JSON con el monto y el plazo.

**Ejemplo de Request:**
```json
{
  "monto": 1000000,
  "plazo": 24
}
```



### Salida (Response Body)

Respuesta Exitosa (Código 200 OK): Si el cálculo es exitoso, el servidor devuelve un objeto JSON con los detalles del préstamo.

**Ejemplo de Response:**
```json
{
  "cuotaMensual": 48486,
  "totalPagar": 1163664,
  "totalInteres": 163664,
  "tasaReferencial": "1.5% mensual"
}
```

Respuesta de Error (Código 400 Bad Request): Si los datos enviados no son válidos (ej. monto fuera de rango).
```json
{
  "error": "El monto solicitado está fuera de los límites permitidos."
}
```

## 2. Envío de Solicitud de Préstamo

Este servicio recibe el formulario completo con los datos personales y de ingresos del cliente para iniciar el proceso de evaluación.

* **Endpoint:** `/api/solicitudes`
* **Verbo HTTP:** `POST`
* **Descripción:** Recibe los datos del formulario de solicitud (form-view). El servidor procesa la solicitud, realiza una evaluación simulada y devuelve una aprobación.

### Entrada (Request Body)

El cliente (prototipo index.html) envía un objeto JSON con todos los datos del formulario.

**Ejemplo de Request:**
```json
{
  "nombreCompleto": "Juan Pérez González",
  "rut": "12.345.678-9",
  "email": "juan.perez@email.com",
  "ingresoMensual": 800000
}
```



### Salida (Response Body)

Respuesta Exitosa (Código 201 Created): Si la solicitud es recibida y aprobada (simulación de approved-view).

**Ejemplo de Response:**
```json
{
  "estadoSolicitud": "aprobado",
  "nombreCliente": "Juan"
}
```

Respuesta de Error (Código 400 Bad Request): Si faltan datos obligatorios o el formato es incorrecto (ej. RUT inválido).
```json
{
  "error": "Datos incompletos o inválidos. Por favor, revisa el formulario."
}
```
## 3. Procesamiento de Firma Digital

Este servicio finaliza el proceso de contratación. Recibe la confirmación de identidad (ya sea por biometría o clave única) y el identificador del solicitante para formalizar el crédito y generar el calendario de pagos.

* **Endpoint:** `/sign`
* **Verbo HTTP:** `POST`
* **Descripción:** Actualiza el estado del solicitante a "firmado", genera automáticamente las cuotas en la base de datos y simula el envío del contrato por correo electrónico.

### Entrada (Request Body)

El cliente envía el ID del solicitante que está realizando la firma.

**Ejemplo de Request:**
```json
{
  "applicantId": 45
}
```



### Salida (Response Body)

Respuesta Exitosa (Código 200 OK): Indica que el contrato fue firmado y las cuotas fueron generadas correctamente.

**Ejemplo de Response:**
```json
{
  "success": true,
  "message": "Documentos firmados exitosamente."
}
```

Respuesta de Error (Código 400 Bad Request): Si no se envía el ID del solicitante.
```json
{
  "success": false,
  "message": "ID de solicitante requerido."
}
```
## 4. Consulta de Cuotas (Portal de Pagos)

Este servicio recupera el listado completo de las cuotas asociadas a un cliente específico, mostrando su estado actual (pendiente o pagado) y fechas de vencimiento.

* **Endpoint:** `/installments/:applicantId`
* **Verbo HTTP:** `GET`
* **Descripción:** Obtiene el historial de pagos y deudas. Se utiliza para poblar la vista del "Portal de Pagos".

### Entrada (Request Body)

No requiere cuerpo (body). Recibe el applicantId como parámetro en la URL.

Ejemplo de URL:`GET /installments/45`



### Salida (Response Body)

Respuesta Exitosa (Código 200 OK): Devuelve un arreglo (Array) de objetos con el detalle de cada cuota.

**Ejemplo de Response:**
```json
[
  {
    "id": 101,
    "applicant_id": 45,
    "installment_number": 1,
    "amount": 48486,
    "due_date": "2023-11-25T00:00:00.000Z",
    "status": "paid"
  },
  {
    "id": 102,
    "applicant_id": 45,
    "installment_number": 2,
    "amount": 48486,
    "due_date": "2023-12-25T00:00:00.000Z",
    "status": "pending"
  }
]
```



## 5. Procesamiento de Firma Digital

Este servicio finaliza el proceso de contratación. Recibe la confirmación de identidad (ya sea por biometría o clave única) y el identificador del solicitante para formalizar el crédito y generar el calendario de pagos.

* **Endpoint:** `/sign`
* **Verbo HTTP:** `POST`
* **Descripción:** Actualiza el estado del solicitante a "firmado", genera automáticamente las cuotas en la base de datos y simula el envío del contrato por correo electrónico.

### Entrada (Request Body)

El cliente envía el ID del solicitante que está realizando la firma.

**Ejemplo de Request:**
```json
{
  "applicantId": 45
}
```



### Salida (Response Body)

Respuesta Exitosa (Código 200 OK): Indica que el contrato fue firmado y las cuotas fueron generadas correctamente.

**Ejemplo de Response:**
```json
{
  "success": true,
  "message": "Documentos firmados exitosamente."
}
```

Respuesta de Error (Código 400 Bad Request): Si no se envía el ID del solicitante.
```json
{
  "success": false,
  "message": "ID de solicitante requerido."
}
```

## 6. Ejecución de Pago de Cuota

Este servicio procesa el pago de una cuota específica seleccionada por el usuario. Simula la comunicación con una pasarela de pago bancaria

* **Endpoint:** `/pay-installment`
* **Verbo HTTP:** `POST`
* **Descripción:** Recibe el ID de una cuota específica. Intenta procesar el pago y, si es exitoso (90% de probabilidad en simulación), actualiza el estado de la cuota a "paid".

### Entrada (Request Body)

El cliente envía el ID único de la cuota (installmentId) que desea pagar.

**Ejemplo de Request:**
```json
{
  "installmentId": 102
}
```



### Salida (Response Body)

Respuesta Exitosa (Código 200 OK): La transacción fue aceptada por el banco y el sistema actualizó el registro

**Ejemplo de Response:**
```json
{
  {
  "success": true,
  "message": "Pago exitoso. Comprobante #TX-998877"
  }
}
```

Respuesta de Error (Código 400 Bad Request): Si no se envía el ID del solicitante.
```json
{
  "success": false,
  "message": "ID de solicitante requerido."
}
```

Respuesta de Rechazo (Código 400 Bad Request): Simulación de error bancario (ej. fondos insuficientes).
```json
{
  "success": false,
  "message": "Transacción rechazada: Fondos insuficientes en el medio de pago."
}
```





