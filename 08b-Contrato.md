# Paso 8.3 — Contrato de Desarrollo de Software (EventMaster)

> **Naturaleza del documento.** Propuesta de contrato formal vinculada a la oferta de licitación de **EventMaster** y al Plan de Gestión del Proyecto ([[08a-PMP]], v1.0). Sigue la estructura de seis bloques temáticos y los criterios de verificación contractual de la ISO/IEC/IEEE 12207:2017 (procesos de Adquisición `6.1.1` y Suministro `6.1.2`). *Nota didáctica: por tratarse de un modelo académico de licitación, antes de su suscripción comercial definitiva debe someterse a revisión jurídica.*

---

## I. IDENTIFICACIÓN DE LAS PARTES Y PREÁMBULO

**Lugar y fecha de suscripción:** Medellín, Antioquia, República de Colombia, a los dieciocho (18) días del mes de enero de 2027 *(fecha de inicio pactada en la línea base del proyecto)*.

Entre los suscritos, a saber:

1. **EL CLIENTE (Adquirente):** **[Razón Social de la Entidad Contratante de EventMaster S.A.S.]**, sociedad comercial legalmente constituida en la República de Colombia, identificada con NIT **[Por diligenciar en adjudicación]**, con domicilio principal en **[Dirección en Medellín, Colombia]**, representada legalmente para este acto por **[Nombre del Representante Legal del Cliente]**, identificado(a) con cédula de ciudadanía n.º **[Por diligenciar]**, en adelante denominado **EL CLIENTE**.
2. **EL PROVEEDOR (Suministrador):** **Consultora Grupo 07 S.A.S.** *(equipo proponente de Calidad de Software — Universidad Nacional de Colombia, Sede Medellín)*, con domicilio principal en la ciudad de Medellín, Antioquia (Av. 80 n.º 65-223, Facultad de Minas), representada para efectos del presente acuerdo por **Director del Proyecto (`JU4NESZz`)**, junto con su equipo técnico conformado por `jjuanr` (Arquitecto de software), `juasanchezme` (Desarrollador backend / Líder de integración), `Manuelmera` (Desarrollador frontend y móvil) y `Jchamorrob` (Responsable de calidad y riesgos), en adelante denominado **EL PROVEEDOR**.

### Preámbulo (Consideraciones)

1. Que **EL CLIENTE** requiere una plataforma web integral denominada **EventMaster** que centralice la planificación, el registro de asistentes, la coordinación de proveedores, la agenda, el presupuesto y la evaluación post-evento, y abrió una solicitud de propuesta (RFP) para construir un prototipo funcional probado y listo para lanzamiento en un plazo estimado de seis (6) meses.
2. Que **EL PROVEEDOR** presentó una propuesta técnica y económica formalizada en el Plan de Gestión del Proyecto ([[08a-PMP]], v1.0), incorporando dos módulos de valor agregado aceptados en la negociación: **Patrocinadores y visibilidad de marca (`MOD-10`)** y **Acreditación digital y control de acceso en sitio por código QR con operación sin conexión (`MOD-11`)**.
3. Que ambas partes desean regular sus obligaciones, entregables, criterios medibles de aceptación, pagos, derechos de propiedad intelectual, manejo de riesgos y mecanismos de resolución de controversias, por lo cual acuerdan celebrar el presente **Contrato de Desarrollo de Software**, regido por las siguientes cláusulas:

---

## II. QUÉ SE ENTREGA (OBJETO, ALCANCE Y EXCLUSIONES)

### Cláusula 1. Objeto del contrato
**EL PROVEEDOR** se obliga a diseñar, desarrollar, integrar, verificar, validar y desplegar para **EL CLIENTE** un **prototipo funcional** de la plataforma web adaptable **EventMaster**, desarrollado en **React** (frontend), API REST en JSON sobre HTTPS (backend) y **PostgreSQL** (base de datos), de plena conformidad con la línea base de requisitos técnicos definida en el **Anexo 1** (52 requisitos funcionales, 17 requisitos no funcionales y 15 requisitos de interfaz) y con el Plan de Gestión del Proyecto ([[08a-PMP]]), documentos que forman parte integral de este contrato.

### Cláusula 2. Alcance del desarrollo y entregables
El contrato cubre exclusivamente las fases y entregables de la Estructura de Desglose del Trabajo (EDT `1.1.1` a `1.7.4`) ejecutadas bajo un **modelo de ciclo de vida iterativo e incremental** compuesto por una Fase 0, cuatro (4) incrementos acumulativos y una fase final de Transición:

1. **Fase 0 — Investigación y diseño inicial (`H1`):** línea base consolidada de requisitos (`[MOD-00]` a `[MOD-11]`, 52 RF, 17 RNF, 15 RI), vistas de arquitectura, registro de decisiones de arquitectura (ADR-01 y ADR-02), modelo entidad-relación en PostgreSQL, especificación de endpoints, esquema de padrón local cifrado, prototipos UI/UX accesibles (WCAG 2.1 AA) y plan de pruebas.
2. **Construcción, integración y validación por incrementos (`H2` a `H5`):**
   - *Incremento 1 (`H2`):* `MOD-00` (base transversal), `MOD-01` (usuarios, roles y MFA), `MOD-02` (gestión de eventos), `MOD-03` (registro e invitaciones) y `MOD-07` (notificaciones), integrados contra *sandboxes* de servicios externos.
   - *Incremento 2 (`H3`):* `MOD-04` (proveedores), `MOD-05` (agenda y detección de conflictos) y `MOD-06` (presupuesto de eventos).
   - *Incremento 3 (`H4`):* `MOD-11` (acreditación digital QR con validación < 300 ms, modo sin conexión cifrado y sincronización idempotente) y `MOD-08` (encuestas de satisfacción habilitadas por asistencia efectiva).
   - *Incremento 4 (`H5`):* `MOD-10` (patrocinadores y carga diferida de banners ≤ 400 ms), `MOD-09` (administración, auditoría y reportes CSV/PDF) y pruebas integrales de carga (1 000 usuarios concurrentes), seguridad, accesibilidad WCAG 2.1 AA, compatibilidad multinavegador/móvil y usabilidad SUS.
3. **Transición y entrega (`H6`):** aprovisionamiento del entorno productivo con alta disponibilidad, despliegue de aplicación y base de datos, guías de usuario (incluida la guía rápida operativa de `MOD-11`), configuración de monitoreo de incidencias (`MTTR < 24 h`) y canales de retroalimentación, repositorio versionado (`v1.0.0`) y acta de entrega final.

### Cláusula 3. Exclusiones explícitas del alcance
Para evitar ambigüedades e incumplimientos impropios, quedan expresamente **excluidos** de este contrato (salvo acuerdo posterior mediante orden de cambio remunerada):
1. **Operación continua, mantenimiento evolutivo, soporte post-garantía y retiro (*Disposal*)** del sistema tras la firma del acta de entrega `H6` y el vencimiento del periodo de garantía correctiva limitada (Cláusula 11).
2. **Funcionalidades nuevas** derivadas de la retroalimentación de usuarios reales recolectada después del lanzamiento en producción.
3. **Resultados comerciales y mercadeo:** el cumplimiento de metas de adopción de mercado en los seis meses posteriores al lanzamiento, campañas de marketing, ventas o captación de usuarios.
4. **Desarrollo y costos productivos de terceros (`RSG-04`):** no se construyen motores propios de pagos, mensajería, mapas ni MFA. Las licencias, suscripciones, tarifas por transacción y cuentas en producción de los servicios externos (`RI-06` a `RI-09`) corren exclusivamente por cuenta de **EL CLIENTE**.
5. **Aplicaciones móviles nativas** en tiendas (App Store / Google Play), **hardware** (lectores QR dedicados, impresoras o teléfonos para personal logístico del cliente), **internacionalización multiidioma** y **analítica predictiva**.

---

## III. TIEMPO Y DINERO (TIPO DE CONTRATO, PLAZOS Y PAGOS)

### Cláusula 4. Modalidad contractual (Tipo de contrato)
Con base en el marco de clasificación de contratos (FAR) y dado que el alcance está delimitado en una línea base verificable de 52 RF y 17 RNF con riesgos cuantificados en la reserva de contingencia, las partes acuerdan un **Contrato a Precio Fijo con pagos ligados a hitos y procedimiento formal de órdenes de cambio**.
- **Asignación del riesgo:** **EL PROVEEDOR** asume el riesgo de eficiencia y desviaciones internas dentro del alcance base (respaldado por la reserva de contingencia incluida en el precio fijo); **EL CLIENTE** asume el costo de solicitudes de cambio de alcance o imprevistos externos no imputables al proveedor, para los cuales se establece una reserva de gestión contractual (Cláusula 6).

### Cláusula 5. Plazo de ejecución y cronograma de hitos
El plazo máximo de ejecución es de **seis (6) meses calendario (123 días hábiles en Colombia)**, contados desde el **18 de enero de 2027** hasta la **fecha límite contractual del 16 de julio de 2027** (semana 26). La duración esperada conforme al análisis PERT-CPM es de **116.68 días hábiles** (cierre previsto el **8 de julio de 2027**, semana 25), conservando **6.32 días hábiles** de holgura de proyecto en la semana 26 frente a contingencias menores:

| Hito (Milestone) | Entregable y criterio de verificación | Fecha estimada de cierre | Semana |
|---|---|---|---|
| **Inicio** | Firma de contrato y apertura de entornos | 18 ene 2027 | Sem 1 |
| **H1** (`ACT-04`) | Línea base de requisitos, arquitectura (ADR), BD y plan de pruebas aprobados | 11 feb 2027 | Sem 4 |
| **H2** (`ACT-10`) | Incremento 1 validado en *staging* (núcleo, registro e integraciones *sandbox*) | 29 mar 2027 | Sem 11 |
| **H3** (`ACT-14`) | Incremento 2 validado en *staging* (proveedores, agenda y presupuesto) | 20 abr 2027 | Sem 14 |
| **H4** (`ACT-18`) | Incremento 3 validado en *staging* y campo (acreditación QR *offline* y encuestas) | 26 may 2027 | Sem 19 |
| **H5** (`ACT-22`) | Incremento 4 validado (patrocinadores, admin, carga, seguridad, WCAG y SUS) | 30 jun 2027 | Sem 24 |
| **H6** (`ACT-27`) | Prototipo desplegado en producción HA, guías, monitoreo y acta de entrega final | 8 jul 2027 *(límite: 16 jul 2027)* | Sem 25 *(26)* |

### Cláusula 6. Valor del contrato, reserva de gestión y forma de pago
El valor total a precio fijo por la ejecución del alcance base es de **DOSCIENTOS TREINTA Y NUEVE MILLONES TRESCIENTOS VEINTISIETE MIL OCHOCIENTOS CUARENTA Y NUEVE PESOS M/CTE ($239 327 849 COP)** *(valores expresados antes de IVA, de acuerdo con el régimen tributario aplicable)*, desglosado así:
- **Costo base de ejecución:** $221 454 677 COP (personal, gastos generales, *staging*, producción durante Transición, 3 dispositivos de prueba, *sandboxes*, pruebas de carga y pruebas SUS).
- **Reserva de contingencia incorporada:** $17 873 172 COP (equivalente al valor monetario esperado de los riesgos identificados `RSG-01` a `RSG-07`).

**Reserva de gestión contractual (techo para cambios e imprevistos no identificados):** adicionalmente, **EL CLIENTE** mantendrá una provisión de **ONCE MILLONES NOVECIENTOS SESENTA Y SEIS MIL TRESCIENTOS NOVENTA Y DOS PESOS M/CTE ($11 966 392 COP)** —5 % de la línea base—, elevando el techo financiero máximo del proyecto a **$251 294 242 COP**. Esta reserva **no forma parte del precio fijo facturable** y solo podrá ejecutarse total o parcialmente mediante **Orden de Cambio** aprobada por escrito por ambas partes (Cláusula 10).

**Esquema de pagos ligado a hitos (alineado con la Curva S):** los pagos se realizarán mediante transferencia electrónica dentro de los diez (10) días hábiles siguientes a la firma del acta de aceptación del hito correspondiente y la radicación de la factura electrónica:

| Cuota / Hito | Condición de desembolso | % del valor fijo | Monto (COP) |
|---|---|---|---|
| **Cuota 1 — Anticipo** | Firma del contrato y activación de infraestructura inicial | 15 % | $35 899 177 |
| **Cuota 2 — H1** | Acta de aprobación de requisitos, arquitectura y plan de pruebas | 10 % | $23 932 785 |
| **Cuota 3 — H2** | Acta de validación del Incremento 1 (núcleo y registro) | 20 % | $47 865 570 |
| **Cuota 4 — H3** | Acta de validación del Incremento 2 (logística y planificación) | 15 % | $35 899 177 |
| **Cuota 5 — H4** | Acta de validación del Incremento 3 (acreditación QR y encuestas) | 15 % | $35 899 177 |
| **Cuota 6 — H5** | Acta de validación del Incremento 4 (sistema completo y pruebas RNF) | 15 % | $35 899 177 |
| **Cuota 7 — H6** | Firma del Acta de Entrega y Aceptación Final en producción | 10 % | $23 932 786 |
| **Total precio fijo** | | **100 %** | **$239 327 849** |

---

## IV. PROPIEDAD INTELECTUAL Y CONFIDENCIALIDAD

### Cláusula 7. Propiedad intelectual y derechos de autor
1. **Cesión de derechos patrimoniales:** **EL PROVEEDOR** cede de manera exclusiva, irrevocable y sin limitación territorial a favor de **EL CLIENTE** la totalidad de los **derechos patrimoniales** de autor sobre el código fuente original, esquemas de base de datos, interfaces y documentación producidos específicamente para **EventMaster**. Esta cesión se perfecciona y transfiere de forma definitiva únicamente cuando el producto haya sido entregado y **EL CLIENTE** haya cancelado el **100 % del precio pactado** (y las órdenes de cambio aprobadas).
2. **Derechos morales:** conforme al **artículo 6bis del Convenio de Berna** y a la Ley 23 de 1982 de Colombia, los **derechos morales** (paternidad e integridad intelectual de la obra) son inalienables e irrenunciables y permanecen en cabeza de los autores integrantes de **EL PROVEEDOR**, sin que ello limite la libre explotación comercial, modificación o evolución futura del software por parte de **EL CLIENTE**.
3. **Software de terceros y código abierto (*FOSS*):** los frameworks, bases de datos y librerías de terceros incorporados (tales como React, PostgreSQL y librerías de lectura QR/cifrado) continúan regidos por sus licencias originales de código abierto (MIT, PostgreSQL, Apache 2.0 u homólogas permisivas). **EL PROVEEDOR** garantiza que no incorporará componentes bajo licencias *copyleft* restrictivas que obliguen a liberar el código propietario de **EL CLIENTE**.

### Cláusula 8. Confidencialidad y protección de datos personales
1. **Deber de reserva:** **EL PROVEEDOR** se obliga a mantener estricta reserva sobre la información técnica, comercial, bases de datos, llaves criptográficas, credenciales de acceso y datos personales suministrados por **EL CLIENTE**, absteniéndose de divulgarlos a terceros o usarlos para fines distintos a la ejecución de este contrato. Esta obligación permanecerá vigente durante toda la ejecución del contrato y por un término adicional de **tres (3) años** contados desde su terminación.
2. **Protección de datos y seguridad (`RSG-06`):** en concordancia con la Ley Estatutaria 1581 de 2012 (*habeas data* en Colombia), el tratamiento de datos en ambientes de desarrollo y *staging* se hará con **datos ficticios o anonimizados** (`07d`). En producción, el software implementará cifrado del 100 % de datos sensibles en tránsito y reposo (`RNF-09`), padrón local QR 100 % cifrado basado en resúmenes criptográficos sin exposición de datos personales en claro (`RNF-17`) y autenticación multifactor (`RNF-08`).

---

## V. CALIDAD, COOPERACIÓN, CAMBIOS Y GARANTÍA

### Cláusula 9. Criterios y procedimiento de aceptación (Anexo 2)
1. **Criterios objetivos de aceptación:** cada incremento y la entrega final se evaluarán exclusivamente contra: (a) los criterios de aceptación de los 52 RF registrados en GitHub Issues y (b) los umbrales cuantitativos de los **17 RNF** (`RNF-01` a `RNF-17`).
2. **Acuerdos técnicos específicos del dominio:**
   - *Operación sin conexión (`RNF-15`, cerrando brecha detectada en revisión de `07a`/`07c`):* las partes acuerdan como criterio medible de aceptación el **100 % de validaciones operativas** frente al padrón local descargado en modo avión y **0 % de pérdida de registros** al restablecer la red.
   - *Riesgo residual de doble puerta sin conexión (`RSG-02` / `ADR-01`):* **EL CLIENTE** reconoce que si dos dispositivos desconectados escanean el mismo QR simultáneamente en puertas distintas antes de reconectar, ambos verán el pase como válido localmente; el cumplimiento de `RNF-16` (0 pases duplicados) se verifica al reconectar mediante sincronización idempotente que acepta la primera marca de tiempo, rechaza la segunda y la registra en el listado de anomalías (`RF-54`).
   - *Indicadores de operación continua (`RNF-03` uptime ≥ 99.9 %, `RNF-11` MTTR < 24 h y `RNF-12` MTBF ≥ 1 000 h):* dado que solo pueden medirse tras meses de operación real (fuera del alcance), su aceptación previa a `H6` se acreditará mediante pruebas de conmutación en alta disponibilidad, estabilidad continua en *staging*/producción y simulacro cronometrado de atención de incidente crítico.
   - *Límites de activos de patrocinadores (`RSG-03`):* el cumplimiento de `RNF-13` (≤ 400 ms) aplica sobre recursos que cumplan las validaciones de formato (WebP/PNG/JPG), peso máximo y dimensiones impuestas por `MOD-10`; en caso de enlaces externos degradados, el sistema activará carga asíncrona con *timeout* y respaldo estático.
   - *Capacidad de concurrencia (`RSG-01`):* el cumplimiento de `RNF-01`, `RNF-02` y `RNF-06` (≤ 500 ms en el 95 % de peticiones) se verifica hasta el techo contratado de **1 000 usuarios concurrentes y 100 eventos activos** sobre la infraestructura aprovisionada.
3. **Procedimiento y plazos de revisión:** una vez entregado cada hito (`H1`–`H6`) con su reporte de pruebas, **EL CLIENTE** dispondrá de **cinco (5) días hábiles** para verificar el entregable y suscribir el Acta de Aceptación o notificar por escrito las no conformidades objetivas frente al Anexo 1. **EL PROVEEDOR** contará con **cinco (5) días hábiles** para subsanar las no conformidades imputables al software y someterlas a nueva verificación. Si **EL CLIENTE** no emite observaciones dentro del plazo de revisión, el hito se entenderá **aceptado tácitamente** para no bloquear la ruta crítica del cronograma.

### Cláusula 10. Obligaciones de cooperación del Cliente, control de cambios y escalamiento
1. **Obligaciones críticas de EL CLIENTE (mitigación de `RSG-04` y `RSG-05`):**
   - Designar un representante técnico con autoridad de decisión para participar en las revisiones de los hitos `H1` a `H6` dentro de los plazos pactados.
   - Confirmar a más tardar en el cierre de **H1 (11 de febrero de 2027)** los proveedores definitivos de pasarela de pagos (`RI-06`) y servicio de mapas (`RI-08`).
   - Proveer y costear las cuentas, licencias y **credenciales productivas** de los cuatro servicios externos (`RI-06` a `RI-09`) a más tardar en la **semana 18 (17 de mayo de 2027)**, antes del aprovisionamiento productivo (`ACT-23`). Cualquier demora en esta entrega desplazará proporcionalmente el cronograma sin penalización para **EL PROVEEDOR**.
2. **Procedimiento de control de cambios de alcance (`RSG-05`):** toda solicitud nueva o modificación sobre la línea base `H1` que surja durante las revisiones iterativas (`H2` a `H5`) deberá presentarse por escrito. **EL PROVEEDOR** entregará en un plazo máximo de **tres (3) días hábiles** un análisis técnico de impacto en puntos de historia, ruta crítica, costo y riesgos. Las partes podrán acordar: (a) rechazar el cambio, (b) diferirlo a una fase evolutiva posterior al contrato, (c) intercambiarlo por una funcionalidad secundaria de esfuerzo equivalente sin afectar plazo ni precio, o (d) aprobar una **Orden de Cambio (Otrosí)** financiada con cargo a la reserva de gestión ($11 966 392 COP) o mediante ajuste acordado de precio y fecha límite. Ningún cambio se ejecutará sin aprobación escrita.
3. **Escalamiento de problemas:** incidentes técnicos o bloqueos con proveedores externos se escalarán primero entre el Director del Proyecto y el representante técnico de **EL CLIENTE** (respuesta en 24 h hábiles); de no resolverse en tres (3) días hábiles, pasarán a los representantes legales de ambas partes.

### Cláusula 11. Garantía correctiva limitada
A partir de la firma del Acta de Entrega Final (`H6`), **EL PROVEEDOR** otorga una **garantía correctiva sin costo adicional** por un término de **noventa (90) días calendario**, limitada exclusivamente a corregir defectos reproducibles (*bugs*) atribuibles al código fuente desarrollado que incumplan las especificaciones del Anexo 1, con un tiempo objetivo de atención para incidentes críticos inferior a 24 horas (`MTTR < 24 h`, `RNF-11`).
- **Exclusiones de la garantía:** quedan excluidas las fallas originadas por cambios unilaterales de las APIs o caídas de los servicios externos (`RI-06`–`RI-09`), modificaciones realizadas al código o base de datos por terceros no autorizados, fallas de hardware/batería/cámara en los dispositivos móviles del personal logístico, cargas superiores a 1 000 usuarios concurrentes sin escalamiento de infraestructura por parte de **EL CLIENTE**, o solicitudes de nuevas funcionalidades.

---

## VI. CONFLICTOS, PENALIZACIONES, TERMINACIÓN Y DISPOSICIONES FINALES

### Cláusula 12. Penalizaciones por retraso e incentivos de cumplimiento
1. **Penalización proporcional y con tope:** si **EL PROVEEDOR** incurre en un retraso injustificado atribuible exclusivamente a su gestión en la entrega de cualquiera de los hitos críticos (`H1` a `H5`), se aplicará una penalización del **uno por ciento (1 %) sobre el valor del hito retrasado** por cada semana completa de demora *(base proporcional al hito para no castigar el avance ya aceptado)*. Si el retraso supera la **fecha límite contractual final del 16 de julio de 2027 (`H6`)**, la penalización será del **uno por ciento (1 %) del valor total fijo del contrato** por cada semana completa de retraso adicional.
2. **Tope máximo acumulado:** las penalizaciones acumuladas durante toda la ejecución del contrato no podrán exceder en ningún caso el **diez por ciento (10 %) del valor total fijo ($23 932 785 COP)**. Alcanzado este tope, **EL CLIENTE** quedará facultado para invocar la terminación anticipada por incumplimiento grave (Cláusula 13).
3. **Causales eximentes:** no habrá lugar a penalización cuando el retraso provenga de fuerza mayor o caso fortuito, demoras de **EL CLIENTE** en aprobaciones de actas o entrega de credenciales productivas (`RSG-04`), cambios abruptos no anunciados en APIs externas durante la integración (cuando **EL PROVEEDOR** haya activado *mocks* y contingencia) o cambios de alcance aprobados por escrito.
4. **Mora en pagos de EL CLIENTE:** si **EL CLIENTE** incurre en mora superior a quince (15) días hábiles en el pago de un hito ya aceptado, **EL PROVEEDOR** podrá suspender temporalmente las actividades del incremento siguiente sin penalización y extender proporcionalmente las fechas de los hitos restantes.

### Cláusula 13. Terminación anticipada
El contrato podrá darse por terminado anticipadamente en los siguientes eventos:
1. **Por mutuo acuerdo** entre las partes, documentado en acta de liquidación.
2. **Por incumplimiento grave de EL PROVEEDOR:** cuando las penalizaciones por retraso alcancen el tope del 10 %, cuando una no conformidad crítica en un hito no sea subsanada tras dos (2) ciclos formales de corrección o por violación probada de la cláusula de confidencialidad (Cláusula 8), previa notificación escrita concediendo un término de diez (10) días hábiles para remediar cuando el incumplimiento sea subsanable.
3. **Por incumplimiento grave de EL CLIENTE:** mora injustificada en los pagos superior a treinta (30) días calendario o bloqueo imputable al Cliente (como no suministrar credenciales productivas ni autorizar alternativas) que paralice el proyecto por más de veinte (20) días hábiles.
4. **Efectos de la terminación:** en cualquier evento de terminación anticipada, **EL CLIENTE** pagará a **EL PROVEEDOR** la totalidad de los hitos ya aceptados y el porcentaje proporcional verificable de los entregables efectivamente ejecutados en el incremento en curso (respaldado por commits, reportes de pruebas y avance en el repositorio GitHub), y **EL PROVEEDOR** entregará el código y la documentación correspondientes a lo efectivamente pagado.

### Cláusula 14. Resolución de disputas
Toda controversia surgida en torno a la interpretación, ejecución o liquidación de este contrato se resolverá mediante el siguiente mecanismo escalonado:
1. **Arreglo directo:** negociación directa entre los representantes legales de ambas partes durante un plazo máximo de diez (10) días hábiles.
2. **Mediación / Conciliación:** de no lograrse acuerdo, las partes acudirán a una audiencia de conciliación extrajudicial ante el **Centro de Conciliación, Arbitraje y Amigable Composición de la Cámara de Comercio de Medellín para Antioquia**, dentro de los quince (15) días hábiles siguientes.
3. **Arbitraje:** si la conciliación fracasa total o parcialmente, la disputa será decidida en derecho y de forma obligatoria por un **Tribunal de Arbitramento** integrado por un (1) árbitro designado de común acuerdo (o por el citado Centro de la Cámara de Comercio de Medellín), con sede en Medellín, Colombia, cuyo laudo será vinculante para ambas partes.

### Cláusula 15. Ley aplicable y disposiciones generales
1. **Ley aplicable:** el presente contrato se rige en su integridad por las leyes de la **República de Colombia** (en particular el Código de Comercio, el Código Civil, la Ley 23 de 1982 sobre derechos de autor y la Ley 1581 de 2012 sobre protección de datos personales).
2. **Modificaciones por escrito:** ninguna modificación, adición, prórroga o renuncia a las disposiciones de este contrato tendrá validez salvo que conste por escrito en Otrosí u Orden de Cambio firmada por los representantes autorizados de ambas partes.
3. **Integridad y orden de prelación:** este documento junto con sus Anexos 1 a 4 y el [[08a-PMP]] constituyen el acuerdo íntegro entre las partes. En caso de discrepancia, prevalecerá este Contrato, seguido por el Anexo 1 y el PMP vigente.
4. **Divisibilidad (validez parcial):** si alguna cláusula de este contrato fuere declarada nula o ineficaz por autoridad competente, las demás cláusulas conservarán plena validez y obligatoriedad.

---

## VII. ANEXOS DEL CONTRATO

### Anexo 1 — Línea base técnica y de requisitos
- **Módulos y requisitos funcionales:** `[MOD-00]` a `[MOD-11]` y 52 RF activos (`[RF-01]` a `[RF-54]`, sin `RF-17` ni `RF-22`) registrados en GitHub Issues y la vista **Registro de Requisitos** del Project.
- **Requisitos no funcionales:** 17 RNF (`[RNF-01]` a `[RNF-17]`, Issues `#65`–`#81`), con la precisión contractual de `RNF-15` establecida en la Cláusula 9.
- **Actores, necesidades e interfaces:** [[01-Extension-Modelo-Verbal]], [[02b-Actores]], [[02c-Necesidades-Negocio]], [[02d-Necesidades-Interesados]] y [[02e-Requisitos-Interfaz]] (`RI-01` a `RI-15`).

### Anexo 2 — Plan de hitos, entregables y criterios de aceptación
- **EDT y entregables (`1.1.1`–`1.7.4`):** [[04b-Declaracion-Alcance]].
- **Modelo iterativo e incremental y criterios de salida por hito (`H1`–`H6`):** [[04c-Modelo-Ciclo-Vida]].
- **Cronograma PERT-CPM (`[ACT-01]`–`[ACT-27]`) y Curva S:** [[06a-Intro-Estimacion]], [[06b-Presupuesto-Curva-S]] y vista **Roadmap** del Project.

### Anexo 3 — Matriz de trazabilidad entre riesgos del proyecto y cláusulas contractuales

| Riesgo (Paso 5) | Exposición / VME | Cláusula contractual que lo gobierna | Mecanismo de protección / asignación |
|---|---|---|---|
| `RSG-01` Concurrencia en registro | Media × Medio ($2.80M) | Cláusula 9.2 y Cláusula 11 | Techo verificado de 1 000 concurrentes / 100 eventos (`RNF-06`) en pruebas de carga de `H5`; escalado de infraestructura fuera de ese límite a cargo del Cliente. |
| `RSG-02` Red inestable y QR *offline* | Alta × Alto ($4.67M) | Cláusula 3, Cláusula 9.2 y Cláusula 11 | Umbral medible para `RNF-15`; reconocimiento explícito de ventana residual de doble puerta desconectada (`ADR-01`) con reconciliación idempotente (`RNF-16`); exclusión de hardware del recinto. |
| `RSG-03` Banners pesados (`MOD-10`) | Media × Bajo ($0.93M) | Cláusula 9.2 | Validación obligatoria de formato/peso/dimensiones y *fallback* ante enlaces externos lentos para proteger `RNF-01`, `RNF-02` y `RNF-13`. |
| `RSG-04` Servicios externos (`RI-06`–`09`) | Alta × Medio ($3.27M) | Cláusula 3.4, Cláusula 10.1, Cláusula 11 y Cláusula 12.3 | Licencias, tarifas y entrega de credenciales productivas (máx. semana 18) transferidas al Cliente; eximente de penalización por demoras o cambios abruptos de APIs externas. |
| `RSG-05` Subestimación y *scope creep* | Media × Alto ($4.21M) | Cláusula 4, Cláusula 6 y Cláusula 10.2 | Precio fijo con contingencia incluida, reserva de gestión de $11.97M solo vía Orden de Cambio escrita, y opción pactada de intercambio/diferimiento de historias secundarias. |
| `RSG-06` Vulnerabilidades de seguridad | Baja × Alto ($1.75M) | Cláusula 8.2 y Cláusula 11 | Cifrado 100 % (`RNF-09`, `RNF-17`), MFA (`RNF-08`), datos anonimizados en *staging* y cumplimiento de Ley 1581 de 2012. |
| `RSG-07` Integridad de artefactos | Baja × Bajo ($0.23M) | Cláusula 13.4 y Cláusula 15.3 | GitHub (código, Wiki, Issues y actas) designado como fuente oficial de verificación para aceptación y liquidación proporcional. |

### Anexo 4 — Lista de verificación del contrato (ISO/IEC/IEEE 12207)

| Criterio de verificación contractual | Verificación en este contrato |
|---|---|
| ¿El proveedor tiene capacidad demostrada para cumplir los requisitos? | Sí: arquitectura validada con 5 roles especializados, 3 387 h planificadas, probabilidad de cumplimiento del 94.1 % y reservas por $29.84M ([[08a-PMP]]). |
| ¿Los requisitos son coherentes y cubren las necesidades del usuario? | Sí: trazabilidad completa `NEG` → `NI` → 52 RF / 17 RNF / 15 RI en Anexo 1, incluyendo las dos extensiones (`MOD-10` y `MOD-11`). |
| ¿Existen procedimientos para cambios de requisitos y escalamiento de problemas? | Sí: Cláusula 10.2 (orden de cambio escrita y uso de reserva de gestión) y Cláusula 10.3 (escalamiento en 24 h / 3 días hábiles). |
| ¿Están definidas cooperación, propiedad, garantía, derechos de autor y confidencialidad? | Sí: Cláusulas 7 (cesión patrimonial y derechos morales Convenio de Berna), 8 (confidencialidad + 3 años y Ley 1581), 10.1 (cooperación Cliente) y 11 (garantía 90 días). |
| ¿Existen criterios y procedimientos medibles de aceptación? | Sí: Cláusula 9 y Anexo 2 (criterios de los 52 RF, umbrales de los 17 RNF incluida precisión de `RNF-15`, plazos de 5 + 5 días hábiles y aceptación por hito `H1`–`H6`). |

---

## VIII. FIRMAS

En constancia de aceptación, las partes suscriben el presente contrato en dos (2) ejemplares del mismo tenor en Medellín, Antioquia, a los 18 días del mes de enero de 2027.

| Por **EL CLIENTE** (Adquirente) | Por **EL PROVEEDOR** (Suministrador) |
|---|---|
| _________________________________________ | _________________________________________ |
| **Nombre:** [Representante Legal del Cliente] | **Nombre:** [Director del Proyecto — `JU4NESZz`] |
| **Cargo:** Representante Legal | **Cargo:** Director del Proyecto — Consultora Grupo 07 |
| **Fecha:** 18 / 01 / 2027 | **Fecha:** 18 / 01 / 2027 |