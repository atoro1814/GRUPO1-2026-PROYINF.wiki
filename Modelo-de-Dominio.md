!["Modelo de Dominio"](https://github.com/user-attachments/assets/0401020d-f435-4067-8b81-1d87e2d325a4)

## SUPUESTOS DEL MODELO (En base a la Retroalimentación del Hito 1)
Con el fin de minimizar las ambiguedades que puedan surgir, se indica lo siguiente:

-> Se asume que el cliente podrá hacer solamente una solicitud a la vez, pues no se contempla el hecho de mostrar varias vistas en simultáneo como para realizar más de una solicitud.

-> Se cambió la cardinalidad de la asociación Cliente-Campaña. Ahora se refleja el hecho de que un cliente PUEDA O NO haber sido influenciado a recurrir a los servicios de la plataforma mediante alguna campaña publicitaria.

-> La cardinalidad de la asociación entre Solicitud-Prestamo es de esa forma, pues al someter la solicitud a la evaluación puede darse el caso de que esta sea rechazada y que en consecuencia no se proceda con un préstamo formal.

-> La cardinalidad entre Prestamo - Banco Externo se explica dado que un préstamo debería poder finaciarse por una única entidad financiera. De la misma manera se explica la cardinalidad entre Procesador de Pagos Externo - Prestamo.

