# Paso 4.4 — Modelo de Ciclo de Vida

_Definición formal del modelo de ciclo de vida del proyecto, a partir del mapa de procesos generado en el Paso 3 (ver `docs/mapa-procesos.md` y [[03a-Mapa-Procesos-Caracterizacion]])._

## 1. Modelo seleccionado

**Modelo iterativo e incremental, precedido por una fase inicial de investigación y diseño.**

- **Incremental:** el producto no se entrega de una sola vez; se construye en **cuatro incrementos** funcionales sucesivos, cada uno compuesto por módulos completos de EventMaster (`MOD-01` a `MOD-11`) y integrado con lo ya construido.
- **Iterativo:** dentro de cada incremento el trabajo se hace en **iteraciones cortas (2–3 semanas)** que terminan en una revisión con retroalimentación. Esa retroalimentación puede reabrir requisitos o diseño del resto del producto; es decir, se revisita lo ya hecho en lugar de asumirlo definitivo.
- **Fase inicial:** antes del primer incremento hay una **Fase 0** (Definición de Requisitos + Arquitectura y Diseño) que fija una línea base. Es el equivalente a la "fase de investigación y diseño inicial" del enunciado.

> Es el modelo que representa el workflow `mapa-procesos-flujo-unico.yml`: los 6 procesos clave forman **un solo flujo** (no hay ramas simultáneas), y el carácter iterativo e incremental se documenta aquí, porque un encadenamiento con `needs:` solo puede expresar una pasada lineal.

## 2. Diagrama del modelo de ciclo de vida

Modelo de ciclo de vida iterativo e incremental de EventMaster
![alt text](Ciclo-de-vida-EventMaster.drawio.png)

_Figura 1. Modelo de ciclo de vida: Fase 0, incrementos 1 a 4 con sus bucles de retroalimentación, Transición y procesos transversales._

Archivo editable de la figura: [Ciclo-de-vida-EventMaster.drawio] (se abre en <https://drive.google.com/file/d/14k8HPlkIbPHzgobfe3x8Jzs0373RQWCy/view?usp=sharing>).

## 3. Orden y relación entre los procesos seleccionados

### 3.1 Fase 0 — Investigación y diseño inicial (se ejecuta una vez)

| Orden | Proceso (Paso 3) | Relación con el siguiente | Criterio de salida |
|---|---|---|---|
| 1 | Definición de Requisitos | Entrega la línea base de requisitos que **alimenta** a Arquitectura y Diseño. | Actores, necesidades, interfaces y `RF`/`RNF` registrados en Issues; cada `RF` con criterios de aceptación y cada `RNF` con métrica y umbral. |
| 2 | Arquitectura y Diseño | Entrega la arquitectura y el diseño que **restringen** a Implementación. | Arquitectura frontend–backend (React / API REST / PostgreSQL), modelo de datos, esquema offline cifrado y prototipos UI/UX aprobados, más el plan de pruebas y los criterios de aceptación por incremento (insumo de Verificación y Validación). **Hito H1.** |

La Fase 0 tiene un tiempo acotado (4 semanas) a propósito: se diseña lo suficiente para que los incrementos arranquen con una arquitectura estable, y lo que no se pueda decidir todavía se refina en las revisiones de incremento.

### 3.2 Ciclo de cada incremento (se repite 4 veces)

| Orden | Proceso (Paso 3) | Qué recibe | Qué entrega | Criterio de salida |
|---|---|---|---|---|
| 3 | Implementación | Historias de usuario priorizadas del incremento y el diseño de la Fase 0. | Módulos funcionales del incremento. | Historias terminadas y pruebas unitarias pasando. |
| 4 | Integración | Módulos implementados **más** lo entregado por los incrementos anteriores y los servicios externos (pagos, notificaciones, mapas, MFA). | Sistema integrado en staging. | Pruebas de integración y de regresión pasando. |
| 5 | Verificación y Validación | Sistema integrado, criterios de aceptación y los `RNF` que aplican al incremento. | Reporte de pruebas y defectos. | Sin defectos críticos abiertos; criterios de aceptación del incremento cumplidos. |
| — | Revisión del incremento | Incremento validado. | Acta de revisión, backlog repriorizado y solicitudes de cambio. | Decisión explícita: continuar, ajustar requisitos/diseño o corregir. **Hito H2 a H5.** |

Los **bucles** del modelo son cuatro, todos visibles en el diagrama (flechas punteadas):

1. **Corrección dentro del incremento:** los defectos que detecta Verificación y Validación regresan a Implementación (`defectos a corregir`).
2. **Siguiente incremento:** la revisión cierra el incremento y entrega a Implementación un backlog repriorizado con la retroalimentación recibida.
3. **Cambios a la línea base:** si la revisión produce cambios de requisitos o de diseño, el control de cambios del proceso de Evaluación y Control los aprueba y se **reabre la línea base H1** (Definición de Requisitos y Arquitectura y Diseño).
4. **Evolución post-lanzamiento:** tras la Transición, la retroalimentación de usuarios reales inicia un nuevo ciclo. Ese ciclo **queda fuera del alcance** de este contrato (ver [[04b-Declaracion-Alcance]]), pero el modelo lo contempla porque el enunciado lo exige.

Cada incremento **acumula** al anterior: Integración siempre ensambla lo nuevo con lo ya entregado, de modo que el último incremento termina con el sistema completo.

### 3.3 Cierre — Transición

| Orden | Proceso | Relación | Criterio de salida |
|---|---|---|---|
| 6 | Transición | Solo arranca cuando el incremento 4 fue validado; recibe el prototipo verificado y validado. | Plataforma desplegada, monitoreo activo, documentación de usuario y acta de entrega. **Hito H6.** |

### 3.4 Procesos estratégicos y de apoyo (transversales)

Los 6 procesos de [[03a-Mapa-Procesos-Caracterizacion]] que no son clave **no forman parte de la secuencia**: corren durante todo el ciclo y se activan en cada iteración.

| Proceso | Cómo se relaciona con el ciclo |
|---|---|
| Planificación del Proyecto | Produce la línea base (alcance, EDT, cronograma, presupuesto) y se actualiza al cierre de cada incremento. |
| Evaluación y Control | Mide el avance por iteración contra los hitos y gestiona las solicitudes de cambio que nacen en la revisión. |
| Gestión de Riesgos | Revisa el registro de riesgos al cierre de cada incremento. |
| Gestión de la Configuración | Versiona el código y las líneas base de cada incremento. |
| Aseguramiento de la Calidad | Revisión cruzada de artefactos y verificación de adherencia al flujo de trabajo en cada incremento. |
| Gestión de la Información | Mantiene la wiki, el índice de entregables y la trazabilidad entre issues y wiki. |

### 3.5 Distribución de módulos por incremento

La asignación sigue dos criterios: **dependencias** entre módulos y **reducir pronto los riesgos técnicos** más altos. Es una propuesta que se confirma con el cronograma del Paso 6.

| Incremento | Semanas (referencia) | Módulos | Razón del orden |
|---|---|---|---|
| Fase 0 | 1–4 | — (requisitos y diseño) | Línea base antes de construir. |
| 1 · Núcleo y registro | 5–10 | `MOD-00` base transversal, `MOD-01` usuarios y perfiles, `MOD-02` eventos, `MOD-03` registro e invitaciones, `MOD-07` notificaciones | Es el flujo principal del enunciado (crear evento → registrarse → recibir confirmación). Valida pronto el umbral crítico de 500 ms y la concurrencia de registro. |
| 2 · Logística y planificación | 11–15 | `MOD-04` proveedores, `MOD-05` agenda y horarios, `MOD-06` presupuesto | Dependen de que existan los eventos. La agenda debe existir antes del control de aforo por actividad. |
| 3 · Acreditación y evaluación | 16–20 | `MOD-11` acreditación QR y control de acceso, `MOD-08` retroalimentación y satisfacción | Es el módulo de mayor riesgo (offline cifrado, sincronización idempotente, < 300 ms) y deja un incremento de margen. La encuesta depende de la asistencia efectiva registrada por QR. |
| 4 · Patrocinadores y consolidación | 21–24 | `MOD-10` patrocinadores y visibilidad de marca, `MOD-09` administración y reportes, pruebas de carga y endurecimiento de `RNF` | Los reportes necesitan datos de todos los módulos; el módulo de patrocinadores es independiente y no bloquea el flujo principal. |
| Transición | 25–26 | — | Despliegue, monitoreo y entrega. |

## 4. Justificación

### 4.1 Lo que dice el enunciado de EventMaster

El enunciado ya describe el modelo:

- _"con una fase de investigación y diseño inicial que dará paso al desarrollo ágil del software"_ → **Fase 0 seguida de incrementos**.
- _"La evolución del producto se basará en la retroalimentación continua de los usuarios a lo largo de su desarrollo"_ → **revisiones de incremento con retroalimentación** que modifican el backlog (iterativo).
- _"se adapten a las necesidades cambiantes de los organizadores"_ → los requisitos **no se congelan** del todo; hay un cauce de cambios.
- _"un prototipo funcional que, tras la fase de pruebas, se lanzará al mercado"_ → cada incremento pasa por Verificación y Validación y solo el producto validado entra a Transición.
- _"período estimado de seis meses"_ → plazo cerrado, que obliga a priorizar y entregar por partes.

### 4.2 Lo que dicta el dominio

- **Módulos separables con dependencias claras:** los 11 módulos se pueden agrupar y entregar en orden sin que cada uno espere a que todos los demás estén listos.
- **Riesgos técnicos que conviene validar pronto:** concurrencia en picos de registro, QR offline con sincronización idempotente e integraciones externas. Un modelo en cascada los descubriría en la fase de pruebas final, ya sin tiempo para corregir.
- **Requisitos no funcionales verificables por partes:** el umbral de 500 ms, la carga de 3 s o la accesibilidad WCAG 2.1 se pueden medir en cada incremento, no solo al final.
- **Las dos extensiones del equipo** (patrocinadores y QR) se encajan como incrementos, sin alterar el flujo principal ya validado.

### 4.3 Lo que exige la gestión

- El **PMP** requiere una línea base (alcance, EDT, cronograma PERT, presupuesto). La Fase 0 la da; un modelo ágil puro, sin diseño inicial, no permitiría planificar con ese nivel de detalle.
- El proceso **Evaluación y Control** de [[03a-Mapa-Procesos-Caracterizacion]] ya está definido "por iteración" y los hitos H1–H6 se convierten directamente en los Milestones del Paso 6.

### 4.4 Modelos considerados y descartados

| Modelo | Por qué no |
|---|---|
| Cascada | No admite la retroalimentación continua ni el cambio de necesidades que exige el enunciado; los defectos de integración y de rendimiento aparecerían tarde. |
| Paralelo (dos o más ramas simultáneas) | No hay ramas independientes de tipo hardware/software; la rúbrica reserva `mapa-procesos-paralelo.yml` a ese caso. Con 5 integrantes y una sola base de código, el flujo es único. |
| Espiral | Aporta gestión de riesgo por ciclo, pero con mayor sobrecarga de gestión de la que justifican 6 meses y 5 personas. El riesgo se cubre con el proceso transversal de Gestión de Riesgos. |
| Ágil puro (Scrum sin fase inicial) | El enunciado exige una fase inicial de investigación y diseño, y el PMP exige una línea base planificable. |

### 4.5 Limitaciones y adaptaciones

- **Normativa:** las cláusulas verificadas de la ISO/IEC/IEEE 12207:2017: 1.4 (Limitations) y 5.4.2 (Life cycle model for the software system) (no prescribe un modelo único), junto con 1.3 (Field of application) y 5.7 (Process application) (aplicación concurrente, iterativa, recursiva e incremental).
- **Contexto académico:** no hay un cliente real que valide los incrementos; el rol del cliente lo asume el equipo docente en sesiones de revisión y los "usuarios" de las pruebas SUS son usuarios de prueba.
- **Riesgo propio del modelo — creep de alcance:** que cada revisión añada requisitos. Se controla con el proceso de control de cambios (solicitud → evaluación de impacto → aprobación), que se detalla en el contrato (cláusula de cambios de alcance).
- **Riesgo propio del modelo — diseño inicial insuficiente:** se mitiga con la Fase 0 acotada y una revisión de arquitectura al cierre de cada incremento.
- **Cronograma:** las semanas de la tabla 3.5 son de referencia. Los valores definitivos salen de PERT y de la ruta crítica en el Paso 6.

