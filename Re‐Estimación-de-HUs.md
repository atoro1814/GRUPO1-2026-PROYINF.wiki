# Re-estimación de HUs

## 1. Metodología

Se aplicó el método **Planning Poker** sobre las HUs definidas en Hito 2. Para las HUs ya implementadas (HU-07 y HU-10), se realizó un análisis retrospectivo de precisión usando como referencia el esfuerzo full-stack real registrado en los Hitos 3 y 4. Para las HUs no implementadas (HU-08, HU-09, HU-11), el equipo realizó una sesión de estimación grupal, partiendo de una propuesta inicial basada en evidencia del código ya existente en el repositorio.

---

## 2. Escala de Story Points (revisada)

Se mantiene la escala Fibonacci definida en Hito 2 (1, 2, 3, 5, 8), incorporando la siguiente precisión acordada por el equipo:

> El puntaje **8** se reserva para historias con integración real a servicios externos de pago o terceros. Historias que simulan dicha integración con datos mockeados, aunque conceptualmente complejas, se estiman según el esfuerzo full-stack real de construir la lógica de negocio, UI y persistencia, normalmente entre 3 y 5 puntos. Si alguna capa del equipo amplía el alcance original con mejoras no contempladas en los criterios de aceptación, ese trabajo adicional se registra aparte y no infla retroactivamente el puntaje de la HU original.

Esta precisión surge directamente de los hallazgos del análisis de HU-07 y HU-10 (ver sección 3).

---

## 3. Análisis de precisión — HUs implementadas

### HU-07 — Carga Automatizada de Datos Personales

**Estimación Hito 2:** 8 puntos.

**Esfuerzo real:** 3 h 20 min en total — 1 h 15 min en frontend (diseño de la vista de carga y precarga de datos en la UI) y 45 min en backend (endpoint y procesamiento OCR), con el resto del tiempo (1 h 20 min) distribuido entre ajustes de base de datos y pruebas de integración con Docker.

**¿Fue correcta la estimación?** No. Los 8 puntos asumían integración con un servicio OCR externo real, lo que habría justificado alta incertidumbre técnica (timeouts, formatos variables, autenticación con proveedor). La decisión del equipo de mantener el OCR simulado redujo esa incertidumbre de forma simétrica en ambas capas: ni frontend ni backend tuvieron que lidiar con la variabilidad real de un proveedor externo.

**Estimación revisada:** **3 puntos.** El esfuerzo total y su distribución equilibrada entre frontend y backend corresponden a una historia de complejidad media con coordinación entre ambas capas, usando tecnologías ya conocidas por el equipo.

---

### HU-10 — Carga de Antecedentes de Ingresos

**Estimación Hito 2:** 8 puntos.

**Esfuerzo real:** 6 h 12 min en total — 4 h 12 min en frontend y 2 h en backend.

**¿Fue correcta la estimación?** Parcialmente, y de forma distinta a HU-07. El frontend amplió el alcance original construyendo un selector de modo manual/automático no contemplado en los criterios de aceptación, lo que explica buena parte de su mayor tiempo. El backend, por su parte, sí enfrentó complejidad genuina más allá del mock: una tabla nueva (`income_records`), transacciones atómicas multi-tabla, y un endpoint adicional de corrección manual no descrito originalmente.

**Estimación revisada:** **5 puntos.** La combinación de una ampliación de alcance en frontend y trabajo backend genuinamente más complejo que en HU-07 sostiene un puntaje intermedio entre la sobreestimación de 8 y el nivel de HU-07.

---

## 4. Resultado del Planning Poker — HUs no implementadas

Para HU-08, HU-09 y HU-11, el equipo partió de una propuesta inicial fundamentada en piezas ya existentes en el código, que —aunque no fueron construidas con la intención explícita de implementar estas HUs— constituyen una base reutilizable directa. Tras la discusión grupal, se acordaron las siguientes estimaciones finales:

### HU-08: Verificación de Datos Extraídos

**Estimación Hito 2:** 3 puntos → **Estimación final: 3 puntos (se mantiene).**

**Justificación:** No hay desarrollo dedicado a esta HU en ninguna capa. Sin embargo, el backend ya expone exactamente el insumo que esta historia necesita: cada campo extraído por OCR (tanto en `/api/ocr` como en `/api/ocr/income`) viaja con su `confidence` y, en el caso de ingresos, con el flag `needs_review`. Esto respalda la intención de construir esta HU sobre la base ya existente, sin requerir cambios de backend. El trabajo restante es principalmente de presentación (resaltar visualmente los campos y validar el formato antes de avanzar), consistente con una historia de complejidad media.

---

### HU-09: Edición de Datos Extraídos Incorrectamente

**Estimación Hito 2:** 3 puntos → **Estimación final: 2 puntos (se ajusta a la baja).**

**Justificación:** No hay desarrollo dedicado a esta HU, pero el patrón de corrección manual ya fue construido y probado en HU-10: el endpoint `PATCH /api/ocr/income/:id` permite editar un valor extraído por OCR, marcarlo como `manually_corrected: true`, y recalcular el dato derivado (el promedio) automáticamente. Extender este mismo patrón a los campos de identidad (nombre, RUT, dirección) de HU-07 es un trabajo de menor esfuerzo que construirlo desde cero, lo que justifica bajar la estimación original de 3 a 2 puntos.

---

### HU-11: Revisión de Solicitud Automatizada

**Estimación Hito 2:** 5 puntos → **Estimación final: 5 puntos (se mantiene).**

**Justificación:** No hay desarrollo dedicado a esta HU, pero su requisito central —distinguir entre datos extraídos por OCR y datos corregidos manualmente— ya tiene respaldo de datos gracias a HU-10: la tabla `income_records` almacena el campo `manually_corrected` por cada liquidación, y el modelo `applicant.model.js` ya persiste `ocr_confidence` como JSON desde HU-07. El backend de listado (`GET /admin/applicants`) y consulta detallada también existen de antes. La complejidad restante para esta HU es mayormente de presentación en la vista de administración (etiquetar visualmente el origen de cada dato y habilitar la visualización de adjuntos), lo que sostiene la estimación original de 5 puntos sin ajustes.

---

## 5. Tabla comparativa final

| HU | Estimación Hito 2 | Estimación Hito 5 | Estado |
|---|:---:|:---:|---|
| HU-07: Carga Automatizada de Datos Personales | 8 | **3** | Implementada — estimación corregida |
| HU-08: Verificación de Datos Extraídos | 3 | **3** | No implementada — se mantiene |
| HU-09: Edición de Datos Extraídos Incorrectamente | 3 | **2** | No implementada — se ajusta a la baja |
| HU-10: Carga de Antecedentes de Ingresos | 8 | **5** | Implementada — estimación corregida |
| HU-11: Revisión de Solicitud Automatizada | 5 | **5** | No implementada — se mantiene |

---

## 6. Conclusión general

El patrón transversal de esta re-estimación es que la incertidumbre que originalmente justificaba los puntajes más altos (8 puntos en HU-07 y HU-10) provenía de la expectativa de integrar servicios OCR externos reales. La decisión del equipo de avanzar con datos simulados —tomada conscientemente por la carga académica del semestre— cambió el perfil de esfuerzo real de ambas historias, sin que esto implique que la estimación de Hito 2 fuera un error de juicio en su momento.

Para las HUs no implementadas, el ejercicio de Planning Poker permitió identificar que, aunque no exista código construido específicamente para HU-08, HU-09 y HU-11, el trabajo ya realizado en HU-07 y HU-10 deja una base de datos y patrones reutilizables que reducen razonablemente el esfuerzo esperado, particularmente en HU-09.