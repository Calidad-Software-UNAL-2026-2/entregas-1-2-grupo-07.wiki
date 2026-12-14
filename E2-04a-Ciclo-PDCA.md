# Entrega 2 · Paso 4a — Ciclo PDCA

---

## 0. Disparo

> **Nota de simulación.** El proyecto aún no está en ejecución, así que las situaciones, las fechas de medición y los valores de esta página son **simulados**. Parten de los datos reales del plan: el cronograma PERT del Paso 6, el Registro de Riesgos del Paso 5 y los KPI del Paso 3. Los defectos se nombran D1, D2... porque todavía no existen como issues.

- **Proceso crítico elegido y por qué:** **Integración** (ISO/IEC/IEEE 12207:2017, 6.4.8). KPI en [[E2-03c-KPI-Integracion]]; caracterización en [[07d-Proceso-Integracion]]. Se eligió por tres razones:
  1. Es el segundo proceso del Pareto de [[07a-Aplicacion-Normativa]] (6 de 30 fallos, 20.0 %) y es causa raíz de RSG-02 ([#110](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/110)), el riesgo de mayor valor monetario esperado del proyecto (4 672 725 COP, [[05a-Intro-Gestion-Riesgos]]).
  2. Sus actividades (ACT-08 [#89](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/89), ACT-12 [#93](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/93), ACT-16 [#97](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/97) y ACT-20 [#101](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/101), tramo T3) están en la ruta crítica con holgura 0, así que un defecto que se le escapa a la integración no tiene margen de tiempo para corregirse.
  3. Su KPI de contención de defectos mide algo que se puede mejorar con acciones del propio equipo: qué casos se prueban y con qué herramientas.
- **Momento del cronograma en que ocurre:** cierre de **ACT-17** ([#98](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/98), verificación y validación del incremento 3, con las pruebas de campo del QR sin conexión), a pocos días del hito H4 (26 de mayo de 2027). Viene después de **ACT-16** ([#97](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/97), integración del incremento 3). Ese es el momento de recolección que fija [[E2-03c-KPI-Integracion]] para KPI-IN2.
- **KPI que cruzó su umbral de alerta:** **KPI-IN2 — Contención de defectos de interfaz en integración**, definido como DI ÷ (DI + DP) × 100.
- **Qué pasó:** en ACT-16 ([#97](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/97)) el equipo integró en *staging* la app de validación QR con el servicio de sincronización del padrón (MOD-11) y registró **4 defectos de interfaz** (DI = 4). Los chequeos de integración pasaron: dos teléfonos sin conexión validaron el mismo pase y, al reconectar, el servidor respondió "duplicado" a la segunda validación. Pero en las pruebas de campo de ACT-17 ([#98](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/98)), con tres dispositivos reales (dos Android de gama baja y un iPhone) y cortes de red reales en una sala, aparecieron **3 defectos de interfaz más** (DP = 3), todos de la sincronización del padrón:
  - **D1:** un teléfono con el reloj atrasado unos minutos validó un pase que otro ya había usado. Al sincronizar, el servidor ordenó las validaciones por la hora de cada dispositivo y aceptó la equivocada. Se rompe RNF-16 ([#76](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/76)).
  - **D2:** la red se cortó a mitad de un lote de sincronización. El reintento reenvió el lote completo y el servidor marcó como "duplicados" pases del propio dispositivo que ya se habían aceptado en la primera mitad.
  - **D3:** en el iPhone, al volver de segundo plano con la red recuperada, la cola de sincronización quedó detenida y los pases validados no se enviaron hasta reabrir la app.
- **Valor observado del KPI (línea base del ciclo):** **KPI-IN2 = 4 ÷ (4 + 3) × 100 = 57.1 %** en el incremento 3.
- **Umbral de alerta del KPI:** **< 70 %** (la meta es ≥ 85 %). Con unos 7 defectos de interfaz por incremento, 85 % admite como máximo un escape y por debajo de 70 % hay tres o más.
- **Por qué es una señal real de desviación y no una variación normal:**
  - **Magnitud.** El valor está 12.9 puntos por debajo del umbral y 27.9 por debajo de la meta. No es un caso límite que un solo defecto explique.
  - **Tendencia.** Los incrementos anteriores estuvieron dentro de la meta: 87.5 % en el incremento 1 (7 de 8) y 85.7 % en el 2 (6 de 7). Una caída de casi 30 puntos de un incremento al siguiente no se parece al ruido de un conteo que ya oscila entre 85 y 88 %.
  - **Patrón.** Los tres escapes no son independientes: son de la misma familia (sincronización del padrón con varios dispositivos y fallos combinados, el escenario de RSG-02 [#110](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/110)). Un patrón apunta a un fallo del método de prueba, no a mala suerte.
  - **Verificación previa de la clasificación**, como pide la sección 5 de [[E2-03c-KPI-Integracion]]: los tres defectos son de interfaz (fallan el contrato y la comunicación entre la app y el servicio de sincronización, no la lógica interna), y el incremento 3 no integró ningún servicio externo nuevo con documentación incompleta.
  - **Costo.** RSG-02 ([#110](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/110)) estima su impacto en 5 días-equipo (11 681 812 COP) y ACT-17 ([#98](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/98)) y ACT-18 ([#99](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/99)) están en la ruta crítica con holgura 0, así que cada día de corrección desplaza H4 y consume la holgura total del proyecto (6.32 días hábiles, [[06b-Presupuesto-Curva-S]]).

## 1. Planificar

### 1.1 Diagrama de Ishikawa

El efecto analizado es el escape de 3 de 7 defectos de interfaz de la sincronización del padrón a la verificación (KPI-IN2 = 57.1 %). El diagrama se elaboró en **draw.io (diagrams.net)**, una herramienta libre, y se guarda en esta wiki como imagen `.drawio.png`, que lleva dentro una copia editable del diagrama.

**Archivo editable:** [E2-04a-Ishikawa-Integracion.drawio en Google Drive](https://drive.google.com/file/d/1yfNWTs8zkv2aHeifGkEBtYUArFwaj0DQ/view?usp=sharing). También se puede abrir la imagen de abajo directamente en draw.io para modificarla.

![Diagrama de Ishikawa del escape de defectos de interfaz en el incremento 3](E2-04a-Ishikawa-Integracion.drawio.png)

| Categoría | Causa | Explicación |
|---|---|---|
| Personas | Casos de sincronización escritos solo por el líder de integración | Una sola persona diseñó los casos con su propio modelo mental del contrato. Nadie con otra mirada (calidad, arquitectura o móvil) los revisó antes de ejecutarlos, y por eso faltaron los fallos que él no imaginó. |
| Personas | El equipo móvil no tenía experiencia probando iOS sin conexión | El comportamiento de Safari y del iPhone al pasar a segundo plano y recuperar la red es poco conocido para el equipo. Nadie pensó en ese caso (D3) al definir qué probar. |
| Proceso | Criterio de salida genérico: sin matriz de casos por riesgo | El plan de integración ([[07d-Proceso-Integracion]], 6.4.8.3 a) 2)) dice que la integración sale cuando "pasan los chequeos de interfaz", pero no dice cuáles. Sin una lista de casos obligatorios, el criterio se cumple con el camino feliz. |
| Proceso | Casos derivados del contrato, no del escenario de RSG-02 | Los casos salieron de lo que el contrato describe (clave de idempotencia y respuesta "duplicado"). El Registro de Riesgos, que dice cómo es el recinto real (red inestable, varios dispositivos), no se usó para decidir qué probar. |
| Herramientas | El simulador corta la red pero no desfasa los relojes | Reproduce el corte de red, pero todos los teléfonos de prueba compartían hora sincronizada. Eso hizo imposible provocar D1. |
| Herramientas | No interrumpe la red a mitad de un lote; las pruebas de contrato son básicas | El simulador corta entre lotes y no durante uno, y las pruebas de contrato del pipeline cubren la clave de idempotencia y el "duplicado" simple. Ninguna ejerce el reintento de un lote enviado solo en parte (D2). |
| Contrato de interfaz | No define el orden de validaciones con relojes distintos | El contrato de sincronización no dice si el servidor ordena por la hora del dispositivo o por su propia hora de recepción. Cada componente supuso una cosa distinta. |
| Contrato de interfaz | No define el reintento de un lote enviado solo en parte | El contrato prevé "pase duplicado", pero no distingue un duplicado real (otro dispositivo) de un reenvío del mismo dispositivo. |
| Dispositivos y entorno | Teléfonos reales llegan en la semana 14 y se usan al final del incremento | Los dispositivos de prueba se compraron en la semana 14, pero solo entraron en las pruebas de campo de ACT-17. Durante la integración (ACT-16) la validación se hizo casi siempre en emulador. |
| Dispositivos y entorno | Chequeos de integración en emulador y navegador de escritorio | Un emulador no reproduce la suspensión de una app en un iPhone ni el comportamiento real de la cámara y del almacenamiento (el mismo límite que ya identificó RSG-02). |

### 1.2 Cinco porqués

Causas seleccionadas del Ishikawa: las de **Proceso** (criterio de salida genérico y casos derivados del contrato), porque son las que explican por qué las de Herramientas y de Dispositivos no se notaron a tiempo. Las demás causas (simulador, contrato, teléfonos) son consecuencias de no haber decidido qué probar.

| # | ¿Por qué? | Respuesta |
|---|---|---|
| 1 | ¿Por qué 3 de los 7 defectos de interfaz se detectaron en verificación y no en integración? | Porque los chequeos de ACT-16 no incluyeron los casos que los provocan: relojes desfasados (D1), corte de red a mitad de un lote (D2) y reanudación en un iPhone real (D3). |
| 2 | ¿Por qué no los incluyeron? | Porque los casos de sincronización se escribieron a partir de lo que el contrato describe (clave de idempotencia y "duplicado" simple), y no a partir del escenario que RSG-02 describe: varios dispositivos reales, red inestable y fallos combinados. |
| 3 | ¿Por qué se escribieron desde el contrato y no desde el riesgo? | Porque el criterio de salida del plan de integración (6.4.8.3 a) 2) en [[07d-Proceso-Integracion]]) es genérico: dice que los chequeos de interfaz deben pasar, pero no exige una lista de casos ni de dónde salen. El líder cumplió el criterio tal como estaba escrito. |
| 4 | ¿Por qué el criterio no exige esa lista? | Porque el plan de integración se escribió una sola vez en la Fase 0. Al iniciar cada incremento se revisa el orden de ensamblaje (PI SP 1.1), pero no se actualizan los casos con los riesgos del Registro. |
| 5 | ¿Por qué no se actualizan los casos con los riesgos? | Porque el procedimiento de integración no tiene un paso, ni un responsable, que derive los casos de interfaz del Registro de Riesgos y de los RNF del incremento, y que otra persona los revise antes de integrar. |

La respuesta 5 es una causa que el equipo controla: es un paso de su propio procedimiento, que puede escribir, asignar y verificar. No termina en factores externos como el cliente o los proveedores.

### 1.3 Hipótesis de causa raíz

> **Hipótesis.** La contención de defectos de interfaz fue baja porque el procedimiento de integración no obliga a derivar, al inicio de cada incremento, una matriz de casos de interfaz a partir de los riesgos y los RNF del incremento, ni a que otra persona la revise. Sin esa matriz, el criterio de salida se cumple con el camino feliz, y las herramientas y los dispositivos de prueba se usan solo para lo que alguien pensó probar.

**Por qué esta causa y no las otras.** Se agrupan tres causas del Ishikawa bajo una sola raíz de proceso: el criterio de salida genérico, los casos derivados solo del contrato y la ausencia de revisión por otra persona.
- *Simulador sin relojes ni cortes a mitad de lote:* es un síntoma. Una matriz de casos habría pedido provocar D1 y D2 y habría hecho visible la brecha de la herramienta.
- *Contrato que no define el orden con relojes distintos:* también es un síntoma. Esos huecos se habrían descubierto al escribir los casos "reloj atrasado" y "lote parcial". La corrección del contrato es una acción, pero no la causa.
- *Falta de experiencia en iOS:* se mitiga cuando alguien revisa los casos junto con el equipo móvil. Contratar o capacitar no está al alcance del equipo en el plazo del proyecto.

**Cómo se puede comprobar.** Si la hipótesis es cierta, al aplicar la matriz en el siguiente ensamblaje la mayoría de los defectos de interfaz aparecerá dentro de la integración y KPI-IN2 subirá hacia la meta de 85 %. Si no se cumple, la causa no era el método de selección de casos.

### 1.4 Plan de acción

Todas las acciones atacan la hipótesis de 1.3: que los casos de interfaz se deriven de los riesgos, los revise otra persona y el criterio de salida los exija. Los roles son los del equipo (ver [[07d-Proceso-Integracion]] y [[08a-PMP]], sección 4.6.3).

| # | Acción | Responsable | Plazo y esfuerzo estimado |
|---|---|---|---|
| A1 | Escribir la **matriz de casos de interfaz** del incremento 4: una fila por riesgo o RNF que dependa del ensamblaje (RSG-01 [#109](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/109), RSG-03 [#111](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/111), RSG-04 [#112](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/112), RNF-02 [#66](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/66), RNF-06 [#79](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/79) en comportamiento base, RNF-10 [#71](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/71) y RNF-13 [#73](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/73)), con el escenario real, el caso, el resultado esperado y el dispositivo o herramienta. Incluir D1, D2 y D3 como casos de regresión de MOD-11. | Líder de integración (desarrollador backend) | 5 días hábiles antes de ACT-20 ([#101](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/101)), igual que KPI-IN1 *(esfuerzo: 0.7 días-persona)* |
| A2 | **Revisión de la matriz por otra persona**: sesión de 45 minutos con el responsable de calidad, el arquitecto y el desarrollador móvil. Cada caso se marca como crítico o no crítico. | Responsable de calidad | 3 días hábiles antes de iniciar ACT-20 *(esfuerzo: 0.4 días-persona)* |
| A3 | **Ampliar el simulador de red** para que provoque lo que faltó: desfase de reloj configurable por dispositivo y corte de la red a mitad de un lote de sincronización. | Líder de integración, con el desarrollador frontend y móvil | Ventana de 5 días hábiles durante ACT-18 ([#99](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/99)) y ACT-19 ([#100](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/100)), antes de ACT-20 *(esfuerzo: 2.0 días-persona)* |
| A4 | **Cerrar los huecos del contrato de sincronización** (ADR-01): cada dispositivo envía con cada validación su hora local y el desfase medido contra el servidor en su última conexión, y el servidor ordena con la hora corregida (si el desfase supera un umbral, registra una anomalía); además, cada lote lleva un identificador de dispositivo y de lote para distinguir un reenvío del mismo dispositivo de un duplicado real. Publicar la nueva versión del contrato. | Arquitecto de software | Durante ACT-18 ([#99](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/99), revisión del incremento 3) *(esfuerzo: 1.0 día-persona)* |
| A5 | **Modificar el criterio de salida** del plan de integración: la integración de un incremento solo termina cuando se ejecutó el 100 % de los casos críticos de la matriz, con al menos una corrida en un iPhone y en un Android reales, y sin anomalías críticas abiertas. | Líder de integración; aprueba el director del proyecto | Antes de iniciar ACT-20 *(esfuerzo: 0.4 días-persona)* |

- **Alcance del piloto:** se aplica primero a la regresión de MOD-11 (corrección de D1 a D3 sobre el contrato nuevo) y a la integración del incremento 4 (ACT-20, [#101](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/101)), sin cambiar nada más del proceso.
- **Esfuerzo estimado:** **4.5 días-persona** entre las cinco acciones (≈ 0.9 días-equipo a 2 336 362 COP por día-equipo), cubiertos con la contingencia de RSG-02 ([#110](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/110)), cuyo impacto estimado es de 5 días-equipo.
- **Valor del KPI que se espera alcanzar:** **KPI-IN2 ≥ 85 %** en el incremento 4, medido al cerrar ACT-21 ([#102](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/102)). Es la meta del Paso 3 y supone que, de unos 7 defectos de interfaz, escape como máximo uno.

## 2. Hacer

El plan se ejecutó como **piloto acotado**: no se tocó el proceso de los incrementos 1 y 2 ya cerrados, y solo se aplicó a la corrección de MOD-11 y a la integración del incremento 4.

1. **Contrato de sincronización (A4).** Durante ACT-18 ([#99](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/99)), el arquitecto publicó la versión 1.1 del contrato: cada validación viaja con la hora local y el desfase medido contra el servidor, y cada lote lleva identificador de dispositivo y de lote. Con eso el servidor distingue un reenvío del mismo teléfono de un duplicado real.
2. **Simulador de red (A3).** Se estimaron 2.0 días-persona y tomó **3.5**. El desfase de reloj por dispositivo fue sencillo. Cortar la red a mitad de un lote exigió poner un *proxy* entre la app y el servicio de sincronización. *Desviación:* se recortó el alcance y no se simuló la suspensión de una app en iOS. Ese caso quedó en la matriz como prueba obligatoria en el iPhone real.
3. **Matriz de casos (A1) y su revisión (A2).** La primera versión tenía 26 casos. En la sesión de 45 minutos con calidad, arquitectura y el desarrollador móvil se descartaron los repetidos y se agregaron dos: pérdida del almacenamiento local del navegador y cámara sin permiso al reabrir la app. La matriz final tuvo **18 casos, 12 de ellos críticos**, cada uno con su riesgo o RNF de origen.
4. **Criterio de salida (A5).** El director del proyecto aprobó el criterio nuevo: 100 % de los casos críticos ejecutados, al menos una corrida en un iPhone y en un Android reales y ninguna anomalía crítica abierta.
5. **Ejecución.** Primero se repitieron D1, D2 y D3 contra el contrato 1.1 y los tres pasaron. Luego se integró el incremento 4 (ACT-20, [#101](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/101)) ejecutando los 18 casos.

**Desviaciones respecto del plan:**
- El simulador costó 1.5 días-persona más de lo previsto (llevando el esfuerzo ejecutado del piloto de 4.5 a **6.0 días-persona**, ≈ 1.2 días-equipo). Se absorbió con la contingencia de RSG-02 ([#110](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/110)) y sin tocar la ruta crítica, porque ocurrió dentro de la ventana paralela de ACT-19 ([#100](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/100)).
- El iPhone de prueba lo compartían el desarrollador móvil y el líder de integración, y hubo que esperar un día para los casos críticos de iOS. Se resolvió con un turno de uso, pero muestra que un solo iPhone es un cuello de botella.
- La integración con la matriz duró **3.5 días hábiles frente a un TE de 3.17**, es decir, +0.33 días. Eso es menos que σ = 0.50 de ACT-20 ([#101](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/101)), así que no cruza el umbral de KPI-IN3, pero es el costo en tiempo de probar más.

## 3. Verificar

Nueva medición (simulada) de KPI-IN2 al cerrar ACT-21 ([#102](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/102), verificación y validación del incremento 4), con la misma fórmula y la misma clasificación de defectos que en el disparo. En el incremento 4 se registraron **6 defectos de interfaz durante la integración (DI = 6)** y **1 después, en ACT-21 (DP = 1)**: KPI-IN2 = 6 ÷ (6 + 1) × 100 = **85.7 %**.

| Línea base (incremento 3) | Meta | Valor nuevo (simulado, incremento 4) |
|---|---|---|
| 57.1 % (4 de 7) | ≥ 85 % | **85.7 %** (6 de 7) |

- **Comparación con la línea base y con la meta:** el KPI subió 28.6 puntos frente a la línea base y quedó 15.7 puntos por encima del umbral de alerta (70 %). Supera la meta por apenas 0.7 puntos.
- **¿Se confirma la hipótesis?** **Sí, con reservas.**
  - *A favor.* Cuatro de los seis defectos hallados en integración salieron de casos que antes no existían (relojes desfasados, lote parcial, reanudación en iPhone real y pérdida del almacenamiento local). Con el procedimiento anterior probablemente se habrían detectado en verificación. Además, D1, D2 y D3 no reaparecieron.
  - *Reservas.* (1) Con unos 7 defectos por incremento, un defecto más o menos mueve el KPI unos 14 puntos (5 de 7 daría 71.4 %), así que una sola medición no prueba una tendencia. (2) El único escape fue un defecto del flujo de banners (MOD-10): un recurso publicitario con un formato que el contrato de interfaz no preveía. Ningún caso de la matriz lo cubría, porque ese tipo de interfaz no figuraba en los riesgos que la alimentaron. Eso muestra el límite del método: la matriz solo es tan completa como los riesgos y los RNF de los que sale. (3) El costo fue +0.33 días en ACT-20 y **6.0 días-persona** ejecutados de preparación (4.5 estimados + 1.5 de desviación en el simulador).

## 4. Actuar

**La mejora es suficiente** (85.7 % frente a una meta de 85 %), aunque con poco margen. Por eso se estandariza el método y además se mantiene vigilancia sobre el KPI. Los cambios se incorporan a los artefactos al consolidar el PMP v2.0 (Paso 6, con su historial de revisiones).

| Artefacto (definición del proceso de la Entrega 1, sección del PMP, plantilla o práctica del equipo) | Cambio que se estandariza |
|---|---|
| [[07d-Proceso-Integracion]], actividad 6.4.8.3 a) 2) y criterio de salida de b) 3) (CMMI PI SP 1.3) | La preparación de cada incremento produce una **matriz de casos de interfaz** derivada del Registro de Riesgos y de los RNF del incremento, revisada por otra persona. El criterio de salida pasa de "los chequeos de interfaz pasan" a "el 100 % de los casos críticos de la matriz se ejecutó, con al menos un iPhone y un Android reales, y no hay anomalías críticas abiertas". |
| [[03a-Mapa-Procesos-Caracterizacion]], proceso de Integración | Entre las **entradas** se agrega el Registro de Riesgos; entre las **salidas**, la matriz de casos de interfaz aprobada. |
| [[08a-PMP]], secciones **4.1** (modelo de procesos), **4.2** (plan de mejora de procesos) y **8.3** (gestión de riesgos) | Se declara que cada riesgo cuyo tratamiento depende de la integración se convierte en casos de interfaz de la matriz y se formaliza el disparo del ciclo PDCA en la Cláusula 4.2. Se agrega la fila correspondiente al historial de revisiones en v2.0. |
| Plantilla de los issues de integración (ACT-08 [#89](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/89), ACT-12 [#93](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/93), ACT-16 [#97](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/97) y ACT-20 [#101](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/101)) | Dos casillas obligatorias: "matriz aprobada por otra persona" (antes de empezar) y "casos críticos ejecutados" (para cerrar). |
| Práctica **PR-2** de [[E2-05a-Practicas-Mejora-Continua]] | Las pruebas de contrato del pipeline incorporan los casos automatizables de la matriz: reloj desfasado y reenvío de lote parcial. Así se detectan en el Pull Request y no al ensamblar. |
| Práctica **PR-4** de [[E2-05a-Practicas-Mejora-Continua]] | La retrospectiva revisa la matriz al iniciar cada incremento y agrega los casos que corresponden a los defectos que escaparon. Con esto, la matriz aprende como lo hace la lista de chequeo de PR-3. |
| Contrato de interfaz de sincronización (ADR-01, [[07c-Proceso-Arquitectura-Diseno]]) | Versión 1.1: hora local con desfase medido, e identificadores de dispositivo y de lote. No modifica el contrato comercial [[08b-Contrato]]: es un detalle técnico dentro de lo que RNF-16 ([#76](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/76)) ya exige. |
| Recursos de integración (GP 2.3, [[07d-Proceso-Integracion]]) | Se registra la provisión de un **segundo iPhone de prueba** en el tablero de dependencias de PR-5 para evitar cuellos de botella por turnos en iOS. Por tratarse de un ciclo simulado, esta acción aplicaría en ejecución real financiada con la reserva de contingencia de RSG-02 ([#110](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/110)) y **no altera la línea base presupuestal de [[06b-Presupuesto-Curva-S]] ni [[08b-Contrato]]**. |

**Qué se sigue vigilando.** Tres puntos, para confirmar que la mejora es real y no una medición afortunada:
- KPI-IN2 se vuelve a medir en H6, con todos los defectos de interfaz del proyecto, y en cada retrospectiva se compara su tendencia.
- Si cae por debajo de 85 % otra vez, se revisa si la causa es una interfaz que la matriz no cubre, como el escape de banners (MOD-10), y se abre un nuevo ciclo.
- Para el escape de MOD-10, se agrega a la matriz un caso de validación de formato y peso de los recursos publicitarios, alineado con lo que el contrato ya exige a los banners (cláusula 9).

**Lección aprendida.** Probar más no es lo mismo que probar lo correcto: el equipo ya ejecutaba chequeos de interfaz, pero sobre lo que el contrato describía y no sobre lo que el riesgo anticipaba. El criterio de salida debe obligar a que cada riesgo del Registro llegue a un caso concreto.