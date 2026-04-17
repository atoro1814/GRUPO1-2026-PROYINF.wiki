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