# Autoevaluación SEMAT - Estado Inicial

## Alpha: Equipo

### Estados posibles del alpha
- **Seeded (Sembrado):** La misión del equipo está clara y se han identificado los perfiles o habilidades necesarias para el proyecto.
- **Formed (Formado):** Los integrantes conocen sus roles, responsabilidades y mecanismos básicos de trabajo.
- **Collaborating (Colaborando):** El equipo trabaja como una unidad integrada, con comunicación abierta y apoyo mutuo.
- **Performing (Rindiendo):** El equipo alcanza un alto nivel de efectividad, mejora continuamente y responde bien a cambios y obstáculos.
- **Adjourned (Disuelto):** La misión del equipo ha concluido y sus responsabilidades han sido cerradas o transferidas.

### Estado actual propuesto
**Aún no alcanza el estado Seeded (Sembrado).**

### Justificación
Aunque el equipo conoce varias restricciones del proyecto, tiene claridad sobre su composición actual y existe una noción general del compromiso de los integrantes, todavía no se ha definido explícitamente la misión del equipo. Además, no se han descrito con claridad las responsabilidades del equipo frente a otros actores, no se ha acordado un modelo de liderazgo.

Por estas razones, se concluye que el alpha **Equipo** aún no cumple completamente las condiciones mínimas para ser considerado en estado **Seeded**, ya que faltan elementos fundamentales para establecer formalmente al equipo como unidad de trabajo.

### Checklist: estado Seeded
- [ ] La misión del equipo ha sido definida en términos de oportunidades y resultados esperados.
- [x] Se conocen restricciones relevantes sobre la operación del equipo.
- [x] La composición actual del equipo está definida.
- [ ] Las responsabilidades del equipo frente a otros actores están delimitadas.
- [x] El nivel de compromiso esperado de los integrantes es relativamente claro.
- [x] Las competencias necesarias para el proyecto han sido identificadas sistemáticamente.
- [x] El tamaño actual del equipo está definido.
- [ ] Se ha definido un modelo de liderazgo.

### Medidas concretas para alcanzar el siguiente estado
- Definir y documentar explícitamente la misión del equipo.
- Asignar responsabilidades individuales y colectivas.
- Acordar un modelo de liderazgo y coordinación interna.
- Registrar estos acuerdos en el repositorio o wiki del proyecto.

---

## Alpha: Sistema de Software

### Estados posibles del alpha
- **Architecture Selected (Arquitectura Seleccionada):** Se han tomado y justificado las principales decisiones técnicas y estructurales del sistema.
- **Demonstrable (Demostrable):** Existe una versión ejecutable que demuestra que la arquitectura funciona.
- **Usable (Usable):** El sistema ofrece valor real a usuarios en un entorno cercano al real.
- **Ready (Listo):** El sistema está suficientemente probado y preparado para entrega o despliegue.
- **Operational (Operacional):** El sistema está en uso real y recibe soporte.
- **Retired (Retirado):** El sistema ha dejado de utilizarse y ha sido dado de baja o reemplazado.

### Estado actual propuesto
**No ha superado el estado Architecture Selected (Arquitectura Seleccionada).**

### Justificación
Actualmente existe una versión ejecutable del sistema que permite revisar y utilizar algunas historias de usuario implementadas. Sin embargo, la arquitectura del sistema todavía no ha sido formalizada ni documentada de manera explícita, y el código se encuentra concentrado en un único archivo, lo que evidencia una organización monolítica muy simple.

Si bien la existencia de una versión ejecutable podría sugerir cercanía con el estado **Demonstrable**, en estricto rigor no corresponde afirmar que el alpha haya superado **Architecture Selected**, debido a que las decisiones arquitectónicas fundamentales aún no están suficientemente definidas, justificadas ni documentadas.

### Checklist de apoyo: estado Architecture Selected
- [ ] Se acordaron criterios para seleccionar la arquitectura del sistema.
- [x] Se identificaron las plataformas relevantes para la operación del sistema.
- [x] Se han escogido tecnologías principales para el desarrollo.
- [x] La frontera del sistema está claramente definida.
- [ ] Se han tomado decisiones significativas sobre la organización del sistema.
- [ ] Se han tomado decisiones de construir, reutilizar o integrar componentes.
- [ ] Se han identificado y acordado los principales riesgos técnicos.

### Medidas concretas para alcanzar el siguiente estado
- Documentar la arquitectura actual del sistema.
- Separar responsabilidades del código en más de un archivo o módulo.
- Justificar las decisiones tecnológicas adoptadas.
- Identificar riesgos técnicos y registrar posibles acciones de mitigación.

---

## Alpha: Requisitos

### Estados posibles del alpha
- **Conceived (Concebidos):** Se ha identificado la necesidad de un nuevo sistema y sus principales stakeholders están de acuerdo en explorarla.
- **Bounded (Delimitados):** El propósito y la extensión del nuevo sistema están claros. Se sabe qué está dentro y qué está fuera del alcance.
- **Coherent (Coherentes):** Los requisitos proporcionan una imagen consistente y clara del sistema a construir, sin conflictos evidentes.
- **Acceptable (Aceptables):** Los requisitos describen un sistema que es aceptable para los stakeholders y que el equipo puede entregar.
- **Addressed (Abordados):** El sistema ha implementado suficientes requisitos para ser considerado utilizable o para entregar valor.
- **Fulfilled (Satisfechos):** Todos los requisitos acordados han sido implementados y aceptados.

### Estado actual propuesto
**En transición al estado Coherent (Coherentes) / Cercano a Acceptable (Aceptables).**

### Justificación
El equipo ha efectuado una decente captura de requisitos, contando con Historias de Usuario documentadas que incluyen Criterios de Aceptación claros (formato *Given-When-Then*) y justificaciones de negocio explícitas. Además, puede establecerse comunicación con el cliente para definir el rumbo del producto.

Sin embargo, para consolidar el estado **Coherent** y avanzar firmemente hacia **Acceptable**, es necesario asegurar que las decisiones tomadas en las reuniones recientes con el cliente no generen conflictos con el alcance original, y fundamentalmente, se debe comprender cómo estos requisitos impactarán en la arquitectura del sistema, la cual aún se encuentra en proceso de selección y formalización.

### Checklist de apoyo: estado Coherent (Coherentes)
- [x] Los requisitos capturan un entendimiento compartido por el equipo y los stakeholders.
- [x] El origen de los requisitos está claro.
- [x] Se comprende la justificación (el "por qué") detrás de cada requisito.
- [x] Las características esenciales del sistema son claras y consistentes.
- [ ] Los conflictos entre diferentes requisitos (especialmente tras nuevas reuniones con el cliente) han sido identificados y resueltos.
- [ ] El impacto de los requisitos en la arquitectura (que aún debe formalizarse) es comprendido.

### Medidas concretas para alcanzar el siguiente estado
- Auditar el Backlog para reafirmar la coherencia de las Historias de Usuario con el formato original, manteniendo al tanto al nuevo colaborador del equipo.
- Actualizar el Backlog reflejando los acuerdos, prioridades y cambios en el proceso de confección discutidos en la última reunión con el cliente.
- Evaluar el impacto que tendrán las historias de usuario prioritarias sobre la arquitectura del sistema que se va a documentar (conectar Alpha *Requisitos* con Alpha *Sistema de Software*).
- Confirmar formalmente el alcance de la primera iteración/entrega (técnica) para asegurar que los requisitos son acordados y **Aceptables**.

---

## Alpha: Forma de Trabajo 

### Estados posibles del alpha
- **Principles Established (Principios Establecidos):** Se han acordado los principios y restricciones fundamentales sobre cómo trabajará el equipo.
- **Foundation Established (Fundamentos Establecidos):** Las prácticas clave y las herramientas básicas están seleccionadas y listas para usarse.
- **In Use (En Uso):** El equipo está utilizando activamente la forma de trabajo acordada y la está adaptando según sea necesario.
- **In Place (Establecida):** Toda la forma de trabajo está siendo utilizada de manera rutinaria y natural por todo el equipo.
- **Working well (Funcionando Bien):** La forma de trabajo es predecible, eficiente y se mejora continuamente.
- **Retired (Retirada):** La forma de trabajo ya no se utiliza.

### Estado actual propuesto
**Aún no alcanza el estado Foundation Established (Fundamentos Establecidos).**

### Justificación
Como se concluyó en el Alpha *Equipo*, aún falta definir un modelo de liderazgo, asignar responsabilidades y establecer una misión clara. Esto impacta directamente en la Forma de Trabajo. Si bien ya existe un principio básico, las prácticas concretas de desarrollo (cómo se hacen los *commits*, cómo se revisa el código, cómo se organizan las tareas) no están estandarizadas. El equipo no tiene todavía un marco metodológico base completamente configurado y acordado.

### Checklist de apoyo: estado Foundation Established
- [x] Se han seleccionado prácticas clave (ej. uso de repositorios en GitHub, codificación colaborativa).
- [ ] Las herramientas que soportan las prácticas (ej. GitHub Projects/Boards, Linter, CI/CD básico) están configuradas y listas.
- [ ] Las prácticas han sido integradas en un marco de trabajo inicial.
- [ ] El equipo comprende las prácticas y cómo aplicarlas.
- [ ] Se han acordado las reglas sobre cómo se evaluará y mejorará la forma de trabajo.

### Medidas concretas para alcanzar el siguiente estado
- Definir un flujo de control de versiones simple (por ejemplo, *GitHub Flow* con ramas por funcionalidad y uso de *Pull Requests*).
- Establecer reglas básicas para el formato de los *commits* y la revisión de código.
- Configurar un tablero de gestión visual (como *GitHub Projects*) para reflejar el flujo de trabajo (To Do, In Progress, Done).
- Documentar estos acuerdos en un archivo `CONTRIBUTING.md` o en la Wiki del repositorio.

---

## Alpha: Interesados (Stakeholders)

### Estados posibles del alpha
- **Reconocido (Recognized):** Se han identificado las partes interesadas.
- **Representado (Represented):** Se acuerdan mecanismos para involucrar a las partes designadas y se ha designado representantes de las partes interesadas.
- **Involucrado (Involved):** Los representantes de las partes interesadas participan activamente en el trabajo y cumplen con sus responsabilidades (feedback).
- **En Acuerdo (In agreement):** Los representantes de las partes interesadas están de acuerdo con el estado del sistema.
- **Satisfechos con la implementación (Satisfied for Deployment):** Se han cumplido las expectativas mínimas de los representantes de las partes interesadas.
- **Satisfecho con el uso (Satisfied in Use):** Se ha cumplido o superado las expectativas mínimas de las partes interesadas.


### Estado actual propuesto
**Representado (Represented)**

### Justificación
El equipo ha identificado claramente las partes interesadas: el equipo docente y el ayudante asignado. Se han establecido los mecanismos iniciales de involucramiento, entregando acceso al repositorio de GitHub y de gestión para que los profesores y el ayudante puedan realizar el seguimiento correspondiente a cada avance. Se conoce al representante directo de las partes interesadas (ayudante). Estamos en este estado porque ya existe una visibilidad total del trabajo para el equipo docente.


### Checklist: 
- [x] Partes interesadas identificadas: Conocemos a los profesores y al ayudante asignado
- [x] Mecanismos de involucramiento: El acceso al repositorio ya fue otorgado.
- [x] Representantes designados: El ayudante ya actúa como el representante directo de los interesados para nuestro grupo.
- [ ] Comunicación bidireccional: El equipo consulta activamente al ayudante ante dudas técnicas o de alcance.
- [ ] Feedback activo: Los representantes de las partes interesadas (ayudante/profesores) proporcionan retroalimentación sobre el trabajo del equipo de forma regular.


### Medidas concretas para alcanzar el siguiente estado
- Validación de Feedback: Recibir y procesar formalmente el feedback de esta primera entrega (Hito 1) para ajustar la dirección del proyecto.
- Uso de canales oficiales: Mantener una comunicación fluida a través del servidor de Discord del paralelo para resolver dudas técnicas y de coordinación de forma oportuna.


