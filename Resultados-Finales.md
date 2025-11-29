# ASPECTOS TRABAJADOS
Los aspectos logrados:

* Simulación Interactiva: Implementación de un motor de cálculo de cuotas que permite la comparación de escenarios.

* Gestión Documental: Capacidad de recepción y almacenamiento (simulado en base de datos) de archivos adjuntos.

* Flujo de Estados: Control estricto del ciclo de vida de la solicitud (Ingresada -> Aprobada -> Firmada -> Desembolsada -> Pagada).

* Simulación de Integraciones: Mocks funcionales para la Firma Digital, Transferencias Bancarias y Notificaciones.

# MATRIZ DE TRAZABILIDAD

<img width="720" height="561" alt="Matriz_Trazabilidad drawio" src="https://github.com/user-attachments/assets/415913f0-7bd5-41af-a00f-a64055d94e14" />

# APRECIACIONES FINALES

### ¿Fue un éxito el proyecto?
Sí, consideramos que el proyecto fue un éxito. Logramos desarrollar un MVP (Producto Mínimo Viable) funcional que permite al cliente visualizar claramente todo el proceso de un préstamo desde la perspectiva del usuario. El sistema integra de forma exitosa las funcionalidades críticas tales como simular, solicitar, firmar y pagar, entregando una plataforma sólida sobre la cual podemos analizar el comportamiento del flujo y detectar oportunidades para futuras mejoras o nuevas funcionalidades.
 


### Factores determinantes del resultado
* Estandarización del Entorno (Docker): El uso temprano de Dockerfile y docker-compose eliminó los problemas de compatibilidad entre las máquinas de los desarrolladores (Windows/Mac/Linux), asegurando que la base de datos y el servidor corrieran siempre de la misma forma.
* Diseño SPA (Single Page Application): La decisión de construir el frontend como una SPA ligera  nos permitió iterar rápidamente en la interfaz sin la sobrecarga de configurar frameworks complejos como React o Angular, manteniendo el foco en la lógica de negocio.
Estrategia de Mocks: La decisión de "mockear" servicios complejos (como el envío real de emails SMTP o la conexión bancaria) mediante funciones internas (notify y endpoints simulados) fue crucial para cumplir con los plazos. Nos permitió demostrar la funcionalidad lógica (que el sistema sabe cuándo notificar o transferir) sin empantanarnos en integraciones externas costosas.