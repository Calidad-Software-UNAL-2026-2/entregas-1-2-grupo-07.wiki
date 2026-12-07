# Paso 7c — Caracterización del proceso: Arquitectura y Diseño

> Página creada a partir del molde [[07b-Molde-Caracterizacion-Proceso]]. Ejercicio de *tailoring* del Paso 7 · A (proceso 1).

---

## 1. Identificación del proceso

- **Nombre del proceso:** Arquitectura y Diseño. En la ISO/IEC/IEEE 12207:2017 corresponde a dos procesos técnicos: **6.4.4 Definición de la arquitectura** y **6.4.5 Definición del diseño**.
- **Relacionado con (de la tabla de selección de 07a):** Calidad / Riesgos / Ruta crítica
- **Justificación de la selección:** Es causa raíz de 12 de los 30 fallos posibles (40.0 %). Las decisiones más exigentes del dominio se toman aquí: validación QR local en menos de 300 ms con padrón cifrado y sincronización idempotente, carga diferida de banners sin afectar el flujo de registro, escalabilidad ante 1 000 usuarios concurrentes (RNF-06) y diseño accesible WCAG 2.1 AA (RNF-05). Un error de arquitectura no se corrige en pruebas: obliga a rediseñar, y como abre la ruta crítica (T1), desplaza todo el cronograma.

### 1.1 Documentos complementarios

| Página / artefacto | Qué contiene | Relación con este documento |
|---|---|---|
| [[07a-Aplicacion-Normativa]] | Identificación y selección de procesos | Origen de la selección de este proceso |
| [[03a-Mapa-Procesos-Caracterizacion]] | Entradas, actividades, salidas y recursos de Arquitectura y Diseño | Caracterización base que aquí se adapta a la norma |
| Issues `[RNF-01]` a `[RNF-17]` | 17 requisitos no funcionales con métrica y umbral | Impulsores de la arquitectura y criterios de evaluación |
| [[02e-Requisitos-Interfaz]] | RI-01 a RI-15 | Contexto y límites del sistema |
| [[05a-Intro-Gestion-Riesgos]] e Issues `[RSG-01]` a `[RSG-07]` | Registro de Riesgos del Paso 5 | Riesgos técnicos que condicionan las decisiones arquitectónicas (`RSG-01`, `RSG-02`, `RSG-03`, `RSG-04` y `RSG-06`) |
| [[07d-Proceso-Integracion]] | Caracterización del proceso de Integración | Recibe las interfaces definidas aquí |
| [[07e-Proceso-Implementacion]] | Caracterización del proceso de Implementación | Construye los elementos diseñados aquí |

---

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

> **Referencia normativa.** Las cláusulas seleccionadas corresponden a la traducción literal al español del texto oficial de las secciones 6.4.4.3 y 6.4.5.3 de la ISO/IEC/IEEE 12207:2017; el número indica actividad y tarea.

**Contexto que justifica la adaptación.** El propósito de 6.4.4 es generar alternativas de arquitectura, elegir la que atiende las preocupaciones de los interesados y cumple los requisitos, y expresarla en vistas coherentes; el de 6.4.5 es dar el detalle suficiente sobre cada elemento para que pueda implementarse de forma coherente con esa arquitectura. En EventMaster la tecnología ya está fijada (React y PostgreSQL), el equipo es de cinco personas, el plazo es de seis meses y el modelo es iterativo e incremental. Por eso se aplican con profundidad las actividades que convierten los RNF críticos en decisiones verificables (preparación, candidatas, relación con el diseño y evaluación) y se omiten las de gobierno formal y marcos de arquitectura, pensadas para organizaciones con varios arquitectos y sistemas de larga vida.

### 2.1 Proceso 6.4.4 — Definición de la arquitectura

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **a) Preparar la definición de la arquitectura** — 6.4.4.3 a) 1) "Revisar la información pertinente e identificar los impulsores clave de la arquitectura." | **Se aplica** | Los impulsores ya están escritos en Issues: desempeño y escalabilidad (RNF-01, RNF-02, RNF-06, RNF-13, RNF-14), usabilidad y accesibilidad (RNF-04, RNF-05), operación sin conexión (RNF-15, RNF-16) y seguridad (RNF-08, RNF-09, RNF-17), más la restricción tecnológica React/PostgreSQL. Si no se identifican primero, la arquitectura se elige por costumbre y no por los requisitos. |
| a) 2) "Identificar las preocupaciones de los interesados." | **Se aplica** | Cada actor de [[02b-Actores]] tiene una preocupación distinta: el personal logístico necesita validar sin red, el patrocinador necesita métricas confiables y el asistente necesita rapidez y accesibilidad en el móvil (RNF-05). Esas preocupaciones se convierten en los puntos de vista de la actividad b). |
| a) 3) "Definir la hoja de ruta, el enfoque y la estrategia de la definición de la arquitectura." | **Parcial** | La estrategia se reduce a una decisión: la arquitectura base se define completa en la Fase 0 (tramo T1, cierre del hito H1) y luego solo se refina por incremento. No se elabora una hoja de ruta separada, porque el modelo iterativo e incremental ya la fija. |
| a) 4) "Definir los criterios de evaluación con base en las preocupaciones de los interesados y en los requisitos clave." | **Se aplica** | Los criterios son los umbrales de los RNF (≤ 500 ms con 1 000 usuarios concurrentes en RNF-02/RNF-06, < 300 ms en QR, validación sin conexión, WCAG 2.1 AA y cifrado al 100 %), lo que permite comparar candidatas con números y no con opiniones. |
| a) 5) y 6) Sistemas habilitantes (identificarlos y planificarlos; obtener acceso) | **No se aplica** | Ya están declarados como recursos del proceso en [[03a-Mapa-Procesos-Caracterizacion]] (herramientas de modelado y prototipado, repositorio de GitHub). |
| **b) Desarrollar los puntos de vista de la arquitectura** — b) 1) "Seleccionar, adaptar o desarrollar puntos de vista y tipos de modelo con base en las preocupaciones de los interesados." | **Se aplica** | Bastan tres puntos de vista: contexto (sistema y servicios externos), componentes y despliegue (React, API, PostgreSQL, app móvil de validación) y datos (modelo entidad-relación y padrón local). |
| b) 2) a 4) Marcos de arquitectura, justificación de su elección y técnicas de modelado | **No se aplica** | Adoptar un marco formal (TOGAF, 4+1) no aporta valor en un sistema web de alcance acotado con un solo arquitecto; los tres puntos de vista de b) 1) cubren las preocupaciones identificadas. |
| **c) Desarrollar modelos y vistas de las arquitecturas candidatas** — c) 1) "Definir el contexto y los límites del sistema en términos de interfaces e interacciones con entidades externas." | **Se aplica** | El límite del sistema lo dan las interfaces RI-05 a RI-09 y RI-15 de [[02e-Requisitos-Interfaz]]. Es la entrada directa del proceso de Integración. |
| c) 2) "Identificar las entidades arquitectónicas y las relaciones entre ellas que atienden las preocupaciones clave de los interesados y los requisitos críticos del sistema." | **Se aplica** | Sin entidades explícitas (frontend web, API, base de datos, app de validación, servicio de sincronización) no hay a qué asignar los RNF. |
| c) 3) "Asignar a las entidades arquitectónicas los conceptos, propiedades, características, comportamientos, funciones o restricciones significativos para las decisiones de arquitectura." | **Se aplica** | Cada RNF crítico debe quedar en un responsable concreto: RNF-14, RNF-15 y RNF-17 en la app de validación; RNF-04, RNF-05 y RNF-13 en el frontend web y las vistas del evento; RNF-01, RNF-02 y RNF-06 en la API y PostgreSQL; RNF-16 en el servicio de sincronización. |
| c) 4) "Seleccionar, adaptar o desarrollar modelos de las arquitecturas candidatas." | **Se aplica** | Para la validación de ingresos se modelan dos candidatas (validación en línea contra el servidor y validación local con sincronización diferida), porque es la decisión de mayor riesgo del dominio. |
| c) 5) "Componer vistas, de acuerdo con los puntos de vista, para expresar cómo la arquitectura atiende las preocupaciones de los interesados y cumple los requisitos." | **Parcial** | Las vistas completas se componen solo para la candidata seleccionada; las descartadas quedan como modelos de comparación. |
| c) 6) Armonizar los modelos y las vistas entre sí | **No se aplica** | Con tres vistas elaboradas por el mismo responsable, la coherencia se revisa en la trazabilidad de f) 6) y en la revisión de GP 2.9. |
| **d) Relacionar la arquitectura con el diseño** — d) 1) "Identificar los elementos del sistema que se relacionan con las entidades arquitectónicas y la naturaleza de esas relaciones." | **Se aplica** | Conecta los módulos MOD-01 a MOD-11 con las entidades arquitectónicas, para que Implementación sepa dónde vive cada módulo. |
| d) 2) "Definir las interfaces y las interacciones entre los elementos del sistema y con las entidades externas." | **Se aplica** | Las interfaces internas (API REST, sincronización del padrón) y externas (pagos, MFA, notificaciones, mapas) son el contrato que luego verifica el proceso de Integración. |
| d) 3) "Particionar, alinear y asignar los requisitos a las entidades arquitectónicas y a los elementos del sistema." | **Se aplica** | Completa lo que el Paso 2 dejó con profundidad acotada (agrupación lógica por módulo, sin asignación a componentes): aquí cada RF y RNF queda asignado a un componente. |
| d) 4) Asociar los elementos y entidades a características de diseño | **No se aplica** | Se cubre en 6.4.5 b) 1), donde las características se transforman en el diseño de cada elemento. |
| d) 5) "Definir principios para el diseño y la evolución del sistema." | **Se aplica** | Unos pocos principios explícitos guían a todo el equipo en los incrementos siguientes sin consultar al arquitecto en cada decisión (ver la narrativa, 4.5). |
| **e) Evaluar las arquitecturas candidatas** — e) 1) "Evaluar cada arquitectura candidata frente a las restricciones y los requisitos." | **Se aplica** | Cada candidata se contrasta con los umbrales de RNF-14 a RNF-17 y con la restricción React/PostgreSQL. |
| e) 2) "Evaluar cada arquitectura candidata frente a las preocupaciones de los interesados, usando los criterios de evaluación." | **Se aplica** | Se usan los criterios definidos en a) 4); por ejemplo, la preocupación del personal logístico de validar sin red. |
| e) 3) "Seleccionar la(s) arquitectura(s) preferida(s) y registrar todas las decisiones clave y su justificación." | **Se aplica** | Cada decisión queda en un registro de decisiones de arquitectura (ADR) en la wiki; sin justificación escrita, las decisiones se reabren en cada incremento. |
| e) 4) "Establecer la línea base de la arquitectura seleccionada." | **Se aplica** | La línea base es el punto de partida contra el que se controlan los cambios de los incrementos siguientes. |
| **f) Gestionar la arquitectura seleccionada** — f) 2) "Obtener la aceptación explícita de la arquitectura por parte de los interesados." | **Se aplica** | El cliente y los responsables de Implementación e Integración aceptan la línea base antes de construir; así se evita descubrir objeciones cuando ya hay código. |
| f) 4) "Organizar, evaluar y controlar la evolución de los modelos y vistas de la arquitectura, para ayudar a asegurar que se cumpla la intención arquitectónica y que la visión y los conceptos clave se implementen correctamente." | **Parcial** | Solo se controlan los cambios que afectan la línea base, mediante Pull Request revisado por el arquitecto; los ajustes menores de diseño no pasan por este control. |
| f) 6) "Mantener la trazabilidad de la arquitectura." | **Se aplica** | La trazabilidad RNF → componente → ADR permite responder en la sustentación por qué existe cada componente. |
| f) 1), 3), 5) y 7) Gobierno formal de la arquitectura, concordancia y completitud de las entidades, mantenimiento de la estrategia y aporte a líneas base | **No se aplica** | El gobierno formal supone varios arquitectos y comités; aquí hay un solo responsable (GP 2.4). La concordancia la cubren f) 6) y GP 2.9, y el aporte a líneas base ya lo cubren e) 4) y GP 2.6. |

### 2.2 Proceso 6.4.5 — Definición del diseño

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **a) Preparar la definición del diseño del sistema software** — 6.4.5.3 a) 1) "Definir la estrategia de definición del diseño, coherente con el modelo de ciclo de vida seleccionado y con los artefactos de diseño previstos." | **Se aplica** | En un modelo iterativo e incremental, el diseño detallado de cada módulo se hace al inicio del incremento que lo construye, no todo al comienzo. |
| a) 2) "Seleccionar y priorizar los principios y las características de diseño." | **Se aplica** | Hereda los principios de 6.4.4 d) 5) y los prioriza: primero la operación sin conexión y la seguridad, luego el desempeño y la accesibilidad de las vistas. |
| a) 3) y 4) Sistemas habilitantes | **No se aplica** | Ya declarados en [[03a-Mapa-Procesos-Caracterizacion]]. |
| **b) Establecer los diseños relacionados con cada elemento del sistema software** — b) 1) "Transformar las características arquitectónicas y de diseño en el diseño de los elementos del sistema software." | **Se aplica** | Convierte decisiones como "validación local" en un diseño concreto: estructura del padrón, algoritmo de validación y registro local de pases usados. |
| b) 2) Definir y preparar u obtener los habilitadores de diseño | **No se aplica** | No hay habilitadores especiales; se usan las herramientas declaradas. |
| b) 3) Examinar alternativas de diseño y factibilidad | **No se aplica** | Se cubre con la actividad c), que evalúa alternativas con criterios explícitos. |
| b) 4) "Refinar o definir las interfaces entre los elementos del sistema software y con las entidades externas." | **Se aplica** | Detalla los contratos definidos en 6.4.4 d) 2) (endpoints, formatos y códigos de error); es la entrada de la estrategia de integración. |
| b) 5) "Establecer los artefactos de diseño." | **Se aplica** | Modelo entidad-relación en PostgreSQL, especificación de endpoints, esquema del padrón local y prototipos de interfaz accesibles (WCAG 2.1 AA, RNF-05). |
| **c) Evaluar alternativas para obtener los elementos del sistema software** — c) 1) "Determinar las tecnologías requeridas para cada elemento que compone el sistema software." | **Se aplica** | React y PostgreSQL ya están fijados; falta decidir la librería de lectura QR, el almacenamiento local cifrado del dispositivo y los proveedores externos. |
| c) 2) "Identificar alternativas candidatas para los elementos del sistema software." | **Se aplica** | Para cada elemento se consideran construir, comprar (servicio externo) o reutilizar (librería). |
| c) 3) "Evaluar cada alternativa candidata frente a criterios desarrollados a partir de las características de diseño esperadas y de los requisitos del elemento, para determinar su idoneidad para la aplicación prevista." | **Se aplica** | Los criterios salen de los RNF: tiempo de lectura (RNF-14), soporte sin conexión (RNF-15), cifrado (RNF-17) y costo. |
| c) 4) "Elegir las alternativas preferidas entre las soluciones de diseño candidatas para los elementos del sistema software." | **Se aplica** | La elección queda registrada como ADR, igual que las decisiones de arquitectura. |
| **d) Gestionar el diseño** — d) 1) "Registrar el diseño y su justificación." | **Se aplica** | Igual que e) 3) de 6.4.4: sin justificación escrita, las decisiones se reabren en cada incremento. |
| d) 2) "Establecer la trazabilidad entre los elementos del diseño detallado, los requisitos del sistema/software y las entidades arquitectónicas de la arquitectura del sistema software." | **Se aplica** | Cierra la cadena RF/RNF → componente → elemento de diseño, necesaria para que Verificación sepa qué probar en cada elemento. |
| d) 3) Determinar el estado del diseño | **No se aplica** | El monitoreo del estado no se aborda en esta entrega (coherente con la omisión de GP 2.8 en este proceso). |
| d) 4) "Proporcionar los artefactos clave y los elementos de información seleccionados para las líneas base." | **Se aplica** | El diseño de cada incremento entra a línea base al aprobarse su Pull Request (GP 2.6). |

---

## 3. Caracterización según CMMI

> **Referencia normativa.** Las citas corresponden a la traducción oficial al español de los enunciados del modelo CMMI para Desarrollo, versión 1.3.

### 3.1 Objetivo y prácticas genéricas

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **GG 2 Institucionalizar un proceso administrado** — "El proceso se institucionaliza como un proceso administrado." | **Se aplica** | La arquitectura no puede depender de la memoria de una persona: debe planificarse, tener recursos, responsables y control de versiones. |
| GP 2.2 Planificar el proceso — "Establecer y mantener el plan para ejecutar el proceso." | **Se aplica** | Plan breve en la wiki con pasos, orden y criterio de salida (arquitectura en línea base y aceptada). |
| GP 2.3 Proveer recursos — "Proveer los recursos adecuados para ejecutar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso." | **Se aplica** | Herramienta de modelado, repositorio, tiempo del arquitecto y acceso a la documentación de los proveedores externos. |
| GP 2.4 Asignar responsabilidad — "Asignar la responsabilidad y la autoridad para ejecutar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso." | **Se aplica** | Un arquitecto responsable con autoridad sobre la línea base; los desarrolladores diseñan el detalle de sus módulos. |
| GP 2.6 Administrar la configuración — "Colocar los productos de trabajo seleccionados del proceso bajo los niveles apropiados de control." | **Se aplica** | ADR, vistas y modelo de datos en el repositorio; los cambios a la línea base pasan por Pull Request. |
| GP 2.7 Identificar e involucrar a los interesados relevantes — "Identificar e involucrar a los interesados relevantes del proceso según lo planificado." | **Se aplica** | El cliente valida las preocupaciones de a) 2) y acepta la línea base (f) 2)); los responsables de Implementación e Integración revisan las interfaces. |
| GP 2.9 Evaluar objetivamente la adherencia — "Evaluar objetivamente la adherencia del proceso y de los productos de trabajo seleccionados frente a la descripción del proceso, los estándares y los procedimientos, y tratar las no conformidades." | **Se aplica** | Quien diseña no puede ser quien verifica su propio diseño: el responsable de calidad revisa la arquitectura contra los principios y los RNF antes de la línea base. Esta revisión deja evidencia de revisión cruzada. |

*Prácticas genéricas no seleccionadas:* GP 2.1 (no se detallan políticas organizacionales en esta entrega), GP 2.5 (el equipo ya conoce React y PostgreSQL; la capacitación en la librería QR se resuelve dentro del tiempo del incremento), GP 2.8 (el monitoreo del avance lo cubre Evaluación y Control del Proyecto) y GP 2.10 (la aceptación del cliente en f) 2) cumple el papel de revisión con un nivel superior).

### 3.2 Área de proceso Solución Técnica (TS)

Esta área selecciona, diseña e implementa soluciones a los requisitos. Este proceso toma sus dos primeros objetivos; el tercero (SG 3, implementar el diseño) corresponde a [[07e-Proceso-Implementacion]].

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 1 Seleccionar soluciones de componentes de producto** — "Se seleccionan las soluciones de producto o de componentes de producto a partir de soluciones alternativas." | **Se aplica** | Equivale a las actividades c) y e) de 6.4.4: elegir entre candidatas con criterios. |
| SP 1.1 — "Desarrollar soluciones alternativas y criterios de selección." | **Se aplica** | Candidatas de validación (en línea frente a local) y criterios basados en los RNF (6.4.4 a) 4) y c) 4)). |
| SP 1.2 — "Seleccionar las soluciones de componentes de producto con base en los criterios de selección." | **Se aplica** | La selección queda en un ADR (6.4.4 e) 3)). |
| **SG 2 Desarrollar el diseño** — "Se desarrollan los diseños de producto o de componentes de producto." | **Se aplica** | Equivale a la actividad b) de 6.4.5. |
| SP 2.1 — "Desarrollar un diseño para el producto o componente de producto." | **Se aplica** | Diseño detallado por módulo al inicio de cada incremento (6.4.5 b) 1)). |
| SP 2.2 — "Establecer y mantener un paquete de datos técnicos." | **Parcial** | El paquete se reduce a ADR, modelo entidad-relación, especificación de endpoints, esquema del padrón y prototipos; no incluye documentación de fabricación ni de soporte. |
| SP 2.3 — "Diseñar las interfaces de componentes de producto usando criterios establecidos." | **Se aplica** | Los contratos de interfaz siguen criterios explícitos (versionado, idempotencia, tiempos límite) y son la entrada del área de Integración de Producto (PI) en [[07d-Proceso-Integracion]]. |
| SP 2.4 — "Evaluar si los componentes de producto deberían desarrollarse, comprarse o reutilizarse con base en criterios establecidos." | **Se aplica** | Decisión clave del dominio: MFA, pagos, notificaciones y mapas se contratan como servicio; la lectura QR reutiliza una librería; la validación sin conexión y la sincronización se desarrollan. |
| SG 3 Implementar el diseño del producto (SP 3.1 y SP 3.2) | **No se aplica en esta página** | Corresponde al proceso de Implementación ([[07e-Proceso-Implementacion]]). |

---

## 4. Narrativa de implementación consolidada

> **Caso de aplicación.** La consultora ejecuta el proyecto EventMaster en seis meses con un modelo iterativo e incremental. Intervienen cinco roles: el **arquitecto de software** (responsable de este proceso), el **desarrollador backend**, el **desarrollador frontend y móvil**, el **responsable de calidad** y el **director del proyecto**, además de un **representante del cliente**. Entre paréntesis se indica la cláusula que respalda cada decisión. La historia continúa en [[07e-Proceso-Implementacion]] y en [[07d-Proceso-Integracion]].

### 4.1 Institucionalización: un proceso con plan, recursos y responsables

Con la línea base de requisitos aprobada, la consultora decidió que la arquitectura de EventMaster se trataría como un proceso administrado y no como una tarea del "que más sepa" (**GG 2 Institucionalizar un proceso administrado**). El arquitecto escribió en la wiki un plan de una página con los pasos, su orden y el criterio de salida: una arquitectura en línea base, revisada y aceptada por el cliente (**GP 2.2**). El director del proyecto asignó como recursos la herramienta de modelado, el repositorio, dos semanas del arquitecto dentro del tramo T1 y acceso a la documentación técnica de los proveedores de pagos, MFA y notificaciones (**GP 2.3**). Las responsabilidades quedaron claras: el arquitecto con autoridad sobre la línea base y cada desarrollador a cargo del diseño detallado de sus módulos (**GP 2.4**). También se acordó quiénes participarían: el representante del cliente para validar preocupaciones y aceptar la arquitectura, y los desarrolladores para revisar las interfaces (**GP 2.7**).

### 4.2 Preparación: impulsores, preocupaciones y criterios

El arquitecto empezó por revisar la información disponible e identificar los impulsores de la arquitectura (**6.4.4.3 a) 1)**). No tuvo que adivinarlos: estaban en los issues de RNF. Los más exigentes eran validar cada QR en menos de 300 ms (RNF-14), seguir validando sin conexión (RNF-15) sin que ningún pase se use dos veces tras sincronizar (RNF-16), con el padrón local cifrado (RNF-17), sostener hasta 1 000 usuarios concurrentes y 100 eventos activos sin superar los 500 ms en el 95 % de las peticiones (RNF-06 y RNF-02), cumplir accesibilidad WCAG 2.1 nivel AA en las vistas principales (RNF-05) y cargar los banners de patrocinadores en 400 ms o menos sin afectar el registro (RNF-13). Luego identificó las preocupaciones de cada interesado (**a) 2)**). En una sesión con el representante del cliente confirmó que la preocupación principal del personal logístico era "no quedarse sin poder validar cuando se cae el wifi del recinto", la del patrocinador era "que las impresiones se cuenten bien aunque el banner cargue después", y la de los asistentes era contar con vistas rápidas y accesibles desde el móvil.

Con esto, la estrategia se definió en una frase: la arquitectura base se hace completa en la Fase 0 (hito H1) y después solo se refina por incremento (**a) 3)**, parcial). Los criterios de evaluación se tomaron directamente de los umbrales de los RNF (**a) 4)**), de modo que comparar candidatas sería medir, no opinar.

### 4.3 Puntos de vista, contexto y entidades

El arquitecto eligió tres puntos de vista suficientes para esas preocupaciones: contexto, componentes y despliegue, y datos (**6.4.4.3 b) 1)**). No adoptó un marco formal de arquitectura porque no aportaba nada a un sistema de este tamaño. En la vista de contexto dibujó el límite del sistema con las interfaces de la página de requisitos de interfaz: la API interna (RI-05), la pasarela de pagos (RI-06), las notificaciones (RI-07), los mapas (RI-08), el proveedor MFA (RI-09) y la cámara del móvil (RI-15) (**c) 1)**). Después identificó las entidades arquitectónicas y sus relaciones: frontend web en React, API REST, base de datos PostgreSQL, app móvil de validación y servicio de sincronización (**c) 2)**). A cada una le asignó los RNF que debía cumplir: RNF-14, RNF-15 y RNF-17 a la app de validación; RNF-04, RNF-05 y RNF-13 al frontend web y las vistas del evento; RNF-01, RNF-02 y RNF-06 a la API REST y PostgreSQL; y RNF-16 al servicio de sincronización (**c) 3)**).

### 4.4 Dos candidatas para la validación de ingresos

La decisión más delicada era cómo validar los QR en la puerta. Para que la solución saliera de comparar alternativas y no de la primera idea (**TS SG 1 Seleccionar soluciones de componentes de producto**), el arquitecto modeló dos candidatas (**6.4.4.3 c) 4)**; **TS SP 1.1 Desarrollar soluciones alternativas y criterios de selección**):

- **Candidata A — validación en línea:** el móvil lee el QR y consulta al servidor si el pase es válido.
- **Candidata B — validación local:** antes del evento, el móvil descarga el padrón cifrado de asistentes confirmados, valida cada QR contra esa copia y marca el pase como usado en un registro local. Al recuperar la conexión, sincroniza con el servidor de forma idempotente: si un pase llega marcado como usado desde dos dispositivos, el servidor acepta el primero y registra el segundo como anomalía.

Evaluó ambas contra las restricciones y los requisitos (**e) 1)**) y contra las preocupaciones de los interesados con los criterios definidos (**e) 2)**). La candidata A incumplía RNF-15 por definición y ponía en riesgo RNF-14, porque una red saturada en un evento masivo supera fácilmente los 300 ms. La B cumplía RNF-14 y RNF-15, y RNF-16 y RNF-17 dependían de diseñar bien el cifrado y la sincronización. El arquitecto eligió la B y registró la decisión y su justificación en el **ADR-01** (**e) 3)**; **TS SP 1.2 Seleccionar las soluciones de componentes de producto**). Dejó anotado que dos dispositivos sin conexión pueden aceptar el mismo pase en puertas distintas antes de sincronizar. Esa ventana se reduce sincronizando en cuanto haya señal, y quedó registrada como riesgo residual en el Paso 5 ([[05a-Intro-Gestion-Riesgos]], `RSG-02`: *Fallos de red y desincronización QR*). Solo para la candidata elegida compuso las vistas completas (**c) 5)**, parcial). Con el mismo método resolvió los banners en el **ADR-02**: se cargan de forma asíncrona y diferida, después del contenido principal, para que una demora de los recursos de terceros nunca bloquee el flujo de registro (RNF-13 y RNF-02).

### 4.5 Relacionar la arquitectura con el diseño

Con la arquitectura elegida, el arquitecto relacionó cada módulo con su entidad. Por ejemplo, MOD-03 (registro de asistentes) vive en el frontend web y en la API, y MOD-11 (acreditación) en la app móvil y el servicio de sincronización (**6.4.4.3 d) 1)**). Definió las interfaces entre elementos y con el exterior: el contrato de la API REST, el contrato de sincronización del padrón y las llamadas a los cuatro servicios externos (**d) 2)**; **TS SP 2.3 Diseñar las interfaces de componentes de producto usando criterios establecidos**). Los criterios de esas interfaces fueron explícitos: todo endpoint versionado, toda operación de sincronización idempotente y toda llamada externa con tiempo límite y reintentos. Asignó cada RF y RNF a un componente, completando la asignación que en el Paso 2 se había dejado solo como agrupación por módulo (**d) 3)**). Por último, fijó cuatro principios de diseño para todo el equipo (**d) 5)**): *validación sin conexión primero*, *ningún recurso de terceros bloquea el flujo principal*, *datos sensibles cifrados por defecto* y *toda sincronización es idempotente*.

### 4.6 Hacer, comprar o reutilizar

Antes de diseñar en detalle, el equipo decidió qué construir. Para cada elemento determinó la tecnología requerida (**6.4.5.3 c) 1)**) e identificó alternativas (**c) 2)**): construir, contratar un servicio o reutilizar una librería. Evaluó cada alternativa con criterios tomados de los RNF y del costo (**c) 3)**) y eligió (**c) 4)**; **TS SP 2.4 Evaluar si los componentes de producto deberían desarrollarse, comprarse o reutilizarse**). El MFA, los pagos, las notificaciones y los mapas se contratan como servicios, porque construirlos no cabía en seis meses ni mejoraba la seguridad. La lectura de QR reutiliza una librería probada que cumplía los 300 ms en las pruebas del desarrollador móvil. La validación sin conexión y la sincronización se desarrollan, porque son el diferencial del producto y ningún componente existente cumplía RNF-16. Cada elección quedó como ADR.

### 4.7 Diseño detallado por incremento

Con las soluciones elegidas empezó el desarrollo de los diseños (**TS SG 2 Desarrollar el diseño**). La estrategia de diseño acompañó al ciclo de vida: cada módulo se diseña en detalle al inicio del incremento que lo construye (**6.4.5.3 a) 1)**), aplicando los principios en el orden acordado, primero la operación sin conexión y la seguridad y luego el desempeño y la accesibilidad de las vistas (**a) 2)**). En el Incremento 3 (acreditación QR), el desarrollador móvil transformó la decisión del ADR-01 en un diseño concreto: estructura del padrón cifrado, algoritmo de validación y tabla local de pases usados con marca de tiempo (**b) 1)**; **TS SP 2.1 Desarrollar un diseño para el producto o componente de producto**). Junto con el desarrollador backend detalló el contrato de sincronización: endpoint, formato del lote, clave de idempotencia y códigos de respuesta ante duplicados (**b) 4)**). Los artefactos resultantes fueron el modelo entidad-relación, la especificación de endpoints, el esquema del padrón y los prototipos de interfaz accesibles bajo WCAG 2.1 AA (RNF-05) (**b) 5)**). Junto con los ADR forman el paquete de datos técnicos del proyecto, reducido a lo que un sistema web necesita (**TS SP 2.2**, parcial).

### 4.8 Revisión, línea base, aceptación y trazabilidad

Antes de cerrar el tramo T1 (hito H1, `ACT-04`), el responsable de calidad revisó la arquitectura contra los principios y los RNF (**GP 2.9**). Encontró una no conformidad: RNF-15 no tiene meta numérica, así que no había forma objetiva de saber si la candidata B lo cumplía. La no conformidad se escaló a Definición de Requisitos para acordar una meta con el cliente, y quedó registrada como comentario en el issue del RNF. Corregido esto, el arquitecto estableció la línea base de la arquitectura (**6.4.4.3 e) 4)**) y la presentó al representante del cliente y a los desarrolladores, que la aceptaron de forma explícita (**f) 2)**).

Desde ese momento, ADR, vistas y modelo de datos quedaron bajo control de versiones (**GP 2.6**). Cualquier cambio que afecte la línea base exige un Pull Request revisado por el arquitecto (**f) 4)**, parcial), y el diseño de cada incremento entra a línea base al aprobarse su Pull Request (**6.4.5.3 d) 4)**). El diseño y su justificación quedan siempre escritos (**d) 1)**), y se mantiene la trazabilidad en dos niveles: RNF → componente → ADR para la arquitectura (**6.4.4.3 f) 6)**) y RF/RNF → componente → elemento de diseño para el detalle (**6.4.5.3 d) 2)**).

### 4.9 Resultado

Al cerrar el tramo T1 (Fase 0, hito H1), la consultora tenía una arquitectura en línea base, aceptada por el cliente y revisada por alguien distinto de quien la hizo. Las decisiones de mayor riesgo del dominio quedaron tomadas con criterios medibles y registradas en ADR: validación local con sincronización idempotente, banners diferidos, escalabilidad en picos y servicios externos contratados. Cada RNF tiene un componente responsable. Con esto, el proceso de Implementación ([[07e-Proceso-Implementacion]]) sabe qué construir y dónde, y el de Integración ([[07d-Proceso-Integracion]]) recibe los contratos de interfaz contra los que va a ensamblar el sistema.