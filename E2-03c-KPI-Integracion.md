# Paso 3c — KPI del proceso crítico: Integración
 
> Página creada a partir del molde [[E2-03a-Molde-KPI-Proceso]]. Proceso 2 de los tres procesos críticos de la Entrega 1.
 
---
 
## 1. Identificación del proceso
 
- **Proceso:** Integración (ISO/IEC/IEEE 12207:2017, 6.4.8 Proceso de integración).
- **Caracterización en la Entrega 1:** [[07d-Proceso-Integracion]]
- **Por qué fue crítico:** según [[07a-Aplicacion-Normativa]], es causa raíz de **6 de los 30 fallos posibles (20.0 %)**:
  - **Calidad:** RNF-08 (MFA externo), RNF-10 (éxito del registro con pagos y notificaciones) y RNF-16 (sincronización idempotente sin pases duplicados).
  - **Riesgos:** RSG-02 (fallos de red y desincronización QR) y RSG-04 (fallas o cambios en servicios externos).
  - **Ruta crítica:** está en el tramo T3, que integra cada incremento (ACT-08, ACT-12, ACT-16 y ACT-20), todo con holgura 0. Los problemas de interfaz aparecen tarde y retrasan la verificación.
 
## 2. Objetivo GQM
 
> **Objetivo:** Analizar el **proceso de Integración** con el propósito de **controlarlo** con respecto a **la preparación oportuna de los servicios externos, la detección de defectos de interfaz antes de la verificación y el cumplimiento de la duración planificada de cada integración**, desde el punto de vista del **líder de integración**, en el contexto del **proyecto EventMaster (plataforma web y móvil que depende de pasarela de pagos, MFA, notificaciones y mapas de terceros y de un modo de validación sin conexión, desarrollada en cuatro incrementos durante seis meses)**.
 
## 3. Preguntas
 
| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Están listos los servicios externos y los entornos que necesita cada integración antes de que empiece? | RSG-04 [#112](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/112), ACT-08 [#89](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/89) |
| P2 | ¿La integración detecta los defectos de interfaz o se escapan a la verificación y a las pruebas de campo? | RNF-08 [#69](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/69), RNF-10 [#71](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/71), RNF-16 [#76](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/76), RSG-02 [#110](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/110) |
| P3 | ¿Cada integración termina dentro de la duración planificada en el PERT? | ACT-08 [#89](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/89), ACT-12 [#93](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/93), ACT-16 [#97](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/97), ACT-20 [#101](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07/issues/101) (tramo T3 de la ruta crítica) |
 
## 4. KPI
 
| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| **KPI-IN1** Habilitadores de integración disponibles a tiempo | P1 | **KPI-IN1 = (habilitadores disponibles y probados ÷ habilitadores requeridos por el incremento) × 100.** Un habilitador es un sandbox con credenciales activas (pagos RI-06, notificaciones RI-07, mapas RI-08 o MFA RI-09), el entorno de staging, el simulador de cortes de red o los dispositivos móviles de prueba. Cuenta como "disponible y probado" si su prueba de humo pasó **5 días hábiles antes** de la *Start date* de la integración del incremento. **Dato:** lista de habilitadores del plan de integración (07d, 6.4.8.3 a) 3) y a) 4)), con fecha y resultado de cada prueba de humo, registrada en el issue de la actividad. **Recolección:** 5 días hábiles antes del inicio de ACT-08, ACT-12, ACT-16 y ACT-20. | Razón, de 0 % a 100 % | **100 %** | **< 80 %**: con los 5 a 7 habilitadores de un incremento, dos o más faltantes | **Meta:** RSG-04 tiene probabilidad alta y su plan de acción exige tener los sandboxes antes de la primera integración (los créditos están presupuestados para la semana 8). **Umbral:** se tolera un habilitador faltante porque 07d prevé integrar temporalmente contra un simulador sin mover la ruta crítica (como con el sandbox de mapas). Con dos o más faltantes hay que reordenar toda la estrategia de integración, y eso ya es una desviación. Los 5 días de anticipación cubren el tiempo de aprobación de credenciales de la pasarela de pagos, que 07d estima en hasta una semana. |
| **KPI-IN2** Contención de defectos de interfaz en integración | P2 | **KPI-IN2 = DI ÷ (DI + DP) × 100.** **DI** son los defectos de interfaz de un incremento detectados durante su integración. **DP** son los defectos de interfaz del mismo incremento detectados después: en verificación y validación, en la revisión del incremento o en producción. Un defecto es de interfaz si el fallo está en el contrato o en la comunicación entre componentes o con un servicio externo (API, sincronización del padrón, MFA, pagos, notificaciones o mapas). **Dato:** issues con labels `defecto`, `tipo:interfaz` y `fase:integracion` o `fase:vyv`, enlazados al incremento. **Recolección:** al cerrar la verificación de cada incremento (ACT-09, ACT-13, ACT-17 y ACT-21) y de nuevo en H6. | Razón, de 0 % a 100 % | **≥ 85 %** por incremento | **< 70 %** | **Meta:** 07d define que la integración comprueba precisamente las interfaces y las características críticas que dependen del ensamblaje (RNF-08, RNF-10 y RNF-16, 6.4.8.3 b) 3)), así que la mayoría de esos defectos debe salir aquí. Con unos 7 defectos de interfaz por incremento, 85 % equivale a que escape uno como máximo. **Umbral:** por debajo de 70 % escapan tres o más, señal de que los chequeos de integración no funcionan. El caso más costoso es un pase duplicado (RNF-16) descubierto en las pruebas de campo de ACT-17: RSG-02 estima su impacto en 5 días-equipo al final del incremento 3. |
| **KPI-IN3** Exceso de duración de la integración sobre el PERT | P3 | **KPI-IN3 = duración real − TE**, en días hábiles. La duración real va desde la *Start date* real hasta el cierre del issue de la actividad con su criterio de salida cumplido. El TE sale del PERT del Paso 6: ACT-08 = 4.33, ACT-12 = 2.33, ACT-16 = 4.50 y ACT-20 = 3.17 días. **Dato:** Project (vista Roadmap) e historial de los issues `#89`, `#93`, `#97` y `#101`. **Recolección:** cada semana durante la integración, como proyección, y al cierre de cada actividad, como valor final. | Intervalo (días hábiles con signo) | **≤ 0** días | **> σ de la actividad**: ACT-08 > 0.67, ACT-12 > 0.33, ACT-16 > 0.83 y ACT-20 > 0.50 días | **Meta:** las cuatro integraciones están en la ruta crítica con holgura 0; cada día de más desplaza el hito del incremento (H2 a H5) y consume la holgura del proyecto (6.32 días). **Umbral:** con la distribución PERT, una duración por encima de TE + 1 σ tiene cerca de 16 % de probabilidad. Superarla es poco probable por azar, sobre todo si se repite en dos incrementos seguidos. Así se separa la variación normal de una desviación que hay que analizar (Paso 4). |
 
> Los tres KPI miden **cómo trabaja el proceso de integración** (preparación, eficacia de sus chequeos y cumplimiento de plazos), no si el sistema integrado es rápido o seguro. Eso lo miden las `[MED-XX]` del Paso 1.
 
## 5. Recolección e interpretación
 
| KPI | Responsable de recolectar | Antes de declarar una desviación, revisar |
|---|---|---|
| KPI-IN1 | Líder de integración | Si el faltante depende del proveedor o del cliente (credenciales productivas, transferidas al cliente en el contrato) o de una solicitud que el equipo no hizo a tiempo |
| KPI-IN2 | Responsable de calidad | Que cada defecto esté bien clasificado como de interfaz y no de lógica interna, y que el incremento no haya integrado un servicio externo nuevo con documentación incompleta |
| KPI-IN3 | Director del proyecto | Si el exceso viene de un elemento entregado tarde por Implementación (entonces el problema está aguas arriba) o del propio ensamblaje |
 
Cuando un KPI cruza su umbral de alerta, el valor observado se convierte en la línea base de un ciclo de mejora ([[E2-04a-Ciclo-PDCA]]).