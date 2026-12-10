# Paso 3d — KPI del proceso crítico: Implementación
 
> Página creada a partir del molde [[E2-03a-Molde-KPI-Proceso]]. Proceso 3 de los tres procesos críticos de la Entrega 1.
 
---
 
## 1. Identificación del proceso
 
- **Proceso:** Implementación (ISO/IEC/IEEE 12207:2017, 6.4.7 Proceso de implementación).
- **Caracterización en la Entrega 1:** [[07e-Proceso-Implementacion]]
- **Por qué fue crítico:** según [[07a-Aplicacion-Normativa]], es causa raíz de **4 de los 30 fallos posibles (13.3 %)** y completa el 73.3 % acumulado:
  - **Calidad:** RNF-07 (compatibilidad con navegadores y móviles desde 360 px) y RNF-09 (datos sensibles cifrados).
  - **Riesgos:** RSG-06 (vulnerabilidades que expongan datos o credenciales), el más grave del proyecto, porque un error de cifrado expone datos aunque el diseño sea correcto.
  - **Ruta crítica:** está en el tramo T2, el más largo y variable de la ruta crítica (ACT-07, ACT-11, ACT-15 y ACT-19: 11 módulos y 52 RF).
 
## 2. Objetivo GQM
 
> **Objetivo:** Analizar el **proceso de Implementación** con el propósito de **controlarlo** con respecto a **el cumplimiento del ritmo de construcción planificado y la detección temprana de defectos de seguridad y de compatibilidad durante la construcción**, desde el punto de vista del **director del proyecto**, en el contexto del **proyecto EventMaster (plataforma web y móvil de gestión de eventos con datos personales de asistentes, construida por cinco personas en cuatro incrementos durante seis meses)**.
 
## 3. Preguntas
 
| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿El equipo construye al ritmo planificado en el Planning Poker? | ACT-07 [#88](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/88), ACT-11 [#92](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/92), ACT-15 [#96](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/96), ACT-19 [#100](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/100) (tramo T2 de la ruta crítica); RSG-05 [#113](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/113) |
| P2 | ¿La revisión entre pares detecta los defectos de seguridad y cifrado antes de que el código llegue a integración y a las pruebas finales? | RNF-09 [#70](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/70), RSG-06 [#114](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/114) |
| P3 | ¿El equipo verifica la compatibilidad con navegadores y móviles mientras construye, o la deja para el final? | RNF-07 [#80](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/80) |
 
## 4. KPI
 
| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| **KPI-IM1** Cumplimiento de la velocidad planificada | P1 | **KPI-IM1 = (puntos de historia terminados en la iteración ÷ 27) × 100.** Una historia (issue `[RF-XX]`) está "terminada" cuando pasa a *Done* en el Project con su Pull Request fusionado, la revisión entre pares aprobada y la evidencia de sus RNF adjunta (definición de terminado de 07e, 6.4.7.3 b) 4) y b) 6)). Se toman los puntos que el Planning Poker asignó a la historia. **Dato:** Project, con los campos *Puntos de historia* e *Iteración*. **Recolección:** el último día de cada iteración de 10 días hábiles. | Razón, en % (puede superar 100 %) | **≥ 100 %** (27 SP o más por iteración) | **< 85 %** (menos de 23 SP en una iteración) | **Meta:** 27 SP por iteración es la velocidad con la que el Paso 6 convirtió los 239 SP en 8.9 iteraciones y fijó la duración de las actividades de construcción; además, RSG-05 pide monitorear esa velocidad cada semana. **Umbral:** un 15 % menos son unos 4 SP, es decir, 1.5 días de construcción (a 2.7 SP por día). Eso es del orden de la σ de las actividades de construcción (entre 1.00 y 2.00 días), así que hasta ahí cabe en la variación que el PERT ya considera. Por debajo de 85 % el faltante supera esa σ y empieza a consumir la holgura del proyecto (6.32 días). |
| **KPI-IM2** Efectividad de la revisión entre pares en seguridad | P2 | **KPI-IM2 = DR ÷ (DR + DD) × 100.** **DR** son los defectos de seguridad detectados en la revisión de Pull Requests con la lista de chequeo de seguridad de 07e (cifrado, manejo de llaves y credenciales, control de acceso por rol). **DD** son los defectos de seguridad del código del mismo incremento detectados después: en integración, en las pruebas de seguridad de ACT-21 o en producción. **Dato:** comentarios de revisión registrados como issues con labels `defecto`, `tipo:seguridad` y `fase:revision`, más los issues de defecto de fases posteriores. **Recolección:** al cerrar cada incremento y, de forma consolidada, al terminar ACT-21. | Razón, de 0 % a 100 % | **≥ 80 %** | **≤ 60 %** | **Meta:** RSG-06 tiene impacto alto (5 días-equipo) y las pruebas de seguridad del sistema completo se concentran en ACT-21, justo antes de H5 y con holgura 0. Un defecto que escapa a la revisión se descubre cuando ya no hay margen, y su plan de contingencia es detener el paso a la Transición. Con unos 5 defectos de seguridad por incremento, 80 % equivale a que escape uno como máximo. **Umbral:** con 60 % o menos escapan dos o más de cada cinco, señal de que la lista de chequeo no se está aplicando o no cubre los casos reales (RNF-09). |
| **KPI-IM3** Pull Requests de interfaz con evidencia de compatibilidad | P3 | **KPI-IM3 = (PR de interfaz con evidencia completa ÷ PR de interfaz fusionados) × 100.** Un PR es "de interfaz" si modifica vistas de los flujos críticos de RNF-07 (crear evento, registro y pase digital). La evidencia es "completa" si incluye el resultado de los casos de prueba en las dos últimas versiones de Chrome, Firefox, Safari y Edge y en una pantalla de 360 px, antes de fusionar. **Dato:** lista de verificación de la plantilla de Pull Request y Pull Requests fusionados con label `interfaz`. **Recolección:** cada semana y al cierre de cada iteración. | Razón, de 0 % a 100 % | **≥ 95 %** | **< 80 %** | **Meta:** RNF-07 exige que el 100 % de esos casos pase en toda la matriz. Si la evidencia no se toma en cada PR, los fallos aparecen en la verificación final y el retrabajo se concentra al cierre. Se deja un 5 % de margen para correcciones urgentes, cuya evidencia se adjunta dentro del día siguiente. **Umbral:** por debajo de 80 %, más de uno de cada cinco PR entra sin verificar, y la práctica ya no se está siguiendo. Esto pesa en el dominio porque las restricciones de cámara y almacenamiento de los navegadores móviles (RSG-02) solo aparecen en dispositivos reales. |
 
> Los tres KPI miden **cómo trabaja el equipo de construcción** (ritmo, eficacia de sus revisiones y disciplina de verificación), no si el código cifra o si la página funciona en Safari. Eso lo miden las `[MED-XX]` del Paso 1.
 
## 5. Recolección e interpretación
 
| KPI | Responsable de recolectar | Antes de declarar una desviación, revisar |
|---|---|---|
| KPI-IM1 | Director del proyecto | Festivos y ausencias de la iteración (la capacidad real fue menor), historias divididas o reestimadas a mitad de iteración, e historias bloqueadas por una dependencia de otro proceso |
| KPI-IM2 | Responsable de calidad | Que los defectos estén bien clasificados como de seguridad y como de código (no de diseño o configuración), y cuántos PR del incremento tocaron cifrado o autenticación |
| KPI-IM3 | Responsable de calidad | Si los PR sin evidencia fueron correcciones urgentes con evidencia posterior y si los dispositivos de prueba estaban disponibles (se compran en la semana 14) |
 
Cuando un KPI cruza su umbral de alerta, el valor observado se convierte en la línea base de un ciclo de mejora ([[E2-04a-Ciclo-PDCA]]).