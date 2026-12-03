# Paso 5.1 — Introducción a la Gestión de Riesgos

Redactar una breve introducción de cómo el equipo abordará la gestión
de riesgos, mediante un ejercicio de *tailoring* de los procesos
correspondientes de la norma de ciclo de vida (ISO/IEC/IEEE 12207:2017)
y de los objetivos y prácticas específicas y genéricas del CMMI
asociados a dicho proceso.

> Este ejercicio debe ser liderado por un (1) integrante del equipo,
> distinto de quienes lideren los ejercicios de *tailoring* de los
> Pasos 6 y 7, de modo que — entre este paso, el Paso 6 y los tres (3)
> procesos mínimos del Paso 7 — cada uno de los cinco integrantes del
> equipo realice un ejercicio completo e independiente de *tailoring*
> de ISO/IEC/IEEE 12207 y CMMI.

## Desarrollo del tailoring

La consultora aborda la gestión de riesgos de **EventMaster** como un proceso continuo y sistemático orientado a anticipar y controlar las incertidumbres técnicas, operativas y de gestión que puedan comprometer el plazo de seis meses (123 días hábiles disponibles), la línea base de costos ($239 327 849) o los 17 requisitos no funcionales críticos. El proceso parte de la línea base de requisitos (52 RF en 11 módulos, 17 RNF y 15 interfaces), la declaración de alcance y el modelo iterativo e incremental ([[04b-Declaracion-Alcance]], [[04c-Modelo-Ciclo-Vida]]), y produce el **Registro de Riesgos** (`[RSG-01]` a `[RSG-07]`) en GitHub Issues, que respalda directamente la reserva de contingencia de **$17 873 172** en [[06b-Presupuesto-Curva-S]]. El ejercicio se fundamenta en el *tailoring* del proceso **6.3.4 Gestión de Riesgos** de la **ISO/IEC/IEEE 12207:2017** y del área de proceso **Gestión de Riesgos (RSKM)** de **CMMI-DEV v1.3**.

---

### Documentos complementarios

| Página / artefacto | Qué contiene | Relación con este documento |
|---|---|---|
| Issues `[RSG-01]` a `[RSG-07]` + vista **Registro de Riesgos** | Causa, efecto, responsable, análisis cualitativo, estrategia y plan de acción | Línea base de riesgos (perfil de riesgos) generada por este proceso |
| [[03a-Mapa-Procesos-Caracterizacion]] | Mapa de procesos del proyecto | Ubica Gestión de Riesgos (6.3.4) como proceso estratégico transversal |
| [[04b-Declaracion-Alcance]] y [[04c-Modelo-Ciclo-Vida]] | Alcance, exclusiones, EDT e incrementos 1 a 4 | Delimitan qué riesgos entran en el proyecto y en qué incremento impactan |
| [[06b-Presupuesto-Curva-S]] | Cálculo de reserva de contingencia ($17 873 172) y cronograma | Cuantifica la exposición monetaria de cada riesgo y asigna la contingencia |
| [[07a-Aplicacion-Normativa]] | Matriz de procesos vs. riesgos y selección por Pareto | Utiliza estos riesgos para priorizar los procesos críticos del Paso 7 |

**Contexto que justifica la adaptación.** Al tratarse de una propuesta de licitación para un proyecto de seis meses ejecutado por un equipo de cinco personas, la gestión de riesgos debe producir una línea base accionable y trazable que fundamente la reserva de contingencia y las cláusulas contractuales, sin incurrir en análisis cuantitativos pesados (como simulación Monte Carlo) que exceden la escala del proyecto. Por ello, se aplican de forma completa las actividades de planificación, definición del perfil, análisis y formulación de planes de tratamiento (6.3.4.3 a, b, c y d.1; RSKM SG 1, SG 2 y SP 3.1), mientras que las tareas de ejecución operativa y monitoreo continuo (6.3.4.3 d.2–d.4 y e; RSKM SP 3.2) quedan diseñadas como protocolo a activar tras la adjudicación del contrato.

> **Referencia normativa.** Las cláusulas seleccionadas de la ISO/IEC/IEEE 12207:2017 (sección 6.3.4.3) corresponden a la traducción literal al español del texto oficial de la norma, y los enunciados de CMMI para Desarrollo, versión 1.3 (RSKM y GG 2), se citan de su versión oficial en español.

### 1. ISO/IEC/IEEE 12207:2017 — 6.3.4 Proceso de gestión de riesgos

| Actividad / tarea de la norma (6.3.4.3) | Decisión | Justificación |
|---|---|---|
| **a) Planificar la gestión de riesgos** — 6.3.4.3 a) 1) "Definir la estrategia de gestión de riesgos." | **Se aplica** | Establece cómo se identifican, califican (análisis cualitativo probabilidad × impacto), responden y revisan los riesgos al cierre de cada uno de los cuatro incrementos. |
| a) 2) "Definir y registrar el contexto del proceso de Gestión de Riesgos." | **Se aplica** | Fija las categorías de riesgo propias de EventMaster (rendimiento/concurrencia, operación *offline* móvil, integraciones externas, seguridad, esfuerzo/cronograma y configuración) alineadas con las restricciones de `04b`. |
| **b) Gestionar el perfil de riesgos** — 6.3.4.3 b) 1) "Definir y registrar los umbrales de riesgo y las condiciones bajo las cuales puede aceptarse un nivel de riesgo." | **Se aplica** | Define la matriz cualitativa y el umbral de aceptación: riesgos de exposición **Baja** (probabilidad ≤ 15 % e impacto ≤ 2 días-equipo) pueden aceptarse con monitoreo ligero; cualquier riesgo superior exige plan de mitigación o contingencia. |
| b) 2) "Establecer y mantener un perfil de riesgos." | **Se aplica** | Se materializa en la vista **Registro de Riesgos** del GitHub Project con los issues `[RSG-01]` a `[RSG-07]`, su estado, responsable y prioridad. |
| b) 3) "Proporcionar periódicamente el perfil de riesgos relevante a los interesados según sus necesidades." | **Parcial** | En esta entrega el perfil se consolida en el PMP (Paso 8) para el comité evaluador; durante la ejecución se reporta al cierre de cada incremento (hitos H1 a H5). |
| **c) Analizar riesgos** — 6.3.4.3 c) 1) "Identificar riesgos en las categorías descritas en el contexto de gestión de riesgos." | **Se aplica** | Se identifican 7 riesgos específicos del dominio de EventMaster cubriendo todas las categorías definidas. |
| c) 2) "Estimar la probabilidad de ocurrencia y las consecuencias de cada riesgo identificado." | **Se aplica** | Cada riesgo documenta causa, efecto, probabilidad cualitativa/porcentual e impacto en días-equipo y costo (enlazado con `06b`). |
| c) 3) "Evaluar cada riesgo frente a sus umbrales de riesgo." | **Se aplica** | Permite priorizar la atención del equipo: `RSG-02` (QR *offline*) y `RSG-05` (subestimación de esfuerzo) superan ampliamente el umbral y concentran el 50 % de la contingencia. |
| c) 4) "Para cada riesgo que no cumpla con su umbral de riesgo, definir y registrar estrategias y medidas de tratamiento recomendadas." | **Se aplica** | Cada riesgo que supera el umbral tiene estrategia explícita (mitigar/transferir/evitar) y plan de acción preventivo y de contingencia en su Issue. |
| **d) Tratar riesgos** — 6.3.4.3 d) 1) "Identificar alternativas recomendadas para el tratamiento del riesgo." | **Se aplica** | Se evalúan opciones de respuesta (evitar, transferir, mitigar, aceptar) y se selecciona la más costo-efectiva para un equipo de 5 integrantes. |
| d) 2) "Implementar las alternativas de tratamiento del riesgo para las cuales los interesados determinen que deben tomarse acciones a fin de hacer aceptable el riesgo.", d) 3) y d) 4) | **No se aplica en esta entrega** | Corresponden a la ejecución real tras la adjudicación del contrato; las acciones quedan formuladas y listas para coordinarse vía Evaluación y Control (6.3.2) desde la Fase 0. |
| **e) Monitorear riesgos** — 6.3.4.3 e) 1), e) 2) y e) 3) | **No se aplica en esta entrega** | El monitoreo continuo de cambios de estado, eficacia de tratamientos y riesgos emergentes requiere ejecución real del proyecto; se deja programado como actividad fija al cierre de cada incremento (`04c`). |

### 2. CMMI — Objetivo y prácticas genéricas

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **GG 2 Institucionalizar un proceso administrado** — "El proceso se institucionaliza como un proceso administrado." | **Se aplica** | Asegura que la identificación y respuesta a riesgos sea repetible, trazable y auditable en GitHub, y no una reacción improvisada ante fallos. |
| GP 2.2 Planificar el proceso — "Establecer y mantener el plan para ejecutar el proceso." | **Se aplica** | Se define el flujo de trabajo: contexto y umbrales → identificación por módulo/incremento → evaluación cualitativa → definición de respuesta → conciliación con la reserva de contingencia. |
| GP 2.3 Proveer recursos — "Proveer los recursos adecuados para ejecutar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso." | **Se aplica** | GitHub Issues (formulario `riesgo.yml`), vista Registro de Riesgos en el Project, matriz cualitativa de evaluación y hoja de reservas de `06a`. |
| GP 2.4 Asignar responsabilidad — "Asignar la responsabilidad y la autoridad para ejecutar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso." | **Se aplica** | Un integrante lidera el *tailoring* y el registro, y cada riesgo `[RSG-XX]` tiene un único responsable asignado mediante el campo *Assignee* y su rol del proyecto. |
| GP 2.6 Administrar la configuración — "Colocar los productos de trabajo seleccionados del proceso bajo los niveles apropiados de control." | **Se aplica** | Esta página en la wiki y cada Issue `[RSG-XX]` mantienen historial inmutable de cambios y comentarios de revisión cruzada, conformando la línea base de riesgos. |
| GP 2.7 Identificar e involucrar a los interesados relevantes — "Identificar e involucrar a los interesados relevantes del proceso según lo planificado." | **Se aplica** | Participan los cinco roles técnicos y de gestión en la identificación de riesgos y el líder del Paso 6 en la alineación con el presupuesto. |

*Prácticas genéricas no seleccionadas:* GP 2.1 (no se formalizan políticas corporativas en el alcance académico), GP 2.5 (el equipo domina el análisis cualitativo de riesgos por el curso), GP 2.8 y GP 2.10 (requieren ejecución activa para monitorear desempeño o reportar a la alta gerencia) y GP 2.9 (la evaluación objetiva se suple con la revisión cruzada del equipo previa a la consolidación del PMP).

### 3. CMMI — Área de proceso Gestión de Riesgos (RSKM)

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 1 Preparar la gestión de riesgos** — "Se prepara la gestión de riesgos." | **Se aplica** | Se establecen fuentes, categorías, parámetros de evaluación y estrategia antes de listar riesgos. |
| SP 1.1 — "Determinar las fuentes y las categorías de riesgos." | **Se aplica** | Fuentes: modelo verbal extendido, 52 RF, 17 RNF, 15 interfaces externas y restricciones de 6 meses. Categorías: Técnico-Rendimiento, Técnico-Arquitectura/Offline, Integración Externa, Seguridad, Gestión/Esfuerzo y Configuración. |
| SP 1.2 — "Definir los parámetros de riesgos." | **Se aplica** | Escala cualitativa de probabilidad (Baja ≤ 15 %, Media 16–34 %, Alta ≥ 35 %), impacto (Bajo 1–2 días-equipo, Medio 3–4 días-equipo, Alto ≥ 5 días-equipo) y umbral de aceptación (exposición Baja). |
| SP 1.3 — "Establecer una estrategia de gestión de riesgos." | **Se aplica** | Estrategia preventiva por incrementos: validar los riesgos más severos temprano (concurrencia en Incremento 1, QR *offline* en Incremento 3 dejando el Incremento 4 como colchón) y respaldar la exposición con la reserva de contingencia. |
| **SG 2 Identificar y analizar riesgos** — "Se identifican y analizan los riesgos para determinar su importancia relativa." | **Se aplica** | Produce el inventario priorizado de riesgos de EventMaster. |
| SP 2.1 — "Identificar y documentar los riesgos." | **Se aplica** | Registro estructurado de `[RSG-01]` a `[RSG-07]` en GitHub Issues con causa, efecto, responsable y fase de impacto. |
| SP 2.2 — "Evaluar, categorizar y priorizar los riesgos." | **Se aplica** | Clasificación en la matriz Probabilidad × Impacto, ordenada por exposición y valor monetario esperado. |
| **SG 3 Mitigar riesgos** — "Se manejan y mitigan los riesgos, según corresponda, para reducir los impactos adversos en el logro de los objetivos." | **Parcial** | Se formulan los planes de mitigación y contingencia; su implementación queda sujeta al inicio del proyecto. |
| SP 3.1 — "Desarrollar un plan de mitigación de riesgos de acuerdo con la estrategia de gestión de riesgos." | **Se aplica** | Cada riesgo que supera el umbral incluye acciones preventivas (mitigación) y plan de contingencia/alternativo con disparador definido. |
| SP 3.2 — "Monitorear el estado de cada riesgo periódicamente e implementar el plan de mitigación de riesgos según corresponda." | **No se aplica en esta entrega** | Requiere ejecución real del proyecto. Queda programada su revisión obligatoria en las actas de cierre de H1 a H5 (`04c`). |

---

### 4. Escala cualitativa y umbrales de aceptación

Para garantizar coherencia entre el análisis cualitativo del Paso 5 y la reserva de contingencia del Paso 6 (`06b`), el equipo adopta los siguientes parámetros (**6.3.4.3 b) 1)**; **RSKM SP 1.2**):

- **Probabilidad:** **Baja** (≤ 15 %) · **Media** (16 % – 34 %) · **Alta** (≥ 35 %).
- **Impacto:** **Bajo** (1–2 días-equipo; desviación menor absorbible sin afectar hitos) · **Medio** (3–4 días-equipo; compromete holgura o RNF parcial) · **Alto** (≥ 5 días-equipo; amenaza ruta crítica, seguridad o aceptación del prototipo).
- **Umbral de aceptación:**
  - **Exposición Baja** *(Baja × Bajo)*: dentro del umbral aceptable; estrategia de **Aceptar** con seguimiento ligero.
  - **Exposición Media / Media-Alta** *(Media × Bajo, Baja × Alto, Media × Medio)*: supera el umbral; requiere plan de **Mitigación** o **Transferencia** con responsable asignado.
  - **Exposición Alta / Crítica** *(Alta × Medio, Media × Alto, Alta × Alto)*: prioridad máxima; requiere medidas preventivas desde Fase 0/incrementos tempranos, reserva de contingencia dedicada y seguimiento en cada revisión de incremento.

---

### 5. Narrativa de implementación

> **Caso de aplicación.** Antes de cerrar la propuesta económica de **EventMaster**, la consultora ejecuta la línea base de riesgos con los cinco roles del proyecto: **director del proyecto**, **arquitecto de software**, **desarrollador backend**, **desarrollador frontend y móvil** y **responsable de calidad (QA)**. Entre paréntesis se cita la cláusula que respalda cada acción.

**5.1 Planificación e institucionalización.** Para evitar que los riesgos quedaran en una lista improvisada, el equipo estableció la gestión de riesgos como un proceso administrado (**GG 2**). El líder del Paso 5 redactó el procedimiento en esta página (**GP 2.2**), habilitó los formularios de Issues (`riesgo.yml`) y la vista *Registro de Riesgos* en GitHub Projects (**GP 2.3**), asignó responsables por especialidad técnica (**GP 2.4**) y convocó a los cinco roles junto con el encargado del Paso 6 (**GP 2.7**). Siguiendo la ISO 12207 y el CMMI, se definió la estrategia preventiva por incrementos (**6.3.4.3 a) 1)**; **RSKM SP 1.3**), se delimitó el contexto y las seis categorías de riesgo propias de EventMaster —excluyendo explícitamente elementos fuera de alcance como operación post-garantía o apps nativas— (**6.3.4.3 a) 2)**; **RSKM SP 1.1**), y se fijaron los parámetros cualitativos y el umbral de aceptación (**6.3.4.3 b) 1)**; **RSKM SP 1.2**).

**5.2 Identificación y análisis cualitativo.** En una sesión de revisión sobre los 11 módulos, los 52 RF, los 17 RNF y las 15 interfaces externas, cada rol aportó riesgos de su especialidad (**6.3.4.3 c) 1)**; **RSKM SP 2.1**): el desarrollador frontend/móvil alertó sobre la inestabilidad de red en recintos y posibles desincronizaciones o duplicados del padrón QR *offline* en `MOD-11` (`RSG-02`), y sobre la sobrecarga de vistas por banners pesados en `MOD-10` (`RSG-03`); el desarrollador backend señaló los picos de concurrencia durante inscripciones masivas (`RSG-01`) y las fallas o cambios en servicios externos como pagos, MFA, notificaciones y mapas (`RSG-04`); el arquitecto identificó vulnerabilidades sobre datos sensibles y credenciales (`RSG-06`); el director advirtió el riesgo de subestimar el esfuerzo de los 11 módulos dentro de 26 semanas (`RSG-05`); y el responsable de calidad registró la posible pérdida de integridad o trazabilidad documental en el repositorio (`RSG-07`). Para cada uno se estimó probabilidad e impacto (**6.3.4.3 c) 2)**) y se evaluó frente al umbral definido (**6.3.4.3 c) 3)**; **RSKM SP 2.2**), resultando `RSG-02` (Crítica) y `RSG-05`/`RSG-04` (Alta) como prioridades principales, mientras `RSG-07` quedó en exposición Baja dentro del umbral aceptable.

**5.3 Estrategias de tratamiento y línea base.** Para los seis riesgos que superaron el umbral, el equipo analizó alternativas de respuesta (**6.3.4.3 d) 1)**) y documentó en cada Issue la estrategia elegida junto con acciones preventivas y planes de contingencia (**6.3.4.3 c) 4)**; **RSKM SP 3.1**): por ejemplo, mitigar `RSG-02` mediante pruebas tempranas en los dispositivos Android/iPhone presupuestados en la semana 14 y llaves idempotentes en la sincronización, y mitigar `RSG-04` usando adaptadores desacoplados y entornos *sandbox* desde la semana 8. Todos los riesgos quedaron consolidados como el perfil de riesgos inicial en GitHub Issues (**6.3.4.3 b) 2)**) bajo control de configuración (**GP 2.6**), y sus probabilidades e impactos sirvieron de entrada directa para calcular la reserva de contingencia de $17 873 172 en `06b` y priorizar los procesos críticos en `07a`.

**5.4 Alcance en ejecución posterior.** La entrega periódica del perfil al cliente (**6.3.4.3 b) 3)**, parcial), la ejecución de los tratamientos (**6.3.4.3 d) 2)–4)**) y el monitoreo continuo (**6.3.4.3 e)**; **RSKM SP 3.2**) no se ejecutan en la fase de licitación, sino que quedan programados como actividades recurrentes al cierre de los hitos H1 a H5 y se incorporan en el PMP y en las cláusulas de control de cambios y dependencias externas del contrato (Paso 8).

---

> El Registro de Riesgos completo (causa, efecto, responsable, análisis
> cualitativo, estrategia, plan de acción) se lleva como **Issues** con
> label `riesgo` — ver vista "Registro de Riesgos" en el Project.
