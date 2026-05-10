# Diseño de Casos de Prueba Unitarios

A continuación se detallan los casos de prueba diseñados para validar el funcionamiento de los endpoints de la API, aplicando técnicas de partición en clases de equivalencia y análisis de valores frontera.

## Endpoint 1: `/apply` (POST)
**Historia de Usuario Asociada:** HU-02 (Envío de Solicitud de Préstamo) - Post-it #02

| Campo | Caso de Prueba 1.1 (Éxito) | Caso de Prueba 1.2 (Excepción) |
| :--- | :--- | :--- |
| **Descripción** | Registro exitoso de una solicitud con el plazo mínimo permitido (1 mes). | Intento de registro con un RUT que ya existe en el sistema. |
| **Estrategia** | **Valores Frontera**: Se evalúa el límite inferior del campo `months`. | **Clase de Equivalencia**: Entrada inválida por regla de negocio (datos duplicados). |
| **Contexto / Pre-condición** | Base de datos limpia o RUT no registrado previamente. | El RUT "11223344-5" ya se encuentra registrado en la base de datos. |
| **Inputs (JSON)** | `{"fullname": "Ana Ramos", "rut": "99888777-6", "email": "ana.ramos@email.com", "amount": 500000, "months": 1}` | `{"fullname": "Copia de Juan", "rut": "11223344-5", "email": "juan.copia@email.com", "amount": 150000, "months": 12}` |
| **Salida Esperada** | HTTP 200 OK<br>`{"success": true, "applicantId": [ID generado], "fullname": "Ana Ramos"}` | HTTP 400 Bad Request<br>`{"success": false, "message": "Ya existe una solicitud con este RUT"}` |

---

## Endpoint 2: `/pay-installment` (POST)
**Historia de Usuario Asociada:** HU-04 (Pago de Cuota) - Post-it #04

| Campo | Caso de Prueba 2.1 (Éxito) | Caso de Prueba 2.2 (Excepción) |
| :--- | :--- | :--- |
| **Descripción** | Pago exitoso de una cuota que se encuentra en estado pendiente. | Intento de pagar una cuota que ya tiene estado "paid" (pagada). |
| **Estrategia** | **Funcional**: Flujo normal de actualización de estado y lógica de negocio. | **Valores Frontera / Transición de Estado**: El sistema no debe permitir transiciones redundantes. |
| **Contexto / Pre-condición** | Existe una cuota con ID `15` en estado "pending" en la base de datos. | Existe una cuota con ID `16` que ya completó su flujo y se encuentra en estado "paid". |
| **Inputs (JSON)** | `{"installmentId": 15}` | `{"installmentId": 16}` |
| **Salida Esperada** | HTTP 200 OK<br>`{"success": true}` | HTTP 400 Bad Request<br>`{"success": false, "message": "Ya pagada"}` |

> **Nota adicional (Test de cobertura):** Durante la implementación se agregó un Caso 2.3 para la HU-04 que valida el error `HTTP 404 Not Found` cuando el ID de la cuota enviada no existe en los registros de la base de datos.