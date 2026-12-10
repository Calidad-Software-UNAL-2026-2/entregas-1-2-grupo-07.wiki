# Paso 3b — KPI del proceso crítico: Arquitectura y Diseño
 
> Página creada a partir del molde [[E2-03a-Molde-KPI-Proceso]]. Proceso 1 de los tres procesos críticos de la Entrega 1.
 
---
 
## 1. Identificación del proceso
 
- **Proceso:** Arquitectura y Diseño (ISO/IEC/IEEE 12207:2017, 6.4.4 Definición de la arquitectura y 6.4.5 Definición del diseño).
- **Caracterización en la Entrega 1:** [[07c-Proceso-Arquitectura-Diseno]]
- **Por qué fue crítico:** según [[07a-Aplicacion-Normativa]], es causa raíz de **12 de los 30 fallos posibles (40.0 %)**, el valor más alto del Pareto. Esos fallos se reparten en tres frentes:
  - **Calidad:** nueve RNF cuyo cumplimiento se decide en la arquitectura (RNF-01, RNF-02, RNF-04, RNF-05, RNF-06, RNF-13, RNF-14, RNF-15 y RNF-17).
  - **Riesgos:** RSG-01 (picos de concurrencia) y RSG-03 (banners que sobrecargan las vistas).
  - **Ruta crítica:** abre la ruta crítica con el tramo T1, que corresponde a ACT-04 y al cierre del hito H1. Un retraso aquí desplaza toda la cadena.
 
## 2. Objetivo GQM
 
> **Objetivo:** Analizar el **proceso de Arquitectura y Diseño** con el propósito de **controlarlo** con respecto a **la cobertura de los requisitos no funcionales críticos por decisiones de arquitectura registradas, la estabilidad de esas decisiones y la puntualidad de la línea base de arquitectura**, desde el punto de vista del **arquitecto de software**, en el contexto del **proyecto EventMaster (plataforma web y móvil de gestión de eventos, seis meses, modelo iterativo e incremental de cuatro incrementos)**.
 
## 3. Preguntas
 
| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Cada RNF que depende de la arquitectura tiene una decisión registrada (ADR) y una forma de verificarla antes de que empiece la implementación? | RNF-01 [#65](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/65), RNF-02 [#66](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/66), RNF-04 [#68](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/68), RNF-05 [#78](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/78), RNF-06 [#79](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/79), RNF-13 [#73](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/73), RNF-14 [#74](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/74), RNF-15 [#75](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/75), RNF-17 [#77](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/77) |
| P2 | ¿Las decisiones de arquitectura se sostienen o hay que reabrirlas cuando el sistema enfrenta carga, recursos de terceros o pruebas? | RSG-01 [#109](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/109), RSG-03 [#111](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/111) |
| P3 | ¿La línea base de arquitectura se cierra en la fecha planificada, sin consumir la holgura del proyecto? | ACT-04 [#85](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/85) (tramo T1 de la ruta crítica, hito H1) |
 
## 4. KPI
 
| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| **KPI-AD1** Cobertura de RNF críticos con decisión de arquitectura | P1 | **KPI-AD1 = (RNF con decisión ÷ 9) × 100.** Se cuenta un RNF "con decisión" cuando cumple dos condiciones: un ADR **aprobado** de la página de decisiones de arquitectura lo cita por su número (por ejemplo `#74`), y ese ADR nombra el criterio con que se verificará (la prueba o la medida `[MED-XX]` del Paso 1). El denominador son los 9 RNF que 07a asigna como causa raíz a este proceso. **Dato:** página de ADR de la wiki y sección *Relationships* de cada issue RNF. **Recolección:** al cerrar ACT-04 (H1) y, si un RNF cambia, en cada revisión de incremento (ACT-10, ACT-14, ACT-18 y ACT-22). | Razón, de 0 % a 100 % (pasos de 11.1 %) | **100 %** al cierre de H1 | **≤ 77.8 %**: dos o más RNF sin decisión (7 de 9 o menos). También alerta si falta la de RNF-06, RNF-14, RNF-15 o RNF-17, aunque sea la única. | **Meta:** el Pareto de 07a muestra que estos nueve RNF solo se pueden decidir en la arquitectura; un RNF sin ADR al iniciar ACT-07 obliga a construir sin criterio y a rehacer después. **Umbral:** se tolera un pendiente porque 07c define el diseño detallado por incremento (6.4.5 a) 1)). Por ejemplo, RNF-13 (banners) puede decidirse al inicio del incremento 4. Las cuatro excepciones fijan el modelo de datos, el padrón cifrado y la sincronización (ADR-01) y la escalabilidad ante 1 000 concurrentes; cambiarlas después de ACT-07 es exactamente el escenario de RSG-01 y RSG-02. |
| **KPI-AD2** ADR reabiertos por causa técnica | P2 | **KPI-AD2 = número acumulado de ADR en línea base que se reabren** (se modifican o reemplazan) porque implementación, integración o pruebas demostraron que la decisión no cumple el RNF que atendía. **No cuentan** las reaperturas por una solicitud de cambio del cliente, porque esas son cambios de alcance. **Dato:** historial de la página de ADR y Pull Requests de cambio a la línea base (07c, 6.4.4 f) 4)), con el motivo registrado. **Recolección:** en cada revisión de incremento (ACT-10, ACT-14, ACT-18 y ACT-22). | Razón (conteo absoluto, ≥ 0) | **≤ 1** en todo el proyecto | **≥ 2** acumulados | **Meta:** con unos 10 ADR previstos, una reapertura es aprendizaje normal de un proyecto incremental. **Umbral:** reabrir un ADR ya implementado cuesta del orden de 2 a 3 días-equipo (rediseño, ajuste de código y repetición de pruebas). El Registro de Riesgos asigna a RSG-01 un impacto de 4 días-equipo y a RSG-03 uno de 2, así que dos reaperturas consumen la contingencia completa de ambos riesgos ([[06b-Presupuesto-Curva-S]]). A partir de ahí el problema ya no es un caso aislado, sino la forma de decidir. |
| **KPI-AD3** Retraso del cierre de la línea base de arquitectura | P3 | **KPI-AD3 = días hábiles entre la fecha planificada de fin de ACT-04 y la fecha real en que se cierra el issue `#85`** con la línea base aprobada y aceptada por el cliente (criterio de salida de H1 en [[04c-Modelo-Ciclo-Vida]]). La fecha planificada es la *Target date* del Project (11 de febrero de 2027); se descuentan festivos y fines de semana. Los valores negativos son adelanto. **Dato:** Project (vista Roadmap) e historial del issue `#85`. **Recolección:** cada semana durante ACT-04, como retraso proyectado, y al cierre, como valor final. | Intervalo (días hábiles con signo) | **≤ 0** días | **> 2** días hábiles | **Meta:** ACT-04 está en la ruta crítica con holgura 0, así que cualquier retraso se traslada a todo el cronograma. **Umbral:** según su PERT (O = 7, M = 9, P = 14; TE = 9.50 y σ = 1.17 días), superar el TE en más de 2 días equivale a pasar de 1.7 σ, algo con menos de 5 % de probabilidad si el plan es correcto. Por eso es una señal real y no variación normal. Además, 2 días son el 32 % de la holgura total del proyecto (6.32 días hábiles, [[06b-Presupuesto-Curva-S]]) consumida en el primer mes. |
 
> Los tres KPI miden **cómo trabaja el equipo de arquitectura** (si decide a tiempo, si sus decisiones se sostienen y si cumple su plazo), no el desempeño del sistema. Ese se mide en las `[MED-XX]` del Paso 1.
 
## 5. Recolección e interpretación
 
| KPI | Responsable de recolectar | Antes de declarar una desviación, revisar |
|---|---|---|
| KPI-AD1 | Arquitecto de software; lo verifica el responsable de calidad (GP 2.9 de 07c) | Que el RNF siga vigente y no haya cambiado en la línea base de requisitos, y que el ADR esté aprobado y no solo en borrador |
| KPI-AD2 | Arquitecto de software | Que la reapertura no venga de una solicitud de cambio del cliente y que no sea una aclaración de redacción sin cambio técnico |
| KPI-AD3 | Director del proyecto | Si el retraso viene de la aprobación del cliente (dependencia externa) o del trabajo del equipo, y si hubo festivos no previstos |
 
Cuando un KPI cruza su umbral de alerta, el valor observado se convierte en la línea base de un ciclo de mejora ([[E2-04a-Ciclo-PDCA]]).