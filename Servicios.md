# Documentación de Servicios (API)
 
Esta página documenta la API RESTful del proyecto de Préstamos de Consumo Digitales. Todos los endpoints aquí descritos están implementados en el backend (`mvc-project/`) y corresponden a las rutas definidas en `src/routes/`.
 
Salvo los endpoints de administración y OCR, todos reciben y devuelven JSON. Los endpoints que reciben archivos usan `multipart/form-data`.
 
---
 
## Resumen de endpoints
 
| Verbo | Endpoint | Descripción | HU |
|---|---|---|---|
| POST | `/login` | Autenticación por RUT | HU-01 |
| POST | `/apply` | Enviar solicitud de préstamo | HU-02 |
| GET | `/applicant/:id` | Obtener datos, cuotas y notificaciones | — |
| POST | `/sign` | Firma digital del contrato | HU-03 |
| POST | `/pay-installment` | Pagar una cuota | HU-04 |
| GET | `/admin/applicants` | Listar todos los solicitantes | — |
| POST | `/admin/status` | Aprobar o rechazar una solicitud | — |
| POST | `/admin/disburse` | Desembolsar fondos al cliente | HU-05 |
| POST | `/api/ocr` | Procesar imágenes de cédula | HU-07 |
 
---
 
## 1. Autenticación
 
Permite al cliente acceder a su dashboard buscando su perfil por RUT.
 
- **Endpoint:** `/login`
- **Verbo HTTP:** `POST`
### Request Body
 
```json
{
  "rut": "12.345.678-9"
}
```
 
### Respuestas
 
**200 OK** — RUT encontrado, devuelve los datos completos del solicitante.
```json
{
  "success": true,
  "user": {
    "id": 45,
    "fullname": "Juan Pérez González",
    "rut": "12.345.678-9",
    "email": "juan.perez@email.com",
    "income": 800000,
    "amount": 1000000,
    "months": 24,
    "status": "approved"
  }
}
```
 
**404 Not Found** — No existe ningún solicitante con ese RUT.
```json
{
  "success": false,
  "message": "Usuario no encontrado"
}
```
 
---
 
## 2. Envío de Solicitud de Préstamo (HU-02)
 
Recibe el formulario completo del cliente, crea el solicitante en la base de datos y genera el calendario de cuotas. También acepta documentos adjuntos opcionales. Al crear la solicitud, el estado inicial es `submitted`.
 
> **Nota:** Este endpoint reemplaza a `/api/solicitudes`, que no está implementado. La tasa de interés aplicada es fija al **1.5% mensual**.
 
- **Endpoint:** `/apply`
- **Verbo HTTP:** `POST`
- **Content-Type:** `multipart/form-data`
### Request Body (form-data)
 
| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `fullname` | string | ✓ | Nombre completo del solicitante |
| `rut` | string | ✓ | RUT (debe ser único en el sistema) |
| `email` | string | ✓ | Correo electrónico |
| `income` | number | — | Ingreso mensual declarado |
| `amount` | number | ✓ | Monto del préstamo solicitado |
| `months` | number | ✓ | Plazo en meses |
| `ocrData` | JSON string | — | Datos extraídos por OCR (si se usó HU-07) |
| `documents` | file[] | — | Archivos adjuntos (máx. 5) |
 
### Respuestas
 
**200 OK** — Solicitud creada exitosamente. Las cuotas se generan en este momento.
```json
{
  "success": true,
  "applicantId": 45,
  "fullname": "Juan Pérez González"
}
```
 
**400 Bad Request** — Datos incompletos o RUT ya registrado.
```json
{
  "success": false,
  "message": "Ya existe una solicitud con este RUT"
}
```
 
---
 
## 3. Consulta de Datos del Solicitante
 
Devuelve en una sola llamada los datos del usuario, su calendario de cuotas y sus notificaciones. Se usa para poblar el dashboard del cliente.
 
- **Endpoint:** `/applicant/:id`
- **Verbo HTTP:** `GET`
### Parámetro de URL
 
| Parámetro | Descripción |
|---|---|
| `id` | ID numérico del solicitante |
 
**Ejemplo:** `GET /applicant/45`
 
### Respuestas
 
**200 OK**
```json
{
  "user": {
    "id": 45,
    "fullname": "Juan Pérez González",
    "rut": "12.345.678-9",
    "email": "juan.perez@email.com",
    "amount": 1000000,
    "months": 24,
    "status": "approved"
  },
  "installments": [
    {
      "id": 101,
      "applicant_id": 45,
      "installment_number": 1,
      "amount": 48486,
      "due_date": "2025-08-25T00:00:00.000Z",
      "status": "paid"
    },
    {
      "id": 102,
      "applicant_id": 45,
      "installment_number": 2,
      "amount": 48486,
      "due_date": "2025-09-25T00:00:00.000Z",
      "status": "pending"
    }
  ],
  "notifications": [
    {
      "id": 10,
      "applicant_id": 45,
      "type": "Estado Solicitud",
      "message": "Su solicitud ha sido recibida y está en evaluación.",
      "read": false,
      "created_at": "2025-07-01T10:00:00.000Z"
    }
  ]
}
```
 
**404 Not Found** — No existe un solicitante con ese ID.
```json
{
  "success": false
}
```
 
---
 
## 4. Firma Digital del Contrato (HU-03)
 
Formaliza el contrato actualizando el estado del solicitante a `signed`. Solo puede ejecutarse si el estado actual es `approved`. Las cuotas **no** se generan aquí, sino al crear la solicitud (`/apply`).
 
- **Endpoint:** `/sign`
- **Verbo HTTP:** `POST`
### Request Body
 
```json
{
  "applicantId": 45
}
```
 
### Respuestas
 
**200 OK** — Contrato firmado correctamente.
```json
{
  "success": true
}
```
 
**400 Bad Request** — La solicitud no existe o su estado no es `approved`.
```json
{
  "success": false,
  "message": "La solicitud no está aprobada para firma."
}
```
 
---
 
## 5. Pago de Cuota (HU-04)
 
Procesa el pago de una cuota específica y actualiza su estado a `paid`. Si al pagar esta cuota no quedan cuotas pendientes, el préstamo se marca como `closed` automáticamente.
 
- **Endpoint:** `/pay-installment`
- **Verbo HTTP:** `POST`
### Request Body
 
```json
{
  "installmentId": 102
}
```
 
### Respuestas
 
**200 OK** — Cuota pagada correctamente.
```json
{
  "success": true
}
```
 
**400 Bad Request** — La cuota ya estaba pagada.
```json
{
  "success": false,
  "message": "Ya pagada"
}
```
 
**404 Not Found** — No existe una cuota con ese ID.
```json
{
  "success": false,
  "message": "Cuota no encontrada"
}
```
 
---
 
## 6. Listado de Solicitantes (Admin)
 
Devuelve todos los solicitantes registrados, ordenados por fecha de creación descendente. Uso exclusivo del panel de administración.
 
- **Endpoint:** `/admin/applicants`
- **Verbo HTTP:** `GET`
### Respuestas
 
**200 OK**
```json
[
  {
    "id": 45,
    "fullname": "Juan Pérez González",
    "rut": "12.345.678-9",
    "email": "juan.perez@email.com",
    "amount": 1000000,
    "months": 24,
    "status": "approved",
    "created_at": "2025-07-01T10:00:00.000Z"
  }
]
```
 
---
 
## 7. Aprobar o Rechazar Solicitud (Admin)
 
Actualiza el estado de un solicitante a `approved` o `rejected` y genera una notificación automática al cliente.
 
- **Endpoint:** `/admin/status`
- **Verbo HTTP:** `POST`
### Request Body
 
```json
{
  "applicantId": 45,
  "status": "approved"
}
```
 
> Los valores válidos para `status` son `approved` y `rejected`.
 
### Respuestas
 
**200 OK**
```json
{
  "success": true
}
```
 
---
 
## 8. Desembolso de Fondos (HU-05)
 
Marca el préstamo como `disbursed` y registra la fecha de desembolso. Solo puede ejecutarse si el estado actual del solicitante es `signed`.
 
- **Endpoint:** `/admin/disburse`
- **Verbo HTTP:** `POST`
### Request Body
 
```json
{
  "applicantId": 45
}
```
 
### Respuestas
 
**200 OK** — Fondos desembolsados correctamente.
```json
{
  "success": true
}
```
 
**400 Bad Request** — El cliente aún no ha firmado el contrato.
```json
{
  "success": false,
  "message": "El cliente debe firmar antes de desembolsar."
}
```
 
---
 
## 9. Procesamiento OCR de Cédula (HU-07)
 
Recibe las imágenes de ambas caras de la cédula de identidad y extrae los datos del cliente con un nivel de confianza por campo. La integración con una API externa (ej. Google Vision) está pendiente; actualmente devuelve datos simulados con un retardo de 2 segundos.
 
- **Endpoint:** `/api/ocr`
- **Verbo HTTP:** `POST`
- **Content-Type:** `multipart/form-data`
### Request Body (form-data)
 
| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `front` | file | ✓ | Imagen del frente de la cédula |
| `back` | file | ✓ | Imagen del reverso de la cédula |
 
### Respuestas
 
**200 OK** — Imágenes procesadas. El campo `confidence` va de `0.0` a `1.0`.
```json
{
  "success": true,
  "data": {
    "fullname": { "value": "JUAN PEREZ SOTO", "confidence": 0.98 },
    "rut":      { "value": "11111111-1",     "confidence": 0.99 },
    "address":  { "value": "AV SIEMPRE VIVA 742", "confidence": 0.65 }
  }
}
```
 
**400 Bad Request** — Falta alguna de las imágenes.
```json
{
  "success": false,
  "message": "Faltan imágenes de la cédula"
}
```
 
**500 Internal Server Error** — Error al procesar las imágenes.
```json
{
  "success": false,
  "message": "Error procesando los documentos"
}
```
 
---
 
## Ciclo de vida de una solicitud
 
El campo `status` de un solicitante sigue este flujo:
 
```
submitted → approved / rejected
                ↓
             signed
                ↓
           disbursed
                ↓
             closed
```
 
Cada transición de estado genera una notificación automática al cliente (HU-06).
