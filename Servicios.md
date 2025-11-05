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



