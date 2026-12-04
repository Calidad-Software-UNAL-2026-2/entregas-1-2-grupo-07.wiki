# Paso 7a — Aplicación Normativa: Identificación y Selección de Procesos

## 1. Identificación de procesos involucrados

Se analizan los **12 procesos** caracterizados en [[03a-Mapa-Procesos-Caracterizacion]] (3 estratégicos, 3 de apoyo y 6 clave) frente a tres frentes del proyecto EventMaster: los requisitos de calidad registrados en Issues (Paso 2), el Registro de Riesgos (Paso 5) y la ruta crítica del modelo iterativo e incremental de flujo único (`docs/mapa-procesos.md` y Paso 6).

**Requisitos de calidad de referencia.** En el Registro de Requisitos existen 13 requisitos no funcionales (la numeración salta RNF-05 a RNF-07 y RNF-12):

| RNF | Issue | Característica | Umbral |
|---|---|---|---|
| RNF-01 | [#65](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/65) | Desempeño | Carga de página ≤ 3 s, incluso en picos de inscripción |
| RNF-02 | [#66](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/66) | Desempeño | Respuesta ≤ 500 ms en interacciones críticas (registro, información del evento) |
| RNF-03 | [#67](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/67) | Disponibilidad | Uptime mensual ≥ 99.9 % |
| RNF-04 | [#68](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/68) | Usabilidad | SUS ≥ 80 |
| RNF-08 | [#69](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/69) | Seguridad | Autenticación multifactor disponible en el 100 % de las cuentas |
| RNF-09 | [#70](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/70) | Seguridad | 100 % de los datos sensibles cifrados |
| RNF-10 | [#71](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/71) | Fiabilidad | Éxito ≥ 95 % en registro y gestión de eventos |
| RNF-11 | [#72](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/72) | Mantenibilidad | MTTR < 24 h en incidentes críticos |
| RNF-13 | [#73](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/73) | Desempeño | Recursos publicitarios con carga asíncrona y diferida ≤ 400 ms |
| RNF-14 | [#74](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/74) | Desempeño | Lectura y validación de cada QR < 300 ms |
| RNF-15 | [#75](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/75) | Fiabilidad | Validación de ingresos sin conexión con el padrón local (sin meta numérica) |
| RNF-16 | [#76](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/76) | Fiabilidad | 0 pases usados más de una vez tras la sincronización idempotente |
| RNF-17 | [#77](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/77) | Seguridad | Padrón local de asistentes 100 % cifrado |

### 1.1 Procesos vs. requisitos de calidad (no funcionales)

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de requisitos de calidad? (Cuál/Cuáles Requisitos) | Cómo se involucra |
|---|---|---|
| Planificación del Proyecto | **No directamente** | Reserva tiempo y recursos para las actividades que construyen y prueban los RNF (por ejemplo, las pruebas de carga), pero no define, construye ni verifica ninguno. |
| Evaluación y Control del Proyecto | **No directamente** | Mide el avance frente a la línea base de alcance, tiempo y costo; reporta el estado de los RNF que otros procesos verifican, sin producirlos. |
| Gestión de Riesgos | **Indirectamente** — RNF-01, RNF-02, RNF-10, RNF-13 a RNF-16 | Convierte la incertidumbre técnica de esos umbrales (picos de concurrencia, red inestable en recintos, banners de terceros) en riesgos con plan de respuesta (ver 1.2). |
| Gestión de la Configuración | **Sí** — RNF-11 (y control de la línea base de los 13 RNF) | Las versiones etiquetadas permiten aislar y revertir el cambio que causó un incidente, condición para cerrar incidentes críticos en menos de 24 h. Además, cualquier cambio a un RNF queda versionado en su issue. |
| Aseguramiento de la Calidad | **Sí** — los 13 RNF | Verifica objetivamente que cada RNF tenga métrica y umbral, que exista evidencia de su verificación y que las no conformidades se cierren. Un ejemplo ya detectable: RNF-15 no tiene meta numérica. |
| Gestión de la Información | **No directamente** | Mantiene la documentación en la wiki donde se consultan los RNF, pero no los realiza ni los verifica. |
| Definición de Requisitos | **Sí** — los 13 RNF | Los especificó (característica, métrica y umbral) en el Paso 2 y mantiene su trazabilidad a NEG/NI. Un RNF mal especificado se propaga a diseño y pruebas. |
| Arquitectura y Diseño | **Sí** — RNF-01, RNF-02, RNF-03, RNF-04, RNF-08, RNF-09, RNF-10, RNF-13, RNF-14, RNF-15, RNF-16, RNF-17 | Sus decisiones fijan si los umbrales son alcanzables: estrategia de caché y paginación (01, 02), redundancia (03), prototipos accesibles (04), proveedor MFA (08), cifrado en reposo (09), manejo transaccional del registro (10), carga diferida de banners (13), validación local del QR (14), almacenamiento local cifrado (15, 17) y diseño de la sincronización idempotente (16). |
| Implementación | **Sí** — RNF-01, RNF-02, RNF-04, RNF-08, RNF-09, RNF-10, RNF-13, RNF-14, RNF-15, RNF-16, RNF-17 | Materializa en código las decisiones de diseño (carga diferida de banners, módulo móvil de lectura QR sin conexión, cifrado en PostgreSQL) y las comprueba con pruebas unitarias. |
| Integración | **Sí** — RNF-02, RNF-08, RNF-10, RNF-13, RNF-15, RNF-16 | Ensambla frontend, backend y servicios externos: la latencia extremo a extremo (02), el segundo factor del proveedor MFA (08), pagos y notificaciones dentro del registro (10), recursos de terceros en las vistas (13), el paso de modo sin conexión a conexión (15) y la sincronización idempotente del padrón (16). |
| Verificación y Validación | **Sí** — RNF-01, RNF-02, RNF-04, RNF-08, RNF-09, RNF-10, RNF-13 a RNF-17; **parcial** en RNF-03 y RNF-11 | Ejecuta pruebas de carga, seguridad, campo QR sin conexión y usabilidad (SUS). RNF-03 y RNF-11 solo se pueden medir en operación; antes del lanzamiento se cubren con pruebas de conmutación y simulacros de incidente. |
| Transición | **Sí** — RNF-03, RNF-11 | Aprovisiona la infraestructura productiva con alta disponibilidad y configura el monitoreo de incidencias del que depende el MTTR. |

### 1.2 Procesos vs. riesgos

El análisis se apoya en los **7 riesgos** registrados en el Paso 5 ([[05a-Intro-Gestion-Riesgos]], Issues `[RSG-01]` a `[RSG-07]` en la vista **Registro de Riesgos** del Project), que también fundamentan la reserva de contingencia de [[06b-Presupuesto-Curva-S]]:

| ID | Riesgo | Requisitos afectados | Fase donde impacta |
|---|---|---|---|
| RSG-01 | Picos de concurrencia en las inscripciones degradan respuesta y tasa de éxito | RNF-01, RNF-02, RNF-03, RNF-10 | Incremento 1 |
| RSG-02 | Fallos de red y desincronización QR | RNF-14 a RNF-17 | Incremento 3 |
| RSG-03 | Banners de patrocinadores sobrecargan las vistas del evento | RNF-13, RNF-01, RNF-02 | Incremento 4 |
| RSG-04 | Fallas o cambios en servicios externos (pagos, MFA, notificaciones, mapas) | RNF-08, RNF-10; RI-06 a RI-09 | Incremento 1 |
| RSG-05 | Subestimación del esfuerzo de 11 módulos y 52 RF | NEG-05 | Todo el proyecto |
| RSG-06 | Vulnerabilidades que expongan datos sensibles o credenciales | RNF-08, RNF-09, RNF-17 | Incremento 4 |
| RSG-07 | Pérdida de integridad o trazabilidad de artefactos | — | Todo el proyecto |

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de riesgos? (Cuál/Cuáles Riesgos) | Cómo se involucra |
|---|---|---|
| Planificación del Proyecto | **Sí** — RSG-05 | La estimación (FPA y Planning Poker) y las reservas de contingencia determinan si el plazo de seis meses es realista. |
| Evaluación y Control del Proyecto | **Sí** — RSG-05 | Detecta desviaciones del cronograma a tiempo y dispara acciones correctivas antes de que comprometan el hito de entrega. |
| Gestión de Riesgos | **Sí** — RSG-01 a RSG-07 | Es el proceso que identifica, analiza, trata y monitorea todos los riesgos (Paso 5). |
| Gestión de la Configuración | **Sí** — RSG-07 | Ramas, Pull Requests y líneas base evitan que el trabajo de un integrante sobrescriba el de otro y permiten reconstruir cualquier versión. |
| Aseguramiento de la Calidad | **Sí** — RSG-06, RSG-07 | Las revisiones cruzadas incluyen chequeos de seguridad (manejo de credenciales y datos sensibles) y de adherencia al flujo de trabajo. |
| Gestión de la Información | **Sí** — RSG-07 | La taxonomía documental de la wiki y el índice de entregables reducen la pérdida de información entre integrantes. |
| Definición de Requisitos | **Sí** — RSG-04, RSG-05 | Las interfaces externas marcadas como *(supuesto)* en [[02e-Requisitos-Interfaz]] (RI-06, RI-08) son fuente de incertidumbre, y el tamaño del alcance (52 RF) presiona el plazo. |
| Arquitectura y Diseño | **Sí** — RSG-01, RSG-02, RSG-03, RSG-04, RSG-06 | Diseña para escalar en picos, operar sin red, cargar banners de forma diferida, aislar los servicios externos tras adaptadores con tiempos límite y reintentos, e incorporar la seguridad desde el diseño. |
| Implementación | **Sí** — RSG-02, RSG-03, RSG-05, RSG-06 | Es donde los riesgos técnicos se materializan como defectos, y la construcción de los 11 módulos es el tramo más largo del cronograma. |
| Integración | **Sí** — RSG-02, RSG-04, RSG-05 | La sincronización del padrón al reconectar y la conexión con los servicios externos se resuelven aquí; los problemas de interfaz descubiertos tarde retrasan la entrega. |
| Verificación y Validación | **Sí** — RSG-01, RSG-02, RSG-03, RSG-04, RSG-06 | Las pruebas de carga, de campo sin conexión, de desempeño con banners, con los sandboxes externos y de seguridad detectan si los riesgos técnicos se materializaron. |
| Transición | **Sí** — RSG-01, RSG-04 | La capacidad productiva debe absorber los picos reales, y las credenciales productivas de los servicios externos se configuran en el despliegue. |

### 1.3 Procesos vs. ruta crítica del cronograma

En el cronograma del Paso 6 ([[06b-Presupuesto-Curva-S]] y vista **Roadmap** del Project), la ruta crítica está compuesta por **21 actividades** con holgura cero (`ACT-03 → ACT-04 → ACT-07 → ... → ACT-22 → ACT-24 → ACT-26 → ACT-27`) encadenadas a través de los hitos `H1` a `H6`, con una duración esperada de **116.68 días hábiles**. Como el modelo de ciclo de vida es de **flujo único** (`docs/mapa-procesos.md`), la cadena de los 6 procesos clave conforma dicha ruta crítica (mientras los procesos estratégicos y de apoyo corren en paralelo, con holgura). Para el análisis consolidado, las actividades críticas se agrupan en los seis tramos funcionales del ciclo:

| Tramo | Actividades críticas del tramo (Paso 6) | Proceso que lo ejecuta |
|---|---|---|
| T0 | Refinar y aprobar la línea base de requisitos en la Fase 0 (`H1`) | Definición de Requisitos |
| T1 | Definir la arquitectura base, el modelo de datos y el esquema de validación sin conexión (`ACT-04`, cierre de `H1`) | Arquitectura y Diseño |
| T2 | Construir los módulos de los incrementos 1 a 4 —destacando el núcleo de registro (`MOD-01` a `MOD-03`) y acreditación QR (`MOD-11`, `ACT-15`) | Implementación |
| T3 | Integrar en *staging* cada incremento con los servicios externos (`ACT-08` en adelante) y la sincronización del padrón | Integración |
| T4 | Ejecutar la verificación y validación por incremento (`H2` a `H5`): pruebas funcionales, carga, seguridad, campo QR sin conexión y usabilidad | Verificación y Validación |
| T5 | Desplegar en producción con alta disponibilidad y monitoreo, y entregar al cliente (`ACT-24`, `ACT-26`, `ACT-27`, cierre de `H6`) | Transición |

| Proceso del ciclo de vida | ¿Está involucrado en la ruta crítica del cronograma? (Cuál/Cuáles Actividades) | Cómo se involucra |
|---|---|---|
| Planificación del Proyecto | **No** | El plan se aprueba en actividades con holgura al inicio; las replanificaciones durante la ejecución corren en paralelo. |
| Evaluación y Control del Proyecto | **No** (vigila la ruta, no está en ella) | Monitorea el avance de T0 a T5 frente a los hitos H1–H6 y la curva S, y activa acciones correctivas cuando un tramo consume su duración estimada. |
| Gestión de Riesgos | **No** | Corre en paralelo; sus planes de respuesta protegen los tramos más expuestos (T2 y T3). |
| Gestión de la Configuración | **No** | Corre en paralelo; las líneas base marcan el cierre de T1, T3 y T5. |
| Aseguramiento de la Calidad | **No** | Sus revisiones corren en paralelo a cada tramo y no tienen duración propia en la ruta. |
| Gestión de la Información | **No** | Corre en paralelo. |
| Definición de Requisitos | **Sí** — T0 | Abre la ruta en la Fase 0: sin requisitos aprobados no empieza el diseño. |
| Arquitectura y Diseño | **Sí** — T1 | Ningún módulo puede construirse sin arquitectura y modelo de datos (`H1`); un retraso aquí desplaza toda la cadena. |
| Implementación | **Sí** — T2 | Es el tramo de mayor duración (11 módulos, 52 RF) y el de mayor variabilidad en el cronograma PERT (Incrementos 1 y 3). |
| Integración | **Sí** — T3 | Depende de que todos los componentes y los sandboxes externos estén disponibles; los problemas de interfaz aparecen tarde y retrasan T4. |
| Verificación y Validación | **Sí** — T4 | Los defectos encontrados obligan a retrabajo antes de cerrar cada hito (`H2` a `H5`). |
| Transición | **Sí** — T5 | Cierra la ruta (`H6`): el aprovisionamiento con alta disponibilidad y la entrega al cliente marcan el fin del plazo. |

## 2. Selección consolidada (mínimo 3, principio de Pareto)

### 2.1 Análisis de causa raíz

Las tablas anteriores muestran en qué procesos **interviene** cada requisito, riesgo o tramo, pero intervenir no es lo mismo que ser causa raíz: Verificación y Validación, por ejemplo, detecta un incumplimiento de RNF-14, pero el incumplimiento nace en la decisión de diseño que lo hizo posible. Para aplicar Pareto se tomaron los **26 fallos posibles** que salen de las tres tablas (13 RNF incumplidos, 7 riesgos materializados y 6 tramos retrasados) y se asignó cada uno al proceso donde se toma la decisión que lo determina:

| Proceso | Fallos de los que sería causa raíz | N.º | % | % acumulado |
|---|---|---|---|---|
| Arquitectura y Diseño | RNF-01, RNF-02, RNF-04, RNF-13, RNF-14, RNF-15, RNF-17, RSG-01, RSG-03, T1 | 10 | 38.5 | 38.5 |
| Integración | RNF-08, RNF-10, RNF-16, RSG-02, RSG-04, T3 | 6 | 23.1 | 61.5 |
| Implementación | RNF-09, RSG-06, T2 | 3 | 11.5 | 73.1 |
| Transición | RNF-03, RNF-11, T5 | 3 | 11.5 | 84.6 |
| Planificación del Proyecto | RSG-05 | 1 | 3.8 | 88.5 |
| Definición de Requisitos | T0 | 1 | 3.8 | 92.3 |
| Gestión de la Configuración | RSG-07 | 1 | 3.8 | 96.2 |
| Verificación y Validación | T4 | 1 | 3.8 | 100.0 |
| Evaluación y Control, Gestión de Riesgos, Aseguramiento de la Calidad, Gestión de la Información | — (detectan, controlan o tratan fallos, pero no los originan) | 0 | 0.0 | 100.0 |

Tres procesos concentran el **73.1 %** de los fallos posibles. Implementación y Transición empatan con tres fallos cada uno; el desempate favorece a Implementación porque sus fallos ocurren dentro de los seis meses de desarrollo y sobre el tramo más largo de la ruta crítica (T2), mientras que RNF-03 y RNF-11 se miden en operación, después de la entrega. Se excluyen además Gestión de Riesgos, Planificación del Proyecto y Evaluación y Control porque su *tailoring* ya se hace en los Pasos 5 y 6.

### 2.2 Procesos seleccionados

| Proceso | Relacionado con (calidad / riesgos / ruta crítica) | Justificación de la selección |
|---|---|---|
| [[07c-Proceso-Arquitectura-Diseno]] — Arquitectura y Diseño | Calidad, riesgos y ruta crítica | Es causa raíz de 10 de los 26 fallos posibles (38.5 %). Las decisiones más exigentes del dominio se toman aquí: validación QR local en menos de 300 ms con padrón cifrado y sincronización idempotente, carga diferida de banners sin afectar el flujo de registro y escalabilidad en picos de inscripción. Un error de arquitectura no se corrige en pruebas: obliga a rediseñar, y como abre la ruta crítica (T1), desplaza todo el cronograma. |
| [[07d-Proceso-Integracion]] — Integración | Calidad, riesgos y ruta crítica | Es causa raíz de 6 fallos (23.1 %). EventMaster depende de cuatro servicios externos, dos de ellos aún supuestos (RI-06 pagos, RI-08 mapas), y de que la sincronización del padrón sea idempotente (RNF-16). Además, el check-in en MOD-11 habilita la encuesta de MOD-08, una dependencia entre módulos que solo se prueba al integrar. Los problemas de interfaz aparecen tarde y retrasan T3 y T4. |
| [[07e-Proceso-Implementacion]] — Implementación | Calidad, riesgos y ruta crítica | Es causa raíz de 3 fallos (11.5 %) y completa el 73.1 % acumulado. Concentra el tramo más largo y variable de la ruta crítica (T2: 11 módulos, 52 RF), y en ella se origina el riesgo de seguridad más grave (`RSG-06`): un error de cifrado expone datos sensibles (RNF-09) aunque el diseño sea correcto. |

> Cada proceso de esta tabla tiene su página de caracterización, creada a partir del molde [[07b-Molde-Caracterizacion-Proceso]] y enlazada desde `_Sidebar.md`.