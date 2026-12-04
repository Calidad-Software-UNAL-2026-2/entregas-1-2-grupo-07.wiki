# Paso 6.1 — Introducción a Estimación, Cronograma y Presupuesto

La consultora estima el esfuerzo, el cronograma y el presupuesto de EventMaster a partir de lo que ya está en línea base: los 52 requisitos funcionales registrados en Issues (Paso 2), la EDT y los hitos H1 a H6 de [[04b-Declaracion-Alcance]], el modelo iterativo e incremental de [[04c-Modelo-Ciclo-Vida]] y el Registro de Riesgos del Paso 5 ([[05a-Intro-Gestion-Riesgos]]). El trabajo se hace con dos técnicas de estimación independientes que se contrastan entre sí, **Análisis de Puntos de Función (FPA)** y **Planning Poker**. Sobre ellas se construye un cronograma **PERT** con **ruta crítica**, gestionado en el Project, y un presupuesto con **reservas de contingencia y de gestión** integrado en una **curva S** ([[06b-Presupuesto-Curva-S]]). El ejercicio se apoya en el *tailoring* de los procesos de planificación y de evaluación y control de la ISO/IEC/IEEE 12207:2017 y del área de proceso Planificación del Proyecto (PP) de CMMI.

## Desarrollo del tailoring

### Documentos complementarios

| Página / artefacto | Qué contiene | Relación con este documento |
|---|---|---|
| Hoja de cálculo del Paso 6 (adjunta al final de esta página) | FPA, Planning Poker, PERT-CPM, costos, reservas y curva S, con fórmulas | Detalle completo de todas las cifras de esta página |
| [[04b-Declaracion-Alcance]] | EDT, diccionario de entregables e hitos H1 a H6 | Cada actividad `[ACT-XX]` sale de un entregable de la EDT; cada hito es un Milestone |
| [[04c-Modelo-Ciclo-Vida]] | Fase 0, cuatro incrementos, Transición y módulos por incremento | Estructura del cronograma |
| [[05a-Intro-Gestion-Riesgos]] e Issues `[RSG-01]` a `[RSG-07]` | *Tailoring* de riesgos y perfil de riesgos (vista **Registro de Riesgos**) | Base de la cuantificación de la reserva de contingencia |
| [[06b-Presupuesto-Curva-S]] | Reservas, curva S y resumen del Project | Continuación de esta página |
| Issues `[ACT-01]` a `[ACT-27]` y Milestones H1 a H6 | Cronograma con PERT y CPM | Vista **Roadmap** del Project (Gantt) |

**Contexto que justifica la adaptación.** El proyecto responde a una licitación: el plan debe ser lo bastante detallado para comprometer un plazo de seis meses y un precio, pero lo produce un equipo de cinco personas sin datos históricos propios. Por eso se aplican con profundidad las tareas que convierten la EDT en cronograma y presupuesto (6.3.1 b) y PP SG 1 y SG 2), se toma solo la parte de 6.3.2 que deja lista la línea base de control y se dejan para el Paso 8 las tareas que consolidan el plan y obtienen compromisos (PMP y contrato). La actividad a) de 6.3.1 (definir el proyecto: alcance, EDT y ciclo de vida) ya se ejecutó en el Paso 4.

> **Referencia normativa.** Las cláusulas seleccionadas de la ISO/IEC/IEEE 12207:2017 (cláusulas 6.3.1.3 y 6.3.2.3) corresponden a la traducción literal al español del texto oficial de la norma, y los enunciados de CMMI para Desarrollo, versión 1.3, se citan a partir de su traducción oficial al español.

### 1. ISO/IEC/IEEE 12207:2017 — 6.3.1 Proceso de planificación del proyecto

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **a) Definir el proyecto** (tareas 1 a 5) | **No se aplica en este paso** | Se ejecutó en el Paso 4: objetivos, alcance, EDT y modelo de ciclo de vida ([[04b-Declaracion-Alcance]], [[04c-Modelo-Ciclo-Vida]]). Aquí se usan como entrada. |
| **b) Planificar la gestión del proyecto y la gestión técnica** — 6.3.1.3 b) 1) "Definir y mantener un cronograma del proyecto con base en los objetivos de gestión y técnicos y en las estimaciones de trabajo." | **Se aplica** | Es el núcleo del paso: 27 actividades `[ACT-XX]` derivadas de la EDT, con duración PERT, red de dependencias y ruta crítica, publicadas en el Roadmap del Project. |
| b) 2) "Definir los criterios de logro para las puertas de decisión de las etapas del ciclo de vida, las fechas de entrega y las dependencias principales de entradas o salidas externas." | **Se aplica** | Cada hito H1 a H6 es un Milestone con fecha y con el criterio de salida definido en [[04c-Modelo-Ciclo-Vida]]. Las dependencias externas críticas (credenciales de sandbox, dispositivos de prueba) tienen semana planificada. |
| b) 3) "Definir los costos y planificar un presupuesto." | **Se aplica** | Costo por actividad según la asignación de cada rol, gastos generales, otros costos, reservas y curva S ([[06b-Presupuesto-Curva-S]]). |
| b) 4) "Definir los roles, las responsabilidades, la rendición de cuentas y las autoridades." | **Parcial** | Se definen los cinco roles y su dedicación por actividad, porque determinan el costo. La matriz formal de responsabilidades se consolida en el PMP (Paso 8). |
| b) 5) "Definir la infraestructura y los servicios requeridos." | **Parcial** | Solo la infraestructura que tiene costo para la consultora: staging, producción durante la Transición, dispositivos de prueba y sandboxes. |
| b) 6) "Planificar la adquisición de materiales y de sistemas y servicios habilitantes suministrados desde fuera del proyecto." | **Se aplica** | Las compras se ubican en la semana en que las necesita la ruta crítica: créditos de sandbox antes de la primera integración (ACT-08) y teléfonos de prueba al iniciar MOD-11 (ACT-15). |
| b) 7) "Generar y comunicar un plan para la gestión y la ejecución técnica del proyecto, incluidas las revisiones." | **No se aplica en este paso** | El plan consolidado es el PMP del Paso 8, que reúne este cronograma y este presupuesto sin reescribirlos. |
| **c) Activar el proyecto** (tareas 1 a 3: autorización, compromiso de recursos e implementación del plan) | **No se aplica** | El proyecto solo se activa si se adjudica la licitación; la autorización y los compromisos se formalizan en el contrato (Paso 8). |

### 2. ISO/IEC/IEEE 12207:2017 — 6.3.2 Proceso de evaluación y control del proyecto

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **a) Planificar la evaluación y el control del proyecto** — 6.3.2.3 a) 1) "Definir la estrategia de evaluación y control del proyecto." | **Parcial** | Solo se define la línea base contra la que se evaluará el proyecto: fechas de los Milestones y curva S del costo planificado. Durante la ejecución, el costo real y el avance se comparan cada semana contra esa línea base. |
| **b) Evaluar el proyecto** y **c) Controlar el proyecto** | **No se aplica en esta entrega** | Requieren datos reales de ejecución, que no existen en una licitación. La curva S y los Milestones quedan preparados para aplicarlas. |

### 3. CMMI — Objetivo y prácticas genéricas

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **GG 2 Institucionalizar un proceso administrado** — "El proceso se institucionaliza como un proceso administrado." | **Se aplica** | La estimación no puede depender de la intuición de una persona: tiene método (dos técnicas), responsables, herramienta y control de versiones. |
| GP 2.2 Planificar el proceso — "Establecer y mantener el plan para ejecutar el proceso." | **Se aplica** | Orden de trabajo acordado: tamaño (FPA), Planning Poker, red PERT, asignación y costos, reservas, conciliación. |
| GP 2.3 Proveer recursos — "Proveer los recursos adecuados para ejecutar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso." | **Se aplica** | Hoja de cálculo con fórmulas, Project con vista Roadmap, Issues y referencias externas de productividad y salarios. |
| GP 2.4 Asignar responsabilidad — "Asignar la responsabilidad y la autoridad para ejecutar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso." | **Se aplica** | Un líder del ejercicio responde por la consistencia entre hoja, wiki e issues; todo el equipo vota en el Planning Poker. |
| GP 2.6 Administrar la configuración — "Colocar los productos de trabajo seleccionados del proceso bajo los niveles apropiados de control." | **Se aplica** | La hoja queda adjunta a la wiki y versionada con cada edición; las actividades y los hitos viven en Issues y Milestones, con historial. |
| GP 2.7 Identificar e involucrar a los interesados relevantes — "Identificar e involucrar a los interesados relevantes del proceso según lo planificado." | **Se aplica** | Participan los cinco roles en el Planning Poker y el líder del Paso 5 en la cuantificación de riesgos. |

*Prácticas genéricas no seleccionadas:* GP 2.1 (no se detallan políticas organizacionales), GP 2.5 (el equipo ya conoce las técnicas por el curso), GP 2.8 y GP 2.10 (no hay ejecución que monitorear ni revisar con la gerencia en esta entrega) y GP 2.9 (la evaluación objetiva la cubre la revisión cruzada del equipo antes del PMP).

### 4. CMMI — Área de proceso Planificación del Proyecto (PP)

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 1 Establecer estimaciones** — "Se establecen y mantienen estimaciones de los parámetros de planificación del proyecto." | **Se aplica** | Tamaño, esfuerzo y costo se estiman con dos técnicas y se concilian. |
| SP 1.1 Estimar el alcance del proyecto | **No se aplica en este paso** | Se cubrió con la EDT del Paso 4. |
| SP 1.2 — "Establecer y mantener estimaciones de los atributos de los productos de trabajo y de las tareas." | **Se aplica** | Tamaño funcional (427.1 PF ajustados) y tamaño relativo (239 puntos de historia) de los 52 RF. |
| SP 1.3 Definir las fases del ciclo de vida | **No se aplica en este paso** | Se cubrió en [[04c-Modelo-Ciclo-Vida]]; aquí se usa como estructura del cronograma. |
| SP 1.4 — "Estimar el esfuerzo y el costo del proyecto para los productos de trabajo y las tareas, con base en la justificación de la estimación." | **Se aplica** | Esfuerzo por FPA con productividad de referencia y por actividad del cronograma; costo con salarios de referencia del mercado de Medellín. Cada supuesto está documentado en la hoja. |
| **SG 2 Desarrollar un plan del proyecto** — "Se establece y mantiene un plan del proyecto como base para gestionar el proyecto." | **Parcial** | Se desarrollan cronograma, presupuesto y recursos; el plan integral es el PMP (Paso 8). |
| SP 2.1 — "Establecer y mantener el presupuesto y el cronograma del proyecto." | **Se aplica** | Cronograma PERT con ruta crítica en el Project y presupuesto con curva S en [[06b-Presupuesto-Curva-S]]. |
| SP 2.2 — "Identificar y analizar los riesgos del proyecto." | **Parcial** | Solo para cuantificar la reserva de contingencia a partir del valor monetario esperado de los riesgos `[RSG-01]` a `[RSG-07]`. El registro completo se gestiona en el Paso 5 ([[05a-Intro-Gestion-Riesgos]]). |
| SP 2.3 Planificar la gestión de los datos del proyecto | **No se aplica** | Lo cubre el proceso de Gestión de la Información (wiki e índice de entregables). |
| SP 2.4 — "Planificar los recursos necesarios para ejecutar el proyecto." | **Se aplica** | Dedicación de cada rol por actividad (ningún rol supera la jornada completa en actividades paralelas), infraestructura y dispositivos. |
| SP 2.5 y SP 2.6 Conocimientos y habilidades; participación de los interesados | **No se aplica** | No hay brechas de conocimiento que planificar y la participación del cliente queda en el contrato. |
| SP 2.7 Establecer el plan del proyecto | **No se aplica en este paso** | Se aplica en el Paso 8 (PMP). |
| **SG 3 Obtener compromiso con el plan** — "Se establecen y mantienen compromisos con el plan del proyecto." | **Parcial** | Se concilia el plan; el compromiso formal se obtiene con el contrato. |
| SP 3.1 — "Revisar todos los planes que afectan al proyecto para comprender los compromisos del proyecto." | **Se aplica** | El cronograma se cruza con la EDT y los hitos de 04b, con los incrementos de 04c y con el Registro de Riesgos del Paso 5 (`[RSG-01]` a `[RSG-07]`). |
| SP 3.2 — "Ajustar el plan del proyecto para conciliar los recursos disponibles y los estimados." | **Se aplica** | Se concilian FPA y cronograma, se nivela la dedicación de los roles y se verifica que la duración esperada quepa en los días hábiles disponibles. |
| SP 3.3 Obtener el compromiso con el plan | **No se aplica en este paso** | Se obtiene con la firma del contrato (Paso 8). |

### 5. Narrativa de implementación

> **Caso de aplicación.** La consultora prepara la oferta de EventMaster. Intervienen los cinco roles del proyecto: **director**, **arquitecto de software**, **desarrollador backend**, **desarrollador frontend y móvil** y **responsable de calidad**. Entre paréntesis se indica la cláusula que respalda cada decisión.

**5.1 Un proceso con método.** El director decidió que la oferta no se estimaría "a ojo" (**GG 2**): escribió el orden de trabajo (tamaño, Planning Poker, red PERT, costos, reservas y conciliación) (**GP 2.2**), dispuso la hoja de cálculo, el Project y las referencias externas (**GP 2.3**), asignó un líder para el ejercicio (**GP 2.4**) y convocó a los cinco roles y al líder de riesgos (**GP 2.7**).

**5.2 Tamaño y esfuerzo con FPA.** El arquitecto clasificó cada uno de los 52 RF como entrada, salida o consulta externa y asignó su complejidad. Identificó además 16 archivos lógicos internos y 4 archivos de interfaz externa, uno por servicio externo (RI-06 a RI-09). El resultado fue 378 PF sin ajustar. Con las 14 características generales del sistema (grado total de influencia 48, factor de ajuste 1.13) quedaron **427.1 PF ajustados** (**PP SP 1.2**). Sin datos históricos propios, el equipo usó como productividad de referencia 9 h/PF, tomada de un benchmark de ISBSG. Así obtuvo **3 844 horas** de esfuerzo total (**PP SP 1.4**).

**5.3 Planning Poker.** Con la misma lista de historias, los cinco roles votaron en escala Fibonacci. En 35 historias hubo consenso en la primera ronda (al menos 4 de 5 votos iguales); en las otras 17, quienes votaron más alto y más bajo explicaron su razonamiento y se acordó el valor en una segunda ronda. Por ejemplo, RF-52 (validar sin conexión y sincronizar) quedó en 13 puntos. El total fue de **239 puntos de historia** (**PP SP 1.2**). Con una velocidad de 27 puntos por iteración de dos semanas, eso equivale a 8.9 iteraciones y 2 762 horas de construcción (**PP SP 1.4**).

**5.4 Cronograma PERT y ruta crítica.** El director convirtió cada entregable de la EDT en una actividad `[ACT-XX]` con estimación optimista, más probable y pesimista. Para la implementación de cada incremento, el valor más probable salió de los puntos de historia de sus módulos. Con las dependencias del modelo de flujo único, la pasada hacia adelante y hacia atrás dio una ruta crítica de 21 actividades y una duración esperada de **116.68 días hábiles** (**6.3.1.3 b) 1)**; **PP SP 2.1**). Cada hito H1 a H6 se registró como Milestone con fecha y con el criterio de salida de 04c, y las dependencias externas (credenciales de sandbox, teléfonos de prueba) quedaron con semana asignada (**b) 2)**; **b) 6)**). Como el calendario 2027 tiene festivos, las fechas se calcularon en días hábiles a partir del lunes 18 de enero de 2027.

**5.5 Recursos y costos.** Para cada actividad se fijó qué fracción de su jornada dedica cada rol, cuidando que ningún rol supere la jornada completa cuando dos actividades corren en paralelo (**b) 4)**, parcial; **PP SP 2.4**). Con salarios de referencia del mercado de Medellín, un factor prestacional de 1.52 y la infraestructura que paga la consultora (**b) 5)**, parcial), el costo base quedó en **$221 454 677** (**b) 3)**).

**5.6 Riesgos, reservas y línea base de control.** A partir del Registro de Riesgos establecido en el Paso 5 ([[05a-Intro-Gestion-Riesgos]], issues `[RSG-01]` a `[RSG-07]`), la reserva de contingencia se calculó multiplicando la probabilidad por el impacto en días de equipo de cada riesgo y convirtiéndolo a pesos con el costo diario del equipo. El resultado fue **$17 873 172** (**PP SP 2.2**, parcial). Se añadió una reserva de gestión del 5 % para lo no identificado. La curva S resultante quedó como línea base para comparar cada semana el costo real con el planificado durante la ejecución (**6.3.2.3 a) 1)**, parcial).

**5.7 Conciliación.** El equipo revisó que el plan respetara los hitos de 04b, los incrementos de 04c y los riesgos `[RSG-01]` a `[RSG-07]` de 05a (**PP SP 3.1**) y concilió las estimaciones (**PP SP 3.2**). El esfuerzo del cronograma (3 387 h) queda un 11.9 % por debajo del FPA (3 844 h); la diferencia es menor que las reservas, que la absorben. El esfuerzo de construcción del Planning Poker difiere un 2.9 % del cronograma, y la duración esperada (116.68 días) cabe en los 123 días hábiles disponibles, con un 94.1 % de probabilidad de terminar a tiempo. La hoja quedó adjunta a esta página y las actividades en Issues, ambas con historial (**GP 2.6**).

**5.8 Lo que queda para el Paso 8.** El PMP consolida este cronograma y este presupuesto en el plan del proyecto (**6.3.1.3 b) 7)**; **PP SP 2.7**), y el contrato formaliza la autorización y los compromisos (**c)**; **PP SP 3.3**).

---

## Estimación de esfuerzos (FPA + Planning Poker)

El detalle completo está en la hoja de cálculo adjunta (hojas **FPA**, **Planning Poker**, **PERT-CPM**, **Costos**, **Reservas** y **Curva S**). Todas las cifras son fórmulas: si cambia un supuesto (salario, productividad, estimación PERT), el libro se recalcula.

### Resumen de resultados

| Técnica | Resultado | Observaciones |
|---|---|---|
| FPA | **427.1 PF ajustados → 3 844 horas** (22.9 personas-mes) | 378 PF sin ajustar (transacciones 222, datos 156); factor de ajuste 1.13; productividad de referencia 9 h/PF (benchmark ISBSG). Estima el esfuerzo **total** del proyecto. |
| Planning Poker | **239 puntos de historia → 8.9 iteraciones → 2 762 horas de construcción** | Velocidad supuesta de 27 SP por iteración de 10 días hábiles; 11.6 h por punto. Estima la **construcción** (implementar, integrar y verificar cada incremento). 17 de 52 historias necesitaron segunda ronda. |
| Cronograma (de abajo hacia arriba) | **3 387 horas** en 27 actividades | Queda un 11.9 % por debajo del FPA; en construcción, el Planning Poker estima un 2.9 % más. Es la línea base adoptada; las reservas cubren la diferencia con el FPA. |

### Detalle del FPA

| Tipo de función | Cantidad | PF |
|---|---|---|
| Entradas externas (EI) | 32 | 127 |
| Salidas externas (EO) | 11 | 63 |
| Consultas externas (EQ) | 9 | 32 |
| Archivos lógicos internos (ILF) | 16 | 136 |
| Archivos de interfaz externa (EIF) | 4 | 20 |
| **PF sin ajustar** | | **378** |
| **PF ajustados** (× 1.13) | | **427.1** |

### Detalle del Planning Poker por incremento

| Incremento | Módulos | Puntos de historia | Iteraciones | Días de construcción estimados | Días en el cronograma | Diferencia |
|---|---|---|---|---|---|---|
| 1 · Núcleo y registro | MOD-01, MOD-02, MOD-03, MOD-07 | 79 | 2.93 | 29.3 | 28.0 | 4.5 % |
| 2 · Logística y planificación | MOD-04, MOD-05, MOD-06 | 37 | 1.37 | 13.7 | 14.8 | -7.6 % |
| 3 · Acreditación y evaluación | MOD-11, MOD-08 | 62 | 2.30 | 23.0 | 23.7 | -2.9 % |
| 4 · Patrocinadores y consolidación | MOD-10, MOD-09 | 61 | 2.26 | 22.6 | 21.3 | 5.9 % |
| **Total** | | **239** | **8.85** | **88.5** | **87.8** | **0.8 %** |

> **Nota sobre la numeración de requisitos.** El Registro de Requisitos cuenta con 52 RF activos; aunque la numeración llega hasta `RF-54`, se omitieron los identificadores `RF-17` y `RF-22` durante la depuración del Paso 2, por lo que las estimaciones de FPA y Planning Poker se calculan exactamente sobre los 52 requisitos vigentes.

### Hoja de cálculo

[Paso6-EventMaster-Estimacion-Cronograma-Presupuesto.xlsx](https://github.com/user-attachments/files/35889817/Paso6-EventMaster-Estimacion-Cronograma-Presupuesto.xlsx)

---

> El cronograma (hitos, actividades, PERT, ruta crítica) se gestiona en
> el Project del equipo, vista "Roadmap". El presupuesto y la curva S
> se documentan en [[06b-Presupuesto-Curva-S]].