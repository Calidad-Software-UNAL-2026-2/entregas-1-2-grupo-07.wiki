# Paso 7e — Caracterización del proceso: Implementación

> Página creada a partir del molde [[07b-Molde-Caracterizacion-Proceso]]. Ejercicio de *tailoring* del Paso 7 · C (proceso 3).

---

## 1. Identificación del proceso

- **Nombre del proceso:** Implementación (ISO/IEC/IEEE 12207:2017, **6.4.7 Proceso de implementación**). Es el proceso clave del mapa ([[03a-Mapa-Procesos-Caracterizacion]]) en el que se programan los módulos del sistema.
- **Relacionado con (de la tabla de selección de 07a):** Calidad / Riesgos / Ruta crítica
- **Justificación de la selección:** Es causa raíz de 4 de los 30 fallos posibles (13.3 %) y completa el 73.3 % acumulado. Concentra el tramo más largo y variable de la ruta crítica (T2: 11 módulos, 52 RF), materializa la compatibilidad multinavegador y móvil desde 360 px (RNF-07), y en ella se origina el riesgo de seguridad más grave (`RSG-06`: *Vulnerabilidades que expongan datos sensibles o credenciales*): un error de cifrado expone datos sensibles (RNF-09) aunque el diseño sea correcto.

### 1.1 Documentos complementarios

| Página / artefacto | Qué contiene | Relación con este documento |
|---|---|---|
| [[07a-Aplicacion-Normativa]] | Identificación y selección de procesos | Origen de la selección de este proceso |
| [[03a-Mapa-Procesos-Caracterizacion]] | Entradas, actividades, salidas y recursos de Implementación | Caracterización base que aquí se adapta a la norma |
| [[05a-Intro-Gestion-Riesgos]] e Issues `[RSG-01]` a `[RSG-07]` | Registro de Riesgos del Paso 5 | Riesgos que condicionan la construcción y revisión (`RSG-02`, `RSG-03`, `RSG-05` y `RSG-06`) |
| [[06b-Presupuesto-Curva-S]] | Cronograma PERT-CPM por incrementos y compras planificadas | Define el tramo crítico T2 y la adquisición de dispositivos de prueba en la semana 14 |
| [[07c-Proceso-Arquitectura-Diseno]] | Arquitectura, ADR, contratos de interfaz y diseño detallado | Entrada: define qué se construye y cómo |
| [[07d-Proceso-Integracion]] | Caracterización del proceso de Integración | Recibe los elementos implementados |
| Issues `[MOD-01]` a `[MOD-11]` y sus `[RF-XX]` | Módulos y 52 requisitos funcionales activos | Lo que se construye en cada incremento |
| Issues `[RNF-07]`, `[RNF-09]`, `[RNF-13]`, `[RNF-14]`, `[RNF-15]`, `[RNF-17]` | Requisitos de calidad que dependen del código | Se comprueban con pruebas unitarias y de componentes antes de entregar a Integración |

---

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

> **Referencia normativa.** Las cláusulas seleccionadas corresponden a la traducción literal al español del texto oficial de la sección 6.4.7.3 de la ISO/IEC/IEEE 12207:2017; el número indica actividad y tarea.

**Contexto que justifica la adaptación.** El propósito del proceso de implementación es realizar cada elemento del sistema software (programarlo) según su diseño y sus requisitos. En EventMaster la implementación ocupa la mayor parte de los seis meses y es donde los riesgos técnicos se convierten en defectos concretos: un padrón mal cifrado, una validación que tarda más de 300 ms, un banner que bloquea la vista o un flujo crítico que se rompe en Safari móvil o en pantallas de 360 px (RNF-07). Por eso se aplican con profundidad la estrategia, la realización del software, la evaluación de unidades y la evidencia objetiva de cumplimiento. Se omiten la realización de elementos de hardware y de servicio (el alcance es exclusivamente un producto software que consume servicios externos por API), así como el empaquetado y las líneas base de unidad, que ya cubren Gestión de la Configuración e Integración.

| Actividad / tarea de la norma (6.4.7.3) | Decisión | Justificación |
|---|---|---|
| **a) Preparar la implementación** — 6.4.7.3 a) 1) "Definir una estrategia de implementación." | **Se aplica** | Con 11 módulos, 52 RF y cinco personas, el orden de construcción por incrementos y las reglas de trabajo (ramas, Pull Requests, estándares de seguridad, compatibilidad de navegadores y pruebas unitarias) deben fijarse antes de programar, o el tramo T2 se vuelve imposible de controlar. |
| a) 2) "Identificar las restricciones derivadas de la estrategia de implementación y de la tecnología de implementación sobre los requisitos del sistema/software, las características de arquitectura, las características de diseño o las técnicas de implementación." | **Se aplica** | Algunas limitaciones solo aparecen al programar (capacidad de almacenamiento local del dispositivo, rendimiento de la librería QR en teléfonos de gama baja o diferencias de soporte de APIs web entre Chrome, Firefox, Safari y Edge para RNF-07) y deben volver a Arquitectura y Diseño antes de convertirse en defectos. |
| a) 3) y 4) Entornos de software y sistemas habilitantes (identificarlos y planificarlos; obtener acceso) | **No se aplica** | El entorno de desarrollo (VS Code, Node.js, React, PostgreSQL, librerías de QR y cifrado) ya está declarado como recurso en [[03a-Mapa-Procesos-Caracterizacion]], y los dispositivos móviles de prueba se planifican en [[06b-Presupuesto-Curva-S]]. |
| **b) Realizar la implementación** — b) 1) "Realizar o adaptar los elementos de software de acuerdo con la estrategia, las restricciones y los procedimientos de implementación definidos." | **Se aplica** | Es el núcleo del proceso: programar los módulos siguiendo el diseño y los ADR de [[07c-Proceso-Arquitectura-Diseno]], asegurando compatibilidad adaptable desde 360 px (RNF-07), junto con los artefactos de usuario básicos asociados (Nota 2 de la norma, como la guía rápida operativa de `MOD-11`). |
| b) 2) y b) 3) Realizar o adaptar elementos de hardware y elementos de servicio del sistema software | **No se aplica** | EventMaster no fabrica ni adapta hardware (los teléfonos de prueba son equipos comerciales habilitantes) ni construye servicios de infraestructura; los servicios externos se integran vía API en [[07d-Proceso-Integracion]]. |
| b) 4) "Evaluar la unidad de software y los datos asociados u otra información de acuerdo con la estrategia y los criterios de implementación." | **Se aplica** | Cada unidad construida se evalúa con pruebas unitarias, trazabilidad al RF, chequeo de compatibilidad en los navegadores objetivo y revisión de código frente a los criterios de terminado antes de entregarla a Integración. |
| b) 5) Empaquetar y almacenar el elemento del sistema software | **No se aplica** | El código queda versionado en el repositorio y los artefactos compilados los genera el pipeline de CI; eso lo cubre Gestión de la Configuración. |
| b) 6) "Registrar evidencia objetiva de que el elemento del sistema software cumple los requisitos." | **Se aplica** | Cada Pull Request adjunta los resultados de sus pruebas unitarias y, en los módulos críticos, la medición del RNF correspondiente (tiempo de validación QR, verificación en navegadores y ancho móvil de 360 px). Sin evidencia, Integración no puede aplicar sus criterios de entrada. |
| **c) Gestionar los resultados de la implementación** — c) 1) "Registrar los resultados de la implementación y las anomalías encontradas." | **Se aplica** | Los defectos encontrados por las pruebas unitarias o por la revisión entre pares quedan como issues o comentarios en el Pull Request, para que el historial muestre qué falló y cómo se corrigió. |
| c) 2) "Mantener la trazabilidad de los elementos del sistema software implementados." | **Se aplica** | Cada Pull Request referencia el RF que implementa y su módulo, lo que cierra la cadena RF → diseño → código. |
| c) 3) Proporcionar los artefactos clave y los elementos de información seleccionados para las líneas base | **No se aplica** | La línea base se establece sobre la *build* integrada de cierre de cada incremento ([[07d-Proceso-Integracion]], 6.4.8.3 c) 3)), no sobre cada elemento por separado. |

---

## 3. Caracterización según CMMI

> **Referencia normativa.** Las citas corresponden a la traducción oficial al español de los enunciados del modelo CMMI para Desarrollo, versión 1.3.

### 3.1 Objetivo y prácticas genéricas

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **GG 2 Institucionalizar un proceso administrado** — "El proceso se institucionaliza como un proceso administrado." | **Se aplica** | Con cinco personas programando en paralelo, la calidad del código no puede depender del estilo de cada una: el proceso necesita reglas comunes, recursos y control. |
| GP 2.2 Planificar el proceso — "Establecer y mantener el plan para ejecutar el proceso." | **Se aplica** | Plan por incremento con los módulos a construir, su orden y el criterio de terminado (pruebas en verde, revisión aprobada, evidencia adjunta). |
| GP 2.3 Proveer recursos — "Proveer los recursos adecuados para ejecutar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso." | **Se aplica** | Entorno de desarrollo, pipeline de CI y los dispositivos de prueba presupuestados (2 teléfonos Android de gama baja y 1 iPhone) para medir el desempeño de la app de validación y comprobar RNF-07 en móviles reales. |
| GP 2.4 Asignar responsabilidad — "Asignar la responsabilidad y la autoridad para ejecutar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso." | **Se aplica** | Cada módulo tiene un desarrollador responsable y cada Pull Request un revisor distinto del autor. |
| GP 2.5 Capacitar a las personas — "Capacitar a las personas que ejecutan o apoyan el proceso, según sea necesario." | **Se aplica** | A diferencia de los otros dos procesos, aquí sí hace falta: el cifrado y el manejo de credenciales son la fuente del riesgo `RSG-06`, y un error de programación expone datos aunque el diseño sea correcto. |
| GP 2.6 Administrar la configuración — "Colocar los productos de trabajo seleccionados del proceso bajo los niveles apropiados de control." | **Se aplica** | Ramas por módulo, rama principal protegida y fusión solo mediante Pull Request aprobado. |
| GP 2.7 Identificar e involucrar a los interesados relevantes — "Identificar e involucrar a los interesados relevantes del proceso según lo planificado." | **Se aplica** | El arquitecto resuelve dudas de diseño, el líder de integración recibe los elementos y el responsable de calidad revisa los módulos críticos. |
| GP 2.8 Monitorear y controlar el proceso — "Monitorear y controlar el proceso frente al plan para ejecutar el proceso y tomar las acciones correctivas apropiadas." | **Se aplica** | T2 es el tramo más largo y variable de la ruta crítica (`RSG-05`); sin seguimiento del avance real contra lo estimado, el retraso se descubre cuando ya afectó a Integración. |

*Prácticas genéricas no seleccionadas:* GP 2.1 (no se detallan políticas organizacionales en esta entrega), GP 2.9 (la evaluación objetiva se aplicó en [[07c-Proceso-Arquitectura-Diseno]]; aquí la cubren las revisiones entre pares de VER SG 2) y GP 2.10 (el avance se reporta dentro del seguimiento general del proyecto).

### 3.2 Área de proceso Solución Técnica (TS), objetivo 3

Los objetivos SG 1 y SG 2 de esta área se aplicaron en [[07c-Proceso-Arquitectura-Diseno]]. Este proceso toma el tercero.

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 3 Implementar el diseño del producto** — "Los componentes de producto, y la documentación de soporte asociada, se implementan a partir de sus diseños." | **Se aplica** | Equivale a la actividad b) de 6.4.7. |
| SP 3.1 — "Implementar los diseños de los componentes de producto." | **Se aplica** | Programación de los módulos según el diseño detallado, con pruebas unitarias y evidencia de cumplimiento (6.4.7.3 b) 1), b) 4) y b) 6)). |
| SP 3.2 — "Desarrollar y mantener la documentación de uso final." | **Parcial** | Solo se elabora la guía rápida operativa del personal logístico de `MOD-11` (asociada a 6.4.7.3 b) 1), Nota 2); los manuales completos de usuario se entregan en Transición. |

### 3.3 Área de proceso Verificación (VER), objetivo 2

La revisión entre pares del código se ubica en este proceso porque ocurre mientras se programa, antes de que el elemento llegue a Integración.

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 2 Realizar revisiones entre pares** — "Se realizan revisiones entre pares de los productos de trabajo seleccionados." | **Se aplica** | Es el control más costo-efectivo contra `RSG-06`: un segundo par de ojos detecta errores de seguridad que las pruebas unitarias no ven. |
| SP 2.1 — "Prepararse para las revisiones entre pares de los productos de trabajo seleccionados." | **Se aplica** | Se define qué se revisa y con qué lista: todo Pull Request se revisa, y los que tocan cifrado, autenticación o sincronización usan una lista de chequeo de seguridad. |
| SP 2.2 — "Realizar revisiones entre pares de los productos de trabajo seleccionados e identificar los problemas que resulten de ellas." | **Se aplica** | Los hallazgos quedan como comentarios en el Pull Request y se corrigen antes de fusionar (6.4.7.3 c) 1)). |
| SP 2.3 Analizar los datos de las revisiones entre pares | **No se aplica** | El análisis estadístico de las revisiones (tiempos, defectos por revisión) excede el alcance de esta entrega. |

---

## 4. Narrativa de implementación consolidada

> **Caso de aplicación.** Continúa el caso de [[07c-Proceso-Arquitectura-Diseno]]: la arquitectura está en línea base y el diseño detallado de cada módulo se hace al inicio de su incremento. En este proceso trabajan el **desarrollador backend**, el **desarrollador frontend y móvil**, el **arquitecto de software**, el **responsable de calidad** y el **director del proyecto**. Lo que se construye aquí pasa luego a [[07d-Proceso-Integracion]]. Entre paréntesis se indica la cláusula que respalda cada decisión.

### 4.1 Institucionalización: reglas comunes para cinco personas

Con cinco personas programando a la vez, la consultora no podía dejar la calidad del código al estilo de cada una (**GG 2 Institucionalizar un proceso administrado**). Al inicio de cada incremento, el director del proyecto y los desarrolladores escribían un plan corto: qué módulos se construyen, en qué orden y cuándo un módulo se considera terminado (pruebas unitarias en verde, revisión aprobada y evidencia adjunta) (**GP 2.2**). Se aseguraron los recursos: el entorno de desarrollo, el pipeline de CI y los tres dispositivos de prueba presupuestados en la semana 14 (2 Android de gama baja y 1 iPhone), porque medir RNF-14 y RNF-07 únicamente en equipos de gama alta habría dado una falsa tranquilidad (**GP 2.3**). Cada módulo tuvo un responsable, y cada Pull Request un revisor distinto de su autor (**GP 2.4**). Se acordó también con quién trabajar: el arquitecto para las dudas de diseño, el líder de integración para coordinar las entregas y el responsable de calidad para los módulos críticos (**GP 2.7**).

### 4.2 Estrategia y capacitación

El equipo definió la estrategia de implementación (**6.4.7.3 a) 1)**) siguiendo el orden de los cuatro incrementos del cronograma (`06a`): primero el núcleo y registro (`MOD-01` a `MOD-03` y `MOD-07` en el Incremento 1), luego logística y planificación (`MOD-04` a `MOD-06` en el Incremento 2), después la acreditación QR y evaluación (`MOD-11` y `MOD-08` en el Incremento 3) y finalmente patrocinadores y consolidación (`MOD-10` y `MOD-09` en el Incremento 4). Cada módulo vive en su propia rama y solo llega a la rama principal mediante un Pull Request aprobado (**GP 2.6**). Como el riesgo de seguridad más grave del proceso es `RSG-06`, antes del Incremento 3 el arquitecto dio una sesión corta de programación segura: cómo usar la librería de cifrado, dónde no deben aparecer nunca las claves y cómo manejar los tokens de sesión (**GP 2.5**).

### 4.3 Una restricción que vuelve al diseño

Al empezar `MOD-11` en el Incremento 3, el desarrollador móvil descubrió que el almacenamiento local de algunos teléfonos de gama baja —y las cuotas estrictas de Safari en iOS— no alcanzaban para guardar el padrón completo y cifrado de un evento de 20 000 asistentes. Lo reportó al arquitecto como restricción de la tecnología sobre el diseño (**6.4.7.3 a) 2)**). La solución fue guardar en el padrón solo un resumen criptográfico de cada código y su estado, sin nombres ni documentos. Así el padrón cabía en el dispositivo en todos los navegadores objetivo (RNF-07) y, de paso, se reducía la cantidad de datos sensibles que había que proteger (RNF-17). El cambio pasó por un Pull Request revisado por el arquitecto, como exige el control de la línea base de la arquitectura.

### 4.4 Construir según el diseño

Con la estrategia clara, los desarrolladores programaron los módulos (**6.4.7.3 b) 1)**; **TS SG 3 Implementar el diseño del producto**; **TS SP 3.1 Implementar los diseños de los componentes de producto**). El desarrollador backend implementó el endpoint de sincronización con su clave de idempotencia y el cifrado de los datos sensibles en PostgreSQL (RNF-09). El desarrollador frontend y móvil implementó las vistas adaptables desde 360 px de ancho compatibles con Chrome, Firefox, Safari y Edge (RNF-07), la validación local contra el padrón en el Incremento 3 y la carga diferida de banners definida en el ADR-02 (RNF-13) en el Incremento 4. Cada unidad de software se evaluó mediante sus pruebas unitarias y criterios de implementación (**6.4.7.3 b) 4)**).

Para `MOD-11` escribió también una guía rápida de una página para el personal logístico: cómo validar sin conexión, qué significa un mensaje de "duplicado" y qué hacer si el teléfono se queda sin batería (**TS SP 3.2 Desarrollar y mantener la documentación de uso final**, parcial; documentación asociada en **6.4.7.3 b) 1)**, Nota 2). Los manuales completos quedaron para Transición.

### 4.5 Revisión entre pares y evidencia

Antes de cada fusión, el código pasó por revisión entre pares (**VER SG 2 Realizar revisiones entre pares**). El equipo había definido qué se revisa y cómo: todo Pull Request tiene revisor, y los que tocan cifrado, autenticación o sincronización se revisan con una lista de chequeo de seguridad (**VER SP 2.1 Prepararse para las revisiones entre pares**). En la revisión del módulo de acreditación, el responsable de calidad encontró que la clave para descifrar el padrón estaba escrita directamente en el código de la app; cualquiera que la inspeccionara podría leer el padrón (`RSG-06`) (**VER SP 2.2 Realizar revisiones entre pares e identificar los problemas**). Se corrigió para que la app reciba una clave distinta por evento al iniciar sesión con segundo factor, y el hallazgo quedó registrado en el Pull Request (**6.4.7.3 c) 1)**). Ese error lo habrían pasado por alto las pruebas unitarias; la revisión entre pares lo detectó antes de que llegara a Integración.

Ningún Pull Request se aprobaba sin evidencia objetiva de que el elemento cumplía sus requisitos (**6.4.7.3 b) 6)**): resultados de las pruebas unitarias (**b) 4)**) y, en los módulos críticos, la medición del RNF. Por ejemplo, la validación de un QR contra el padrón local tardó en promedio menos de 100 ms en el teléfono Android de gama baja, muy por debajo del umbral de 300 ms de RNF-14, y los flujos principales pasaron la comprobación visual y funcional en los cuatro navegadores y en ancho móvil de 360 px (RNF-07). Cada Pull Request referenciaba el RF y el módulo que implementaba, lo que mantiene la trazabilidad RF → diseño → código (**c) 2)**).

### 4.6 Seguimiento del tramo más largo

Como T2 es el tramo más largo y variable de la ruta crítica (`RSG-05`), el director del proyecto comparaba cada semana los puntos de historia y módulos terminados contra lo planificado para cada incremento (**GP 2.8**). Durante el Incremento 3 (`MOD-11` y `MOD-08`), la validación sin conexión consumió más horas de lo previsto por las pruebas en los dispositivos de gama baja. Como acción correctiva, con aprobación del cliente, se priorizó el cierre completo de `MOD-11` y del enlace básico con las encuestas de `MOD-08`, difiriendo los reportes agregados secundarios de evaluación al arranque del Incremento 4 (`MOD-09`). Gracias a eso, los elementos críticos del incremento llegaron a Integración en la fecha acordada ([[07d-Proceso-Integracion]], 6.4.8.3 b) 1)).

### 4.7 Resultado

Al terminar el tramo T2 de cada incremento, la consultora tenía los módulos programados según el diseño, cada uno con sus pruebas unitarias, su evidencia de cumplimiento y una revisión entre pares aprobada. Además, había corregido dos problemas antes de que llegaran a Integración: la capacidad de almacenamiento del dispositivo en móviles de gama baja y Safari, que se resolvió en el diseño, y la clave expuesta en el código, que encontró la revisión. Con esto se cierra la cadena del Paso 7: Arquitectura y Diseño decide ([[07c-Proceso-Arquitectura-Diseno]]), Implementación construye y revisa, e Integración ensambla y comprueba ([[07d-Proceso-Integracion]]). Entre los tres atacan el **73.3 %** de los 30 fallos posibles identificados en [[07a-Aplicacion-Normativa]].