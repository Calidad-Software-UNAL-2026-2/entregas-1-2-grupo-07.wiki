# Plan de Gestión del Proyecto (PMP) — EventMaster

---

## Portada *(Title Page)*

- **Nombre del proyecto:** EventMaster — Plataforma Web Integral para la Gestión del Ciclo de Vida de Eventos
- **Identificador del documento:** `PMP-EVENTMASTER-G07-v1.0`
- **Versión / Estado:** Versión 1.0 — Línea base inicial (Entrega 1)
- **Fecha de emisión:** 7 de diciembre de 2026
- **Organización emisora:** Consultora Grupo 07 — Calidad de Software (Universidad Nacional de Colombia, Sede Medellín)
- **Repositorio de control:** `Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07`
- **Norma de estructuración:** ISO/IEC/IEEE 16326:2009 (*Systems and software engineering — Life cycle processes — Project management*)

---

## Página de firmas *(Signature Page)*

Este Plan de Gestión del Proyecto ha sido consolidado tras revisión cruzada por los cinco integrantes de la consultora y se somete a revisión y aprobación del comité evaluador en el marco de la licitación de EventMaster:

| Rol en el proyecto | Integrante (GitHub) | Liderazgo de *tailoring* | Estado de revisión | Fecha |
|---|---|---|---|---|
| Director del proyecto | `JU4NESZz` | Paso 6 — Estimación, cronograma y presupuesto | Aprobado (revisión cruzada) | 2026-12-06 |
| Arquitecto de software | `jjuanr` | Paso 7 · A — Arquitectura y Diseño | Aprobado (revisión cruzada) | 2026-12-06 |
| Desarrollador backend / Líder de integración | `juasanchezme` | Paso 7 · B — Integración | Aprobado (revisión cruzada) | 2026-12-06 |
| Desarrollador frontend y móvil | `Manuelmera` | Paso 7 · C — Implementación | Aprobado (revisión cruzada) | 2026-12-06 |
| Responsable de calidad (QA) y riesgos | `Jchamorrob` | Paso 5 — Gestión de riesgos | Aprobado (revisión cruzada) | 2026-12-06 |
| Comité evaluador / Adquirente *(simulado)* | Equipo docente — Calidad de Software | Aprobación de propuesta de licitación | Pendiente de sustentación | — |

---

## Historial de cambios *(Change History)*

- **Proyecto:** EventMaster
- **Estado de revisión actual:** Línea base inicial `1.0` (Entrega 1)

| Versión | Fecha | Secciones que cambiaron | Por qué |
|---|---|---|---|
| 1.0 | 2026-12-06 | Versión inicial completa (Portada, Cláusulas 1 a 9, Anexos e Índice) | Entrega 1 — Consolidación integral de los Pasos 1 a 7 bajo ISO/IEC/IEEE 16326:2009, tras revisión cruzada de los 17 RNF, Pareto sobre 30 fallos, cronograma PERT-CPM y presupuesto |
| 2.0 | *(Pendiente — Entrega 2)* | *(Se actualizarán Cláusulas 4.2, 6.5, 8.6, 8.7 y 9 con Plan de Medición, Calidad en Uso, KPIs, PDCA y Mejora Continua)* | *(Entrega 2 — Plan de calidad + actualización del PMP)* |

---

## Prefacio *(Preface)*

Este Plan de Gestión del Proyecto (PMP) consolida la estrategia técnica, gerencial y normativa mediante la cual la Consultora Grupo 07 propone planificar, construir, verificar y entregar el prototipo funcional de **EventMaster** dentro de un plazo máximo de seis meses. Su propósito es ofrecer al adquirente (y al comité evaluador de la licitación) una vista unificada, coherente y defendible del alcance, el ciclo de vida, los riesgos, el cronograma, el presupuesto y los procesos adaptados de **ISO/IEC/IEEE 12207:2017** y **CMMI-DEV v1.3**.

**Audiencia prevista:** el comité evaluador/adquirente (que valora la viabilidad técnica y económica de la propuesta), los cinco integrantes del equipo consultor (quienes utilizan el documento como línea base de ejecución y sustentación) y los revisores de calidad.

**Nota de rigor normativo y brechas:** El documento sigue estrictamente el orden normativo de la Cláusula 5 (Figura 1) de la **ISO/IEC/IEEE 16326:2009**, sintetizando el trabajo de los Pasos 1 a 7 y remitiendo a las páginas de la Wiki, a GitHub Issues y a GitHub Projects solo como referencia de detalle. Las secciones que no aplican al alcance contractual o que corresponden a fases posteriores del curso (como la Entrega 2) no se omiten: se declaran y justifican explícitamente como **brechas o adaptaciones razonadas** (consolidado en el Anexo A).

---

## Tabla de contenido *(Table of Contents)*

- [1. Visión general del proyecto *(Project overview)*](#1-visión-general-del-proyecto-project-overview)
  - [1.1 Resumen del proyecto *(Project summary)*](#11-resumen-del-proyecto-project-summary)
  - [1.2 Evolución del plan *(Evolution of the plan)*](#12-evolución-del-plan-evolution-of-the-plan)
- [2. Referencias *(References)*](#2-referencias-references)
- [3. Definiciones *(Definitions)*](#3-definiciones-definitions)
- [4. Contexto del proyecto *(Project context)*](#4-contexto-del-proyecto-project-context)
  - [4.1 Modelo de procesos *(Process model)*](#41-modelo-de-procesos-process-model)
  - [4.2 Plan de mejora de procesos *(Process improvement plan)*](#42-plan-de-mejora-de-procesos-process-improvement-plan)
  - [4.3 Plan de infraestructura *(Infrastructure plan)*](#43-plan-de-infraestructura-infrastructure-plan)
  - [4.4 Métodos, herramientas y técnicas *(Methods, tools and techniques)*](#44-métodos-herramientas-y-técnicas-methods-tools-and-techniques)
  - [4.5 Plan de aceptación del producto *(Product acceptance plan)*](#45-plan-de-aceptación-del-producto-product-acceptance-plan)
  - [4.6 Organización del proyecto *(Project organization)*](#46-organización-del-proyecto-project-organization)
- [5. Planificación del proyecto *(Project planning)*](#5-planificación-del-proyecto-project-planning)
  - [5.1 Iniciación del proyecto *(Project initiation)*](#51-iniciación-del-proyecto-project-initiation)
  - [5.2 Planes de trabajo del proyecto *(Project work plans)*](#52-planes-de-trabajo-del-proyecto-project-work-plans)
- [6. Evaluación y control del proyecto *(Project assessment and control)*](#6-evaluación-y-control-del-proyecto-project-assessment-and-control)
  - [6.1 Plan de gestión de requisitos *(Requirements management plan)*](#61-plan-de-gestión-de-requisitos-requirements-management-plan)
  - [6.2 Plan de control de cambios del alcance *(Scope change control plan)*](#62-plan-de-control-de-cambios-del-alcance-scope-change-control-plan)
  - [6.3 Plan de control del cronograma *(Schedule control plan)*](#63-plan-de-control-del-cronograma-schedule-control-plan)
  - [6.4 Plan de control del presupuesto *(Budget control plan)*](#64-plan-de-control-del-presupuesto-budget-control-plan)
  - [6.5 Plan de aseguramiento de la calidad *(Quality assurance plan)*](#65-plan-de-aseguramiento-de-la-calidad-quality-assurance-plan)
  - [6.6 Plan de gestión de subcontratistas *(Subcontractor management plan)*](#66-plan-de-gestión-de-subcontratistas-subcontractor-management-plan)
  - [6.7 Plan de cierre del proyecto *(Project closeout plan)*](#67-plan-de-cierre-del-proyecto-project-closeout-plan)
- [7. Entrega del producto *(Product delivery)*](#7-entrega-del-producto-product-delivery)
- [8. Planes de procesos de soporte *(Supporting process plans)*](#8-planes-de-procesos-de-soporte-supporting-process-plans)
  - [8.1 Supervisión del proyecto y ambiente de trabajo *(Project supervision and work environment)*](#81-supervisión-del-proyecto-y-ambiente-de-trabajo-project-supervision-and-work-environment)
  - [8.2 Gestión de decisiones *(Decision management)*](#82-gestión-de-decisiones-decision-management)
  - [8.3 Gestión de riesgos *(Risk management)*](#83-gestión-de-riesgos-risk-management)
  - [8.4 Gestión de la configuración *(Configuration management)*](#84-gestión-de-la-configuración-configuration-management)
  - [8.5 Gestión de la información *(Information management)*](#85-gestión-de-la-información-information-management)
  - [8.6 Aseguramiento de la calidad *(Quality assurance)*](#86-aseguramiento-de-la-calidad-quality-assurance)
  - [8.7 Medición *(Measurement)*](#87-medición-measurement)
  - [8.8 Revisiones y auditorías *(Reviews and audits)*](#88-revisiones-y-auditorías-reviews-and-audits)
  - [8.9 Verificación y validación *(Verification and validation)*](#89-verificación-y-validación-verification-and-validation)
- [9. Planes adicionales *(Additional plans)*](#9-planes-adicionales-additional-plans)
- [Anexos *(Annexes)*](#anexos-annexes)
- [Índice *(Index)*](#índice-index)

---

## Lista de figuras *(List of Figures)*

| Código | Descripción | Ubicación de referencia |
|---|---|---|
| Fig. 1 | Mapa de procesos completo (estratégicos, de apoyo y clave) de EventMaster | [[03a-Mapa-Procesos-Caracterizacion]] |
| Fig. 2 | Estructura de Desglose del Trabajo (EDT/WBS) e hitos H1–H6 | [[04b-Declaracion-Alcance]] |
| Fig. 3 | Modelo de ciclo de vida iterativo e incremental (Fase 0, 4 incrementos, Transición y 4 bucles) | [[04c-Modelo-Ciclo-Vida]] |
| Fig. 4 | Curva S de costos acumulados (costo base, línea base de costos y presupuesto total) | [[06b-Presupuesto-Curva-S]] |
| Fig. 5 | Diagrama de Gantt interactivo del proyecto (vista **Roadmap** por Milestone) | GitHub Project `PMP — grupo-07` |

## Lista de tablas *(List of Tables)*

| Código | Descripción | Sección en este PMP |
|---|---|---|
| Tabla 1 | Resumen de entregables principales (internos y al adquirente) | 1.1.3 |
| Tabla 2 | Resumen del cronograma por hitos (H1–H6), presupuesto y esquema de pagos | 1.1.4 |
| Tabla 3 | Referencias normativas, técnicas y documentales del proyecto | 2 |
| Tabla 4 | Matriz RACI resumida de autoridades y responsabilidades | 4.6.3 |
| Tabla 5 | Conciliación de estimaciones de esfuerzo (FPA, Planning Poker y cronograma) | 5.1.1 |
| Tabla 6 | Asignación de costos por rubro y perfil profesional | 5.2.4 |
| Tabla 7 | Perfil resumido de riesgos y reserva de contingencia (`RSG-01` a `RSG-07`) | 8.3 |
| Tabla 8 | Matriz consolidada de brechas y adaptaciones normativas frente a ISO/IEC/IEEE 16326:2009 | Anexo A |

---

## 1. Visión general del proyecto *(Project overview)*

### 1.1 Resumen del proyecto *(Project summary)*

#### 1.1.1 Propósito, alcance y objetivos *(Purpose, scope and objectives)*

**Propósito y necesidad de negocio.** Organizar un evento exige coordinar planificación, registro, proveedores, agenda, presupuesto y evaluación posterior; la fragmentación actual genera fricción operativa y experiencias deficientes. **EventMaster** resuelve esta necesidad centralizando el ciclo de vida completo del evento en una única plataforma web adaptable, orientada a seis actores humanos (Organizador, Asistente, Administrador, Proveedor, Patrocinador y Personal logístico) e integrada con cuatro servicios externos (pasarela de pagos, notificaciones, mapas y autenticación multifactor).

**Extensiones propuestas por el equipo.** Al analizar el modelo verbal original, la consultora identificó dos vacíos críticos y decidió cerrarlos explícitamente como parte de la propuesta de valor:
1. **Patrocinadores y visibilidad de marca (`MOD-10`):** habilita el modelo comercial otorgando a las empresas patrocinadoras un espacio propio para gestionar banners, logotipos y enlaces, y medir impresiones y clics en tiempo real, con carga asíncrona y diferida ≤ 400 ms (`RNF-13`).
2. **Acreditación digital y control de acceso en sitio mediante QR (`MOD-11`):** conecta la inscripción en línea con la ejecución física del evento mediante un pase digital único validable desde dispositivos móviles en < 300 ms (`RNF-14`), operando sin conexión con padrón local 100 % cifrado (`RNF-15`, `RNF-17`) y sincronización idempotente con 0 pases duplicados (`RNF-16`), garantizando que solo los asistentes efectivos accedan a la encuesta post-evento (`RF-32`, `RF-53`).

**Objetivos y criterio de satisfacción.** El objetivo general (`OBJ-01`) es entregar en seis meses un **prototipo funcional**, verificado, validado y desplegado en producción con alta disponibilidad, que implemente los **11 módulos funcionales** (`MOD-01` a `MOD-11`) más el módulo transversal (`MOD-00`), cubriendo **52 requisitos funcionales** (`RF-01` a `RF-54`, excluidos `RF-17` y `RF-22` durante la depuración), **17 requisitos no funcionales** (`RNF-01` a `RNF-17`) y **15 requisitos de interfaz** (`RI-01` a `RI-15`). La satisfacción de estos objetivos se determina mediante el cumplimiento de los criterios de aceptación de los 52 RF, la verificación objetiva de los umbrales de los 17 RNF (entre ellos carga ≤ 3 s, respuesta ≤ 500 ms incluso con 1 000 usuarios concurrentes, disponibilidad ≥ 99.9 %, usabilidad SUS ≥ 80, accesibilidad WCAG 2.1 AA, éxito ≥ 95 %, MFA y cifrado al 100 %, MTTR < 24 h y MTBF ≥ 1 000 h) y la aprobación de los hitos `H1` a `H6`.

**Relación con otros proyectos.** EventMaster es un desarrollo independiente (*greenfield*); no se integra con sistemas heredados internos del adquirente, aunque interactúa mediante APIs con cuatro servicios comerciales externos.

- *Referencia oficial de requisitos:* [[01-Extension-Modelo-Verbal]], [[02b-Actores]], [[02c-Necesidades-Negocio]], [[02d-Necesidades-Interesados]], [[02e-Requisitos-Interfaz]], [[04b-Declaracion-Alcance]] y la vista **Registro de Requisitos** en GitHub Projects (`[MOD-00]` a `[MOD-11]`, 52 `[RF-XX]` y 17 `[RNF-XX]`).

#### 1.1.2 Supuestos y restricciones *(Assumptions and constraints)*

**Restricciones impuestas:**
- **Plazo:** horizonte cerrado de seis meses calendario, modelado desde el **18 de enero de 2027** hasta una fecha límite del **16 de julio de 2027** (**123 días hábiles** disponibles descontando festivos de Colombia en 2027).
- **Tecnología:** interfaz web adaptable desarrollada en **React** (compatible con las 2 últimas versiones de Chrome, Firefox, Safari y Edge, y pantallas móviles desde 360 px), base de datos **PostgreSQL** y lectura de QR a través de la cámara web del dispositivo móvil con almacenamiento local cifrado.
- **Equipo y gestión:** equipo cerrado de **5 integrantes** con revisión cruzada obligatoria (ningún artefacto es propiedad exclusiva de una persona), trazabilidad completa en GitHub y marco normativo basado en ISO/IEC/IEEE 12207:2017, CMMI-DEV v1.3 e ISO/IEC/IEEE 16326:2009.
- **Calidad y entrega:** cumplimiento de los 17 RNF cuantificados y entrega limitada a un **prototipo funcional desplegado**, no a una operación comercial indefinida.

**Supuestos clave del proyecto:**
- **Arquitectura e interfaces externas:** la comunicación frontend–backend se implementa como API REST en JSON sobre HTTPS (`RI-05`). La pasarela de pagos (`RI-06`), el servicio de notificaciones (`RI-07`), el servicio de mapas (`RI-08`) y el proveedor MFA (`RI-09`) se integran como servicios externos comerciales, asumiendo que el cliente provee a tiempo sus cuentas, licencias y tarifas productivas.
- **Estimación y costos:** al no contar con históricos propios, la estimación paramétrica usa una productividad de referencia de **9 h/PF** (benchmark ISBSG), una velocidad de **27 puntos de historia** por iteración de 10 días hábiles, salarios de referencia del mercado de Medellín (Indeed Colombia) con factor prestacional **1.52** y 10 % de gastos generales.
- **Contexto académico:** los interesados externos y usuarios de prueba SUS son simulados por el equipo docente y participantes de prueba.

**Exclusiones del alcance (qué NO entra):** quedan explícitamente fuera del contrato la operación continua, el mantenimiento a largo plazo, el soporte post-garantía y el retiro (*Disposal*) del sistema; las funcionalidades evolutivas posteriores al lanzamiento; la garantía comercial de la meta de adopción rápida post-lanzamiento y las campañas de marketing/ventas; el desarrollo propio o pago de licencias productivas de los 4 servicios externos; aplicaciones móviles nativas en tiendas; provisión de hardware o credenciales físicas; internacionalización multiidioma y analítica predictiva avanzada.

- *Detalle de referencia:* [[04b-Declaracion-Alcance]] (secciones 2 y 4) y [[06a-Intro-Estimacion]].

#### 1.1.3 Entregables del proyecto *(Project deliverables)*

Los entregables se derivan directamente de los nodos de nivel 3 de la EDT (`1.1.1` a `1.7.4`), diferenciando aquellos de entrega formal al adquirente de los productos de trabajo internos que alimentan fases sucesivas:

| Código EDT | Entregable | Tipo | Hito / Fecha | Medio de entrega y empaquetado |
|---|---|---|---|---|
| `1.1.1`–`1.1.3` | PMP consolidado (v1.0), Declaración de alcance, EDT, Modelo de ciclo de vida, Registro de riesgos, Estimación (FPA/Planning Poker), Cronograma PERT-CPM, Presupuesto/Curva S y Contrato | Al adquirente (Oferta y línea base) | H1 — 11 feb 2027 *(oferta previa en licitación)* | GitHub Wiki (`.wiki.git`), GitHub Issues/Projects y hoja `.xlsx` adjunta |
| `1.2.1`–`1.2.3` | Línea base de requisitos (52 RF, 17 RNF, 15 RI), vistas de arquitectura, ADR, modelo ER en PostgreSQL, especificación de API, prototipos UI/UX accesibles y plan de pruebas | Interno + Aprobación de adquirente | H1 — 11 feb 2027 | Repositorio GitHub (etiqueta `baseline-H1`) y Wiki |
| `1.3.1`–`1.6.4` | Cuatro incrementos funcionales integrados en *staging*, reportes de pruebas por incremento, defectos resueltos, actas de revisión y reportes de estado (`1.1.4`) | Interno + Validación con adquirente | H2 (29 mar), H3 (20 abr), H4 (26 may), H5 (30 jun 2027) | Entorno *staging* en la nube + *releases* etiquetados en GitHub |
| `1.1.5`–`1.1.6` | Repositorio y Wiki versionados, índice de entregables, registros de revisión cruzada y control de no conformidades | Interno (soporte y auditoría) | Transversal (H1–H6) | GitHub (historial de commits, PRs y comentarios en Issues) |
| `1.7.1`–`1.7.4` | Entorno productivo HA desplegado, código fuente y BD PostgreSQL productiva, guías de usuario (incluye guía rápida de `MOD-11`), monitoreo activo (MTTR < 24 h), canales de feedback y acta de entrega final | Al adquirente (Entrega final) | H6 — 8 jul 2027 | Despliegue en nube productiva + repositorio GitHub (`v1.0.0`) + acta firmada |

No se requieren empaquetados físicos ni logística de transporte: todos los artefactos se entregan por vía electrónica y despliegue controlado en la nube.

- *Detalle de referencia:* [[04b-Declaracion-Alcance]] (secciones 5 y 6).

#### 1.1.4 Resumen del cronograma y presupuesto *(Schedule and budget summary)*

El proyecto tiene una duración esperada de **116.68 días hábiles** (σ = 4.04 días) dentro de una ventana disponible de **123 días hábiles** (18 de enero al 16 de julio de 2027), lo que proporciona **6.32 días hábiles de holgura** y una **probabilidad del 94.1 %** (Z = 1.56) de culminar a tiempo. La fecha esperada de cierre es el **8 de julio de 2027** (semana 25), dejando la semana 26 como margen de seguridad.

El presupuesto consolidado asciende a **$251 294 242 COP**, conformado por un **costo base de $221 454 677 COP**, una **reserva de contingencia de $17 873 172 COP** (8.1 % del costo base, derivada del valor monetario esperado de los 7 riesgos) —que conforma la **línea base de costos de $239 327 849 COP**— y una **reserva de gestión de $11 966 392 COP** (5 % de la línea base, administrada exclusivamente por el director ante imprevistos no identificados).

**Esquema de hitos y pagos propuesto (referencia contractual):** para mantener alineado el flujo de caja con la Curva S acumulada de la línea base de costos, los pagos se vinculan a la firma del contrato y a la aprobación formal de cada hito (los términos jurídicos vinculantes se establecen en [[08b-Contrato]]):

| Evento / Hito | Entregable de cierre | Semana / Fecha | Línea base acumulada (Curva S) | % de pago sugerido | Monto sobre línea base ($239 327 849) |
|---|---|---|---|---|---|
| Firma de contrato | Inicio formal y aprovisionamiento inicial | Sem 1 — 18 ene 2027 | $8 020 268 (3.4 %) | 15 % (Anticipo) | $35 899 177 |
| **H1** (`ACT-04`) | Línea base de requisitos y arquitectura aprobada | Sem 4 — 11 feb 2027 | $32 696 131 (13.7 %) | 10 % | $23 932 785 |
| **H2** (`ACT-10`) | Incremento 1 validado: núcleo y registro | Sem 11 — 29 mar 2027 | $99 023 948 (41.4 %) | 20 % | $47 865 570 |
| **H3** (`ACT-14`) | Incremento 2 validado: logística y planificación | Sem 14 — 20 abr 2027 | $133 486 270 (55.8 %) | 15 % | $35 899 177 |
| **H4** (`ACT-18`) | Incremento 3 validado: acreditación QR y evaluación | Sem 19 — 26 may 2027 | $186 741 957 (78.0 %) | 15 % | $35 899 177 |
| **H5** (`ACT-22`) | Incremento 4 validado: sistema completo y RNF | Sem 24 — 30 jun 2027 | $236 358 166 (98.8 %) | 15 % | $35 899 177 |
| **H6** (`ACT-27`) | Prototipo desplegado y acta de entrega firmada | Sem 25 — 8 jul 2027 | $239 327 849 (100.0 %) | 10 % | $23 932 786 |
| **Total** | | **25 semanas efectivas** | **$239 327 849** | **100 %** | **$239 327 849** |

*(Nota: la reserva de gestión de $11 966 392 COP no se factura de forma automática; solo se activa mediante orden de cambio aprobada por el adquirente y el director del proyecto).*

- *Detalle de referencia:* [[06a-Intro-Estimacion]], [[06b-Presupuesto-Curva-S]], [[08b-Contrato]] y vista **Roadmap** del Project.

---

### 1.2 Evolución del plan *(Evolution of the plan)*

El PMP es un documento vivo bajo control de configuración en el repositorio git de la Wiki (`entregas-1-2-grupo-07.wiki.git`). Su versión inicial (`v1.0`) se establece tras la revisión cruzada del equipo y se somete a aprobación en la sustentación de la Entrega 1.

**Política de actualización y difusión:**
- **Actualizaciones programadas:** el PMP se revisa y actualiza formalmente en dos momentos clave: (1) al cierre de cada hito de incremento (`H1` a `H5`) si las actas de revisión aprueban cambios de alcance, cronograma, presupuesto o perfil de riesgos; y (2) en la **Entrega 2 (`v2.0`)**, cuando se incorporan el Plan de Calidad de Producto, Calidad en Uso, KPIs de procesos críticos, el ciclo PDCA y las prácticas de mejora continua.
- **Actualizaciones no programadas:** se disparan ante solicitudes de cambio aprobadas, materialización de riesgos críticos (`RSG-01` a `RSG-06`) o activación de la reserva de gestión.
- **Control de cambios y distribución:** toda modificación exige actualizar la tabla de *Historial de cambios*, registrar un mensaje de commit descriptivo que indique el paso y el motivo del ajuste, y contar con verificación cruzada de un integrante distinto al autor. La difusión a los interesados se realiza directamente a través de la publicación en la Wiki y el registro de estado en [[Home]].

---

## 2. Referencias *(References)*

| ID | Título / Documento | Versión / Fecha | Autor / Organización | Acceso / Ubicación |
|---|---|---|---|---|
| REF-00 | *Enunciado del proyecto: Plataforma de Gestión de Eventos "EventMaster" (Modelo verbal / RFP — Grupo 07)* | 2026-2 | Prof. Albeiro Espinosa Bedoya — UNAL Sede Medellín | MinasLap |
| REF-01 | *ISO/IEC/IEEE 16326:2009 — Systems and software engineering — Life cycle processes — Project management* | 1.ª ed., dic. 2009 | ISO / IEC / IEEE | Material normativo del curso |
| REF-02 | *ISO/IEC/IEEE 12207:2017 — Systems and software engineering — Software life cycle processes* | 1.ª ed., nov. 2017 | ISO / IEC / IEEE | Material normativo del curso |
| REF-03 | *CMMI para Desarrollo (CMMI-DEV), Versión 1.3* | v1.3, nov. 2010 | Software Engineering Institute (SEI) | Material normativo del curso |
| REF-04 | *A Guide to the Business Analysis Body of Knowledge (BABOK Guide)* | v3.0, 2015 | IIBA | Referencia de ingeniería de requisitos (Paso 2) |
| REF-05 | *Web Content Accessibility Guidelines (WCAG) 2.1 — Nivel AA* | Jun. 2018 | W3C | Estándar de referencia para `RNF-05` |
| REF-06 | *Rúbrica de Evaluación Entrega 1 — Calidad de Software y Guía de Implementación en GitHub* | 2026-2 | Curso Calidad de Software — UNAL Sede Medellín | MinasLap |
| REF-07 | *Benchmark de productividad de software (9 h/PF)* | Referencia vigente | ISBSG | Documentado en hoja `Supuestos` de `Paso6-EventMaster-Estimacion-Cronograma-Presupuesto.xlsx` |
| REF-08 | *Promedios salariales de desarrollo de software en Medellín* | Consulta 2026 | Indeed Colombia | Documentado en [[06b-Presupuesto-Curva-S]] y hoja `Supuestos` |
| REF-09 | *Hoja de cálculo de estimación, PERT-CPM, costos, reservas y Curva S* | v1.0, 2026 | Consultora Grupo 07 | Adjunta en [[06a-Intro-Estimacion]] (`Paso6-EventMaster-Estimacion-Cronograma-Presupuesto.xlsx`) |
| REF-10 | *Artefactos del repositorio EventMaster (Wiki `01` a `08b`, `docs/mapa-procesos.md`, Issues `#1`–`#115` y Project)* | Línea base v1.0, dic. 2026 | Consultora Grupo 07 | `https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-07` |

**Desviaciones normativas declaradas y justificadas:**
- **ISO/IEC/IEEE 12207:2017:** se declara conformidad adaptada (*tailored conformance*, Cláusula 4.3 y Anexo A). Se seleccionan 12 procesos pertinentes y se excluyen procesos organizacionales corporativos (Portafolio, Recursos Humanos a escala empresarial) y procesos técnicos post-entrega (Operación, Mantenimiento a largo plazo y Retiro), coherente con la naturaleza de prototipo funcional a 6 meses.
- **CMMI-DEV v1.3:** se adopta institucionalización al nivel **GG 2** (proceso administrado) omitiendo políticas corporativas de nivel organizacional (`GP 2.1`) y prácticas que requieren ejecución real continua (`GP 2.8` y `GP 2.10` donde se justifica en cada *tailoring*).
- **ISO/IEC/IEEE 16326:2009:** se aplica la estructura completa de la Cláusula 5, declarando de manera transparente las brechas propias del contexto académico y los planes reservados para la Entrega 2 (Anexo A).

---

## 3. Definiciones *(Definitions)*

- **ADR (*Architecture Decision Record*):** registro documentado de una decisión arquitectónica significativa, sus alternativas evaluadas y su justificación.
- **BABOK v3:** cuerpo de conocimiento en análisis de negocio utilizado para clasificar actores, necesidades de negocio, necesidades de interesados y requisitos de solución e interfaz.
- **CMMI-DEV:** modelo de madurez de capacidades orientado al desarrollo de software (*Capability Maturity Model Integration for Development*).
- **Curva S:** representación gráfica del costo acumulado planificado a lo largo del tiempo (línea base de desempeño de costos).
- **EDT / WBS (*Work Breakdown Structure*):** descomposición jerárquica orientada a entregables del alcance total del proyecto.
- **FPA (*Function Point Analysis*):** técnica de estimación de tamaño funcional de software basada en transacciones (EI, EO, EQ) y datos (ILF, EIF).
- **Idempotencia:** propiedad de la sincronización del módulo QR (`MOD-11`) por la cual procesar múltiples veces un mismo evento de validación produce el mismo efecto que procesarlo una sola vez, garantizando 0 pases duplicados (`RNF-16`).
- **MFA (*Multi-Factor Authentication*):** autenticación mediante segundo factor obligatorio para proteger cuentas (`RNF-08`, `RI-09`).
- **MTBF (*Mean Time Between Failures*):** tiempo medio entre fallos en producción (`RNF-12`: ≥ 1 000 h).
- **MTTR (*Mean Time To Repair*):** tiempo medio de recuperación ante incidentes críticos (`RNF-11`: < 24 h).
- **Padrón local cifrado:** copia encriptada de los identificadores/resúmenes criptográficos de asistentes confirmados almacenada en el dispositivo móvil del personal logístico para validar QR sin conexión (`RNF-15`, `RNF-17`).
- **PERT / CPM:** técnicas de estimación probabilística de duraciones (O, M, P → TE, σ) y determinación de la ruta crítica y holguras del cronograma.
- **Planning Poker:** técnica de estimación ágil por consenso en escala Fibonacci expresada en puntos de historia (*Story Points*, SP).
- **RF / RNF / RI:** Requisito Funcional, Requisito No Funcional y Requisito de Interfaz.
- **SUS (*System Usability Scale*):** cuestionario estandarizado de usabilidad en escala 0–100 (`RNF-04`: ≥ 80).
- **Tailoring:** adaptación formal y justificada de procesos, actividades, tareas y prácticas normativas a las restricciones específicas de un proyecto.
- **VME (Valor Monetario Esperado):** producto de la probabilidad de ocurrencia por el impacto económico de un riesgo, empleado para cuantificar la reserva de contingencia.

---

## 4. Contexto del proyecto *(Project context)*

### 4.1 Modelo de procesos *(Process model)*

**Selección de procesos (tailoring de ISO/IEC/IEEE 12207:2017).** De acuerdo con las Cláusulas 1.3, 1.4, 5.4.2 y 5.7 de la norma —que no prescriben un ciclo único y habilitan la aplicación iterativa e incremental—, se estructuraron **12 procesos** en tres niveles:
- **Estratégicos (3):** Planificación del Proyecto (`6.3.1`), Evaluación y Control del Proyecto (`6.3.2`) y Gestión de Riesgos (`6.3.4`).
- **De apoyo (3):** Gestión de la Configuración (`6.3.5`), Aseguramiento de la Calidad (`6.3.8`) y Gestión de la Información (`6.3.6`).
- **Clave / Misionales (6):** Definición de Requisitos (`6.4.2`–`6.4.3`), Arquitectura y Diseño (`6.4.4`–`6.4.5`), Implementación (`6.4.7`), Integración (`6.4.8`), Verificación y Validación (`6.4.9`, `6.4.11`) y Transición (`6.4.10`).

**Modelo de ciclo de vida.** Se adopta un **modelo iterativo e incremental de flujo único, precedido por una Fase 0 de investigación y diseño inicial**. La Fase 0 (semanas 1–4, cierre en `H1`) fija la línea base de requisitos, arquitectura y plan de pruebas. A continuación, el producto se construye en **4 incrementos acumulativos** (`H2` a `H5`): (1) Núcleo y registro (`MOD-00` a `MOD-03`, `MOD-07`), (2) Logística y planificación (`MOD-04` a `MOD-06`), (3) Acreditación QR y evaluación (`MOD-11`, `MOD-08` —ubicado antes del final para dejar un incremento de margen frente al mayor riesgo técnico `RSG-02`—) y (4) Patrocinadores, administración y consolidación de RNF (`MOD-10`, `MOD-09`). Cada incremento ejecuta Implementación → Integración → Verificación y Validación → Revisión de incremento, incorporando cuatro bucles de retroalimentación (corrección interna de defectos, repriorización de backlog, control formal de cambios sobre `H1` y un cuarto bucle evolutivo post-lanzamiento fuera del alcance contractual). El ciclo cierra con **Transición** (`H6`, semana 25).

**Procesos críticos con tailoring profundo (Paso 7).** Mediante análisis de causa raíz y principio de Pareto sobre los **30 fallos posibles** (17 RNF + 7 riesgos + 6 tramos de ruta crítica), se seleccionaron tres procesos que concentran el **73.3 %** de las causas raíz: **Arquitectura y Diseño** (12/30 = 40.0 %), **Integración** (6/30 = 20.0 %) e **Implementación** (4/30 = 13.3 %), todos adaptados con citas textuales de ISO 12207 y CMMI (`TS`, `PI`, `VER` y `GG 2`).

- *Detalle de referencia:* [[03a-Mapa-Procesos-Caracterizacion]], `docs/mapa-procesos.md`, [[04c-Modelo-Ciclo-Vida]], [[07a-Aplicacion-Normativa]] y [[07c-Proceso-Arquitectura-Diseno]] a [[07e-Proceso-Implementacion]].

### 4.2 Plan de mejora de procesos *(Process improvement plan)*

> **Brecha declarada (Entrega 1 → cubierta en Entrega 2).** En la presente versión `v1.0` no se incluye todavía un plan formal de mejora continua de procesos. Si bien las revisiones de incremento (`H2` a `H5`) contemplan ajustes al backlog y el registro de anomalías en GitHub Issues (`6.4.7.3 c) 1)`, `6.4.8.3 c) 1)`), la definición formal de indicadores de desempeño de procesos críticos (KPIs bajo GQM), el diagnóstico de causa raíz mediante un **ciclo PDCA** (Ishikawa y 5 Porqués) y la institucionalización de prácticas de mejora continua corresponden al alcance de la **Entrega 2**, tras la cual esta sección será completada en la versión `v2.0` del PMP.

### 4.3 Plan de infraestructura *(Infrastructure plan)*

El ambiente de ingeniería de software y despliegue requerido para EventMaster se organiza en tres capas:
- **Entorno de desarrollo y gestión:** estaciones de trabajo personales de los 5 integrantes con VS Code, Node.js, React, PostgreSQL local, Git y el ecosistema público/privado de GitHub (repositorio, Wiki, Issues, Projects, Actions/CI), respaldado por licencias de herramientas de gestión presupuestadas en semana 1 ($600 000 COP).
- **Entorno de integración y pruebas:** servidor de *staging* en la nube activo de la semana 1 a la 25 ($150 000 COP/semana), créditos de *sandbox* para los 4 servicios externos en semana 8 ($500 000 COP), un simulador de cortes de red, **3 dispositivos móviles físicos** adquiridos en semana 14 (2 Android de gama baja y 1 iPhone, $4 200 000 COP) para validar lectura QR y compatibilidad `RNF-07`/`RNF-14`, e infraestructura temporal para pruebas de carga en semana 23 ($1 500 000 COP).
- **Entorno productivo de transición:** infraestructura en la nube con alta disponibilidad aprovisionada entre las semanas 19 y 25 ($375 000 COP/semana) con monitoreo de alertas para garantizar `RNF-03` y `RNF-11`.

> **Brecha / Adaptación declarada:** Los aspectos físicos que menciona la norma (oficinas, escritorios, seguridad física de instalaciones, personal administrativo y servicios de aseo) **no aplican**, dado que la consultora opera bajo modalidad académica distribuida/remota y los recursos de cómputo personal están cubiertos dentro del rubro de gastos generales (10 % del costo de personal).

- *Detalle de referencia:* [[03a-Mapa-Procesos-Caracterizacion]], [[06b-Presupuesto-Curva-S]], [[07d-Proceso-Integracion]] y [[07e-Proceso-Implementacion]].

### 4.4 Métodos, herramientas y técnicas *(Methods, tools and techniques)*

| Área | Métodos, estándares y técnicas | Herramientas |
|---|---|---|
| Ingeniería de requisitos | BABOK v3, análisis documental, historias de usuario con criterios de aceptación, trazabilidad bidireccional | GitHub Wiki, GitHub Issues (sub-issues), vista **Registro de Requisitos** |
| Arquitectura y diseño | Puntos de vista (contexto, componentes/despliegue, datos), ADR, evaluación *make/buy/reuse*, WCAG 2.1 AA, diseño *offline-first* e idempotente | Herramientas de modelado y diagramación (draw.io), prototipado UI/UX |
| Construcción e integración | Desarrollo iterativo e incremental, ramas por módulo, *Adapter Pattern* para terceros, programación segura (OWASP), integración guiada por riesgo | React, API REST/JSON/HTTPS, PostgreSQL, librerías QR/cifrado, VS Code, GitHub Actions |
| Estimación y cronograma | Análisis de Puntos de Función (FPA), Planning Poker (Fibonacci), PERT (O/M/P), Ruta Crítica (CPM), Curva S | Hoja de cálculo formulada (`.xlsx`), GitHub Milestones y vista **Roadmap** |
| Calidad, riesgos y V&V | Análisis cualitativo de riesgos y VME, revisión entre pares (`VER SG 2`), evaluación objetiva (`GP 2.9`), pruebas unitarias, integración, carga, campo QR y encuesta SUS | GitHub Issues (`riesgo`), Pull Requests, sandboxes, simulador de red, herramientas de carga |

### 4.5 Plan de aceptación del producto *(Product acceptance plan)*

La aceptación del producto se realiza de manera progresiva al cierre de cada hito (`H1` a `H6`) y se ratifica en la entrega final (`ACT-27`), apoyada en criterios objetivos verificables:
- **Aceptación funcional:** cumplimiento del 100 % de los criterios de aceptación de los 52 RF implementados en su respectivo incremento, sin defectos críticos o bloqueantes abiertos.
- **Aceptación de calidad (17 RNF):** evidencia cuantitativa por método de verificación acordado:
  - *Pruebas de carga y rendimiento (`ACT-21`):* carga ≤ 3 s (`RNF-01`), respuesta ≤ 500 ms (`RNF-02`), 1 000 usuarios concurrentes / 100 eventos con degradación < 10 % (`RNF-06`) y carga diferida de banners ≤ 400 ms (`RNF-13`).
  - *Pruebas de campo y simulación de red (`ACT-16`, `ACT-17`):* lectura QR < 300 ms (`RNF-14`), operación sin conexión (`RNF-15`) y 0 pases duplicados tras sincronización idempotente (`RNF-16`).
  - *Pruebas de seguridad e inspección (`ACT-21`, PRs):* MFA en 100 % de cuentas (`RNF-08`) y cifrado del 100 % de datos sensibles y padrón local (`RNF-09`, `RNF-17`).
  - *Pruebas de usabilidad, accesibilidad y compatibilidad (`ACT-21`):* SUS ≥ 80 con 15 participantes (`RNF-04`), WCAG 2.1 AA con 0 incumplimientos críticos (`RNF-05`) y 100 % de flujos críticos aprobados en 4 navegadores y pantallas desde 360 px (`RNF-07`).
  - *Pruebas de fiabilidad y simulacros operativos (`ACT-09`, `ACT-21`, `ACT-26`):* tasa de éxito ≥ 95 % (`RNF-10`); dado que `RNF-03` (uptime ≥ 99.9 %), `RNF-11` (MTTR < 24 h) y `RNF-12` (MTBF ≥ 1 000 h) solo son medibles en operación continua, su aceptación previa al lanzamiento se valida mediante pruebas de conmutación en infraestructura HA, estabilidad sostenida y simulacro cronometrado de atención de incidente.
- **Observación abierta en línea base:** durante la revisión de arquitectura se identificó que `RNF-15` (`#75`) carece de meta numérica explícita; su criterio de aceptación operativo se acuerda con el adquirente en el contrato (100 % de lecturas operativas sin conectividad y 0 pérdida de registros locales al reconectar).

> **Brecha / Adaptación declarada:** En el contexto académico no existe un comité técnico de aceptación de un cliente real en sitio; dicho rol es asumido por el equipo docente en las revisiones de hito y en la sustentación, y las formalidades jurídicas de aceptación (plazos de inspección y silencio positivo/rechazo) se consolidan en [[08b-Contrato]].

### 4.6 Organización del proyecto *(Project organization)*

#### 4.6.1 Interfaces externas *(External interfaces)*

El proyecto mantiene tres fronteras organizacionales externas claramente delimitadas:
1. **Adquirente / Comité evaluador:** define las necesidades del negocio, participa en la validación de hitos (`H1` a `H6`), aprueba solicitudes de cambio sobre la línea base y asume la provisión de licencias y cuentas productivas de los servicios externos.
2. **Proveedores de servicios externos (`RI-06` a `RI-09`):** pasarela de pagos, servicio de notificaciones, servicio de mapas y proveedor MFA, cuya interacción es estrictamente técnica vía APIs y entornos *sandbox* (bajo el riesgo `RSG-04`).
3. **Usuarios de prueba externos (semana 23):** 15 participantes reclutados mediante incentivos presupuestados ($600 000 COP) para validar usabilidad bajo el cuestionario SUS (`RNF-04`).

> **Brecha declarada:** No existe interacción con una organización matriz corporativa ni con subcontratistas de desarrollo externos.

#### 4.6.2 Interfaces internas *(Internal interfaces)*

La consultora opera como una célula autónoma de **5 integrantes** con roles técnicos y de gestión complementarios, sin jerarquías intermedias (tramo de control = 5, dentro del rango recomendado por la norma):
- **Dirección y control:** el Director del proyecto coordina el cronograma, el presupuesto, el control de cambios y la comunicación con el adquirente.
- **Ingeniería (Arquitectura, Backend/Integración y Frontend/Móvil):** interactúan directamente mediante Pull Requests, ADR y contratos de interfaz versionados en GitHub.
- **Soporte independiente interno (QA y Riesgos):** el Responsable de calidad mantiene independencia funcional sobre las revisiones cruzadas (`GP 2.9`) y la verificación de seguridad (`VER SG 2`), reportando no conformidades directamente al Director y a los responsables técnicos.

#### 4.6.3 Autoridades y responsabilidades *(Authorities and responsibilities)*

| Proceso / Área de trabajo | Director (`JU4NESZz`) | Arquitecto (`jjuanr`) | Backend / Integración (`juasanchezme`) | Frontend / Móvil (`Manuelmera`) | Calidad / Riesgos (`Jchamorrob`) |
|---|---|---|---|---|---|
| Planificación, estimación, cronograma y presupuesto | **A / R** | C | C | C | C |
| Gestión de riesgos (`RSG-01`–`RSG-07`) | C | C | C | C | **A / R** |
| Definición de requisitos (línea base) | A | R | R | R | R |
| Arquitectura y diseño (ADR, BD, contratos API) | I | **A / R** | C | C | C *(revisa GP 2.9)* |
| Implementación (`MOD-01`–`MOD-11`) | I | C | R *(API/BD)* | **A / R** *(UI/QR)* | C *(revisa VER)* |
| Integración (*staging*, *sandboxes*, sincronización) | I | C | **A / R** | R | C |
| Verificación, validación y aseguramiento de calidad | A | C | C | C | **R** |
| Gestión de la configuración e información | C | R | R | R | **A / R** |
| Transición, despliegue y acta de entrega (`H6`) | **A** | C | R | R | C |

*Convención RACI: **R** = Responsable de ejecutar · **A** = Aprobador / Autoridad final · **C** = Consultado · **I** = Informado.*  
*Responsables específicos de riesgos en Issues:* `juasanchezme` (`RSG-01`), `Jchamorrob` (`RSG-02`, `RSG-03`), `Manuelmera` (`RSG-04`, `RSG-06`), `JU4NESZz` (`RSG-05`), `jjuanr` (`RSG-07`).

---

## 5. Planificación del proyecto *(Project planning)*

### 5.1 Iniciación del proyecto *(Project initiation)*

#### 5.1.1 Plan de estimación *(Estimation plan)*

La estimación de esfuerzo se ejecutó aplicando **dos técnicas independientes** sobre los 52 RF vigentes y contrastándolas contra una estimación de abajo hacia arriba (*bottom-up*) derivada de las 27 actividades de la EDT:

| Técnica | Base y supuestos | Resultado | Desviación frente al cronograma |
|---|---|---|---|
| **Análisis de Puntos de Función (FPA)** | 32 EI (127), 11 EO (63), 9 EQ (32), 16 ILF (136), 4 EIF (20) = 378 PF sin ajustar × VAF 1.13 (TDI 48); productividad 9 h/PF (ISBSG) | **427.1 PF ajustados → 3 844 horas** (esfuerzo total; 22.9 personas-mes) | Cronograma queda **-11.9 %** (457 h ≈ $26 686 632 COP) |
| **Planning Poker** | Consenso del equipo en escala Fibonacci (17/52 historias a segunda ronda); velocidad 27 SP / iteración de 10 días hábiles | **239 SP → 8.85 iteraciones → 2 762 horas** de construcción (88.5 días) | Difiere **+2.9 %** en horas (+0.8 % en días vs. 87.8 días) |
| **Cronograma (línea base adoptada)** | 27 actividades `[ACT-01]`–`[ACT-27]` estimadas con PERT (O, M, P) y asignación fraccional por rol | **3 387 horas** totales en 116.68 días hábiles | Línea base adoptada; la brecha contra FPA queda cubierta por las reservas ($29 839 565 COP) |

**Política de reestimación:** al cierre de cada hito de incremento (`H2` a `H5`), el director recalibrará la velocidad real (SP/iteración) y el esfuerzo consumido frente a lo planificado; si la variación supera el 10 % o afecta la holgura del proyecto, se reestimarán las actividades remanentes en la hoja de cálculo del Paso 6.

- *Detalle de referencia:* [[06a-Intro-Estimacion]] y libro `Paso6-EventMaster-Estimacion-Cronograma-Presupuesto.xlsx`.

#### 5.1.2 Plan de dotación de personal *(Staffing plan)*

El proyecto opera con un equipo estable de **5 profesionales** provenientes de la propia consultora durante toda la ventana de 25 semanas (sin contratación externa ni alojamiento de personal del cliente): Director del proyecto, Arquitecto de software, Desarrollador backend, Desarrollador frontend y móvil, y Responsable de calidad (QA). La dedicación de cada perfil se nivela por actividad de modo que ningún integrante supere el 100 % de jornada laboral cuando corren actividades paralelas (por ejemplo, baja participación de desarrolladores en Fase 0 y Transición, y máxima ocupación durante los Incrementos 1 a 4).

> **Brecha declarada:** No se incluye un plan de reclutamiento, incorporación escalonada, reemplazo por rotación ni alojamiento de personal del cliente, ya que la dotación es fija y conocida desde el inicio del proyecto académico.

#### 5.1.3 Plan de adquisición de recursos *(Resource acquisition plan)*

Los recursos no humanos necesarios para habilitar la ruta crítica se adquieren en momentos específicos bajo responsabilidad del Director del proyecto:
- **Semana 1:** licencias y herramientas de gestión ($600 000 COP) e inicio del entorno *staging* ($150 000 COP/semana hasta semana 25).
- **Semana 8:** créditos de *sandbox* para SMS, MFA y pasarela de pagos ($500 000 COP), requisito previo obligatorio antes de `ACT-08` (integración del Incremento 1).
- **Semana 14:** compra de 3 dispositivos móviles de prueba —2 Android de gama baja y 1 iPhone— ($4 200 000 COP), requisito previo antes de iniciar `MOD-11` en `ACT-15`.
- **Semana 19:** aprovisionamiento del entorno de producción con alta disponibilidad ($375 000 COP/semana hasta semana 25, `ACT-23`).
- **Semana 23:** contratación de herramienta/infraestructura temporal para pruebas de carga ($1 500 000 COP) e incentivos para 15 participantes de pruebas SUS ($600 000 COP), previos a `ACT-21`.

> **Brecha declarada:** El proceso formal de liberación/disposición de activos al finalizar el proyecto y la contratación de servicios administrativos o de transporte no se detallan por tratarse de recursos digitales y equipos de laboratorio de la consultora.

#### 5.1.4 Plan de capacitación del personal *(Project staff training plan)*

El equipo cuenta con las competencias base en React, PostgreSQL, GitHub y técnicas de gestión. La única brecha técnica con impacto directo en un riesgo crítico (`RSG-06`, exposición de datos sensibles y credenciales) se atiende mediante una **sesión focalizada de programación segura** (práctica CMMI `GP 2.5` en [[07e-Proceso-Implementacion]]):
- **Contenido:** uso seguro de librerías de cifrado en PostgreSQL y almacenamiento local móvil, gestión de llaves/tokens por evento y lista de chequeo OWASP Top 10.
- **Modalidad, participantes y cronograma:** taller interno dirigido por el Arquitecto de software para los desarrolladores backend, frontend/móvil y QA (4 personas), ejecutado antes del inicio del Incremento 3 (`ACT-15`).
- **Criterio de salida:** aplicación verificable de la lista de chequeo de seguridad en el 100 % de los Pull Requests que manipulan cifrado, MFA o sincronización.

> **Brecha declarada:** No se contempla capacitación gerencial formal ni entrenamiento para personal externo del cliente durante el desarrollo (las guías operativas de usuario se entregan en Transición, `ACT-25`).

---

### 5.2 Planes de trabajo del proyecto *(Project work plans)*

#### 5.2.1 Actividades de trabajo *(Work activities)*

El alcance de la EDT se descompone en **27 paquetes de actividades** (`[ACT-01]` a `[ACT-27]`) registrados como Issues individuales con su entregable EDT asociado, predecesoras, estimaciones PERT (O, M, P, TE, σ) y valores CPM (ES, EF, LS, LF y holgura):
- **H1 — Fase 0 (6 actividades):** `ACT-01` (plan del proyecto), `ACT-02` (configuración repo/CI/staging), `ACT-03` (línea base de requisitos), `ACT-04` (arquitectura, BD y esquema offline), `ACT-05` (prototipos UI/UX) y `ACT-06` (plan de pruebas).
- **H2 a H5 — Cuatro incrementos (16 actividades, 4 por incremento):** Implementación (`ACT-07`, `11`, `15`, `19`), Integración (`ACT-08`, `12`, `16`, `20`), Verificación y Validación (`ACT-09`, `13`, `17`, `21`) y Revisión de incremento (`ACT-10`, `14`, `18`, `22`).
- **H6 — Transición (5 actividades):** `ACT-23` (aprovisionamiento producción HA), `ACT-24` (despliegue app y BD), `ACT-25` (guías de usuario), `ACT-26` (monitoreo MTTR y canales de feedback) y `ACT-27` (entrega final y acta).

- *Detalle de referencia:* [[04b-Declaracion-Alcance]] e Issues `#82` a `#108`.

#### 5.2.2 Asignación del cronograma *(Schedule allocation)*

El cronograma se construyó en días hábiles colombianos a partir del **18 de enero de 2027**:
- **Ruta crítica (21 actividades, holgura = 0.00 días):** `ACT-03 → ACT-04 → ACT-07 → ACT-08 → ACT-09 → ACT-10 → ACT-11 → ACT-12 → ACT-13 → ACT-14 → ACT-15 → ACT-16 → ACT-17 → ACT-18 → ACT-19 → ACT-20 → ACT-21 → ACT-22 → ACT-24 → ACT-26 → ACT-27`, sumando **116.68 días hábiles** (fin esperado: **8 de julio de 2027**).
- **Actividades con holgura (6):** `ACT-01` (11.66 d), `ACT-02` (15.66 d), `ACT-05` (4.17 d), `ACT-06` (5.33 d), `ACT-23` (15.34 d) y `ACT-25` (19.51 d).
- **Mayor variabilidad PERT:** la implementación del Incremento 1 (`ACT-07`, TE = 18.67 d, σ = 2.00 d) y del Incremento 3 (`ACT-15`, TE = 14.83 d, σ = 1.83 d) concentran la mayor incertidumbre de duración.
- **Restricciones externas de calendario:** festivos nacionales de 2027 (notablemente San José y Semana Santa en semana 10) y disponibilidad oportuna de credenciales de *sandbox* en semana 8.

- *Detalle de referencia:* [[06b-Presupuesto-Curva-S]] y vista **Roadmap** (Gantt) del GitHub Project.

#### 5.2.3 Asignación de recursos *(Resource allocation)*

Cada una de las 27 actividades cuenta con una asignación fraccional explícita de los cinco roles —documentada en la hoja `Costos` del libro del Paso 6—, asegurando un total de **3 387 horas-persona** distribuidas de forma balanceada y sin sobreasignaciones. Los recursos técnicos (entorno *staging*, *sandboxes*, dispositivos móviles, herramientas de carga y entorno productivo HA) quedan asignados a las semanas exactas de las actividades que los consumen (`ACT-02`, `ACT-08`, `ACT-15`, `ACT-21` y `ACT-23`).

#### 5.2.4 Asignación del presupuesto *(Budget allocation)*

El presupuesto asigna los costos por actividad y semana en pesos colombianos (COP), generando la **Curva S** acumulada de la semana 1 a la 25:

| Rubro presupuestal | Detalle de cálculo | Valor (COP) | % del total |
|---|---|---|---|
| **Costo de personal** | Director ($651 429/d), Arquitecto ($578 759/d), Backend ($454 747/d), Frontend/Móvil ($361 905/d), QA ($289 524/d) — salarios Medellín × 1.52 ÷ 21 d | $188 799 706 | 75.1 % |
| **Gastos generales** | 10 % sobre costo de personal (equipos, conectividad, administración) | $18 879 971 | 7.5 % |
| **Otros costos (no personal)** | Staging ($3.75M), Prod HA ($2.625M), 3 teléfonos ($4.2M), herramientas carga ($1.5M), licencias ($0.6M), incentivos SUS ($0.6M), sandboxes ($0.5M) | $13 775 000 | 5.5 % |
| **Costo base** | Suma de costos directos e indirectos planificados | **$221 454 677** | **88.1 %** |
| **Reserva de contingencia** | Suma del VME de `RSG-01` a `RSG-07` (costo diario equipo: $2 336 362) | $17 873 172 | 7.1 % |
| **Línea base de costos** | Costo base + Reserva de contingencia (base de control de Curva S) | **$239 327 849** | **95.2 %** |
| **Reserva de gestión** | 5 % de la línea base de costos para imprevistos no identificados | $11 966 392 | 4.8 % |
| **Presupuesto total** | **Techo financiero integral del proyecto** | **$251 294 242** | **100.0 %** |

- *Detalle de referencia:* [[06b-Presupuesto-Curva-S]] (tabla semanal de la Curva S y figura) y libro `.xlsx` del Paso 6.

#### 5.2.5 Plan de adquisiciones *(Procurement plan)*

Las adquisiciones del proyecto se limitan a compras directas y suscripciones bajo demanda de servicios estándar gestionadas por el Director del proyecto: créditos de *sandbox* (plazo límite semana 7–8, *lead time* de 5 días hábiles por validación de pasarela), 3 teléfonos móviles comerciales (semana 14), suscripciones cloud para *staging* y producción HA, licencias de herramientas y contratación de herramienta temporal de pruebas de carga (semana 23). Las cuentas, licencias y tarifas de operación productiva de los cuatro servicios externos (`RI-06` a `RI-09`) quedan contractualmente a cargo del adquirente.

> **Brecha declarada:** No existen licitaciones secundarias ni contratos de adquisición complejos con proveedores a medida; por tanto, no se requieren pliegos estándar de compras ni administración de contratos de suministro de terceros.

---

## 6. Evaluación y control del proyecto *(Project assessment and control)*

### 6.1 Plan de gestión de requisitos *(Requirements management plan)*

Los 52 RF, 17 RNF y 15 RI se administran como línea base en GitHub Issues (jerarquía Padre-Hijo `[MOD-XX]` → `[RF-XX]`/`[RNF-XX]`) y en la vista **Registro de Requisitos**, con trazabilidad bidireccional hacia necesidades de negocio (`NEG-01`–`NEG-09`), interesados (`NI-01`–`NI-16`), componentes arquitectónicos (`07c`) y Pull Requests (`07e`). Toda propuesta de cambio sobre un requisito en línea base se registra como comentario en su Issue y exige análisis de impacto sobre alcance, esfuerzo (SP), cronograma (ruta crítica), costo, riesgos y calidad antes de su aprobación por el equipo y el adquirente.

### 6.2 Plan de control de cambios del alcance *(Scope change control plan)*

Dado que el modelo iterativo e incremental permite retroalimentación al cierre de cada incremento (`H2` a `H5`), el riesgo de expansión descontrolada del alcance (*scope creep*, asociado a `RSG-05`) se controla mediante un procedimiento de cuatro pasos: (1) registro formal de la solicitud en el acta de revisión del incremento, (2) evaluación técnica de impacto en la línea base `H1`, ruta crítica y presupuesto, (3) decisión de aceptación, diferimiento al backlog post-lanzamiento o rechazo, y (4) si impacta el precio o la fecha límite del 16 de julio de 2027, formalización mediante orden de cambio contractual ([[08b-Contrato]]) y actualización de la EDT.

### 6.3 Plan de control del cronograma *(Schedule control plan)*

El seguimiento del cronograma se realiza semanalmente comparando el avance real en la vista **Roadmap** y la velocidad efectiva en puntos de historia (referencia: 27 SP/iteración) frente a las 21 actividades críticas y las fechas de los Milestones `H1` a `H6` (práctica `GP 2.8` en Integración e Implementación). Cualquier desviación que consuma más de 2 días de la holgura de proyecto (6.32 días) o amenace un hito activa acciones correctivas inmediatas: uso temporal de *mocks* ante retrasos externos (`RSG-04`), reasignación de esfuerzo con cargo a la reserva de contingencia o repriorización controlada de historias secundarias entre incrementos (como se ejemplifica en [[07e-Proceso-Implementacion]]).

> **Brecha declarada:** No se implementan aún métricas cuantitativas de Valor Ganado (EVM: SPI, SV) ni tableros de seguimiento con datos reales de ejecución; la línea base temporal queda lista para incorporarse al marco de medición de la Entrega 2.

### 6.4 Plan de control del presupuesto *(Budget control plan)*

El control financiero compara semanalmente el costo real acumulado (horas reportadas por rol y gastos ejecutados) contra la **Curva S de la línea base de costos** ($239 327 849 COP, [[06b-Presupuesto-Curva-S]]), conforme a la adaptación de ISO 12207 `6.3.2.3 a) 1)`. El uso de la **reserva de contingencia** ($17 873 172 COP) se autoriza cuando se materializa alguno de los riesgos `RSG-01` a `RSG-07` documentando el consumo por riesgo; el uso de la **reserva de gestión** ($11 966 392 COP) requiere aprobación expresa del Director del proyecto y solicitud formal de cambio.

> **Brecha declarada:** Los índices de desempeño de costos (CPI, CV, EAC) propios de Valor Ganado no se calculan en esta fase de licitación por ausencia de ejecución real.

### 6.5 Plan de aseguramiento de la calidad *(Quality assurance plan)*

El control de calidad combina prevención en proceso y verificación de producto: (1) evaluación objetiva independiente de la arquitectura contra principios y RNF por el Responsable de calidad (`GP 2.9`, [[07c-Proceso-Arquitectura-Diseno]]), (2) revisiones entre pares obligatorias en el 100 % de los Pull Requests con lista de chequeo de seguridad OWASP (`VER SG 2`, [[07e-Proceso-Implementacion]]), (3) criterios estrictos de entrada y salida en la integración por incremento (`PI SP 1.3`, [[07d-Proceso-Integracion]]) y (4) revisión cruzada documental antes de cerrar cada hito. Las no conformidades se registran como Issues enlazados al módulo/RNF afectado y bloquean el cierre del hito hasta su resolución.

> **Brecha declarada:** La evaluación formal de calidad de producto bajo ISO/IEC 25010/25023 y calidad en uso bajo ISO/IEC 25022, así como la auditoría de proveedores externos, se desarrollan en la **Entrega 2** (sección a enriquecer en `v2.0`).

### 6.6 Plan de gestión de subcontratistas *(Subcontractor management plan)*

> **Brecha declarada (No aplica).** El proyecto EventMaster es ejecutado íntegramente por los cinco integrantes de la consultora y **no contempla subcontratación** de componentes de software ni de gestión. Los servicios externos (`RI-06` a `RI-09`) son plataformas comerciales estándar consumidas vía API bajo responsabilidad contractual del adquirente, gestionadas mediante el proceso de Integración y el riesgo `RSG-04`.

### 6.7 Plan de cierre del proyecto *(Project closeout plan)*

El cierre del proyecto ocurre en el hito **H6 (`ACT-27`, 8 de julio de 2027)** e incluye: (1) verificación final de todos los entregables contra el índice de `04b` y las cláusulas del contrato, (2) firma del acta de entrega y aceptación del prototipo desplegado, (3) etiquetado de la línea base final (`v1.0.0`) y archivado íntegro del código, documentación Wiki, Issues y reportes de prueba en GitHub, y (4) cierre administrativo del acuerdo.

> **Brecha declarada:** Los elementos organizacionales de cierre previstos por la norma —plan de reasignación de personal a otros proyectos, sesiones corporativas *post-mortem* y archivo físico en biblioteca empresarial— no aplican al entorno académico de la entrega.

---

## 7. Entrega del producto *(Product delivery)*

La entrega del producto se ejecuta a través del proceso de **Transición** (`6.4.10`, semanas 19 a 25, actividades `ACT-23` a `ACT-27`), condicionada a la aprobación previa del Incremento 4 (`H5`, sistema completo validado). Comprende cinco pasos secuenciales y controlados:
1. **Aprovisionamiento productivo (`ACT-23`):** preparación del entorno en la nube con alta disponibilidad (`RNF-03`), configuración de variables y recepción de credenciales productivas de los 4 servicios externos provistas por el adquirente.
2. **Despliegue controlado (`ACT-24`):** instalación de la aplicación React/API y migración inicial de PostgreSQL en producción, con verificación de arranque, cifrado en tránsito/reposo y respaldo previo.
3. **Documentación de usuario (`ACT-25`):** entrega digital de guías de usuario por actor (Organizador, Asistente, Administrador, Proveedor, Patrocinador) y la guía rápida operativa de validación QR *offline* para Personal logístico (`MOD-11`).
4. **Monitoreo y retroalimentación (`ACT-26`):** activación de alertas y monitoreo de incidencias para soportar el objetivo de `MTTR < 24 h` (`RNF-11`) y habilitación de los canales de retroalimentación de usuarios requeridos para la fase de adopción.
5. **Transferencia y acta (`ACT-27`):** demostración operativa final y firma del acta de entrega (`H6`), transfiriendo la operación al adquirente.

> **Brecha declarada:** No se entregan manuales de mantenimiento de largo plazo ni programas presenciales de capacitación operativa, ya que la operación continua y el mantenimiento post-garantía están explícitamente excluidos del alcance (`04b`).

---

## 8. Planes de procesos de soporte *(Supporting process plans)*

*En cumplimiento de la Cláusula 5.8 de la ISO/IEC/IEEE 16326:2009, se incluyen los planes de todos los procesos de soporte aplicables y se justifica explícitamente cada brecha o limitación respecto al estándar.*

### 8.1 Supervisión del proyecto y ambiente de trabajo *(Project supervision and work environment)*

La supervisión cotidiana se apoya en sesiones periódicas de sincronización por iteración (2–3 semanas), seguimiento semanal de tareas en GitHub Projects y reglas claras de trabajo colaborativo: todo artefacto se gestiona dentro de GitHub, cada edición lleva mensaje descriptivo y ningún entregable pertenece a una sola persona. El Director vela por el balance de carga entre los cinco roles y media diferencias técnicas apoyándose en criterios medibles (RNF y ADR).

> **Brecha declarada:** No se formalizan evaluaciones individuales de desempeño laboral, esquemas de incentivos de RR. HH. ni políticas corporativas de resolución de conflictos, propios de estructuras empresariales permanentes.

### 8.2 Gestión de decisiones *(Decision management)*

Las decisiones técnicas y normativas de alto impacto se estructuran sobre criterios medibles y se registran con su justificación explícita para evitar reabrir debates en cada incremento:
- **Decisiones de arquitectura y *make/buy/reuse*:** documentadas en **ADR** (p. ej., `ADR-01` que eligió validación local QR con sincronización idempotente frente a validación en línea; `ADR-02` que adoptó carga diferida de banners; y contratación de servicios para MFA/pagos/mapas/notificaciones frente a desarrollo propio en [[07c-Proceso-Arquitectura-Diseno]]).
- **Priorización normativa:** criterio cuantitativo de **Pareto** sobre causas raíz de los 30 fallos posibles ([[07a-Aplicacion-Normativa]]).
- **Decisiones de alcance/riesgo:** tomadas en consenso por el equipo en las revisiones de incremento (`H1`–`H5`) y escaladas al adquirente si alteran plazo o costo.

> **Brecha declarada:** No se define una estrategia formal de *trade studies* con matrices multicriterio ponderadas para todas las categorías de decisión del proyecto (cláusula `6.3.3` completa de ISO 12207).

### 8.3 Gestión de riesgos *(Risk management)*

El proceso sigue el *tailoring* de **ISO/IEC/IEEE 12207:2017 (6.3.4)** y **CMMI RSKM** documentado en [[05a-Intro-Gestion-Riesgos]]. Se definieron seis categorías de riesgo propias del dominio, una escala cualitativa de probabilidad (Baja ≤ 15 %, Media 16–34 %, Alta ≥ 35 %) e impacto (Bajo 1–2 d, Medio 3–4 d, Alto ≥ 5 d-equipo) y un umbral de aceptación (solo exposición Baja se acepta; todo riesgo superior requiere plan preventivo y de contingencia). El perfil inicial consta de **7 riesgos** gestionados como Issues (`#109`–`#115`) en la vista **Registro de Riesgos**:

| ID | Riesgo | Fase | Prob. × Impacto | Estrategia | Responsable | VME (COP) |
|---|---|---|---|---|---|---|
| `RSG-01` | Picos de concurrencia en inscripciones degradan respuesta y tasa de éxito | Inc. 1 | Media (30 %) × Medio (4 d) | Mitigar | `juasanchezme` | $2 803 635 |
| `RSG-02` | Fallos de red en recintos y desincronización del padrón local QR | Inc. 3 | Alta (40 %) × Alto (5 d) | Mitigar | `Jchamorrob` | $4 672 725 |
| `RSG-03` | Banners de patrocinadores sobrecargan vistas del evento | Inc. 4 | Media (20 %) × Bajo (2 d) | Mitigar | `Jchamorrob` | $934 545 |
| `RSG-04` | Fallas o cambios en servicios externos (pagos, MFA, notificaciones, mapas) | Inc. 1 | Alta (35 %) × Medio (4 d) | Mitigar / Transferir licencias | `Manuelmera` | $3 270 907 |
| `RSG-05` | Subestimación del esfuerzo de 11 módulos y 52 RF | Todo | Media (30 %) × Alto (6 d) | Mitigar | `JU4NESZz` | $4 205 452 |
| `RSG-06` | Vulnerabilidades que expongan datos sensibles o credenciales | Inc. 4 | Baja (15 %) × Alto (5 d) | Mitigar | `Manuelmera` | $1 752 272 |
| `RSG-07` | Pérdida de integridad o trazabilidad de artefactos | Todo | Baja (10 %) × Bajo (1 d) | Aceptar | `jjuanr` | $233 636 |
| **Total** | **Reserva de contingencia consolidada** | | | | | **$17 873 172** |

Durante la ejecución, el perfil se reevalúa obligatoriamente al cierre de cada incremento (`H1` a `H5`) para verificar disparadores, eficacia de mitigaciones y riesgos emergentes (`6.3.4.3 e)`, `RSKM SP 3.2`).

- *Detalle de referencia:* [[05a-Intro-Gestion-Riesgos]], Issues `[RSG-01]` a `[RSG-07]` y [[06b-Presupuesto-Curva-S]].

### 8.4 Gestión de la configuración *(Configuration management)*

Implementada a través del proceso de apoyo homónimo (`6.3.5` y práctica `GP 2.6`) sobre **Git y GitHub**:
- **Elementos de configuración (CI):** código fuente React/backend, migraciones PostgreSQL, contratos de interfaz, ADR, páginas de la Wiki, hoja de cálculo del Paso 6, workflows de GitHub Actions e Issues de requisitos, riesgos y actividades.
- **Líneas base:** línea base de requisitos y arquitectura (`H1`), *builds* integradas candidatas de cierre de cada incremento (`H2`–`H5`, [[07d-Proceso-Integracion]]) y versión productiva (`H6`, `v1.0.0`).
- **Control de cambios y liberaciones:** desarrollo en ramas por módulo, rama principal protegida, fusión exclusiva mediante Pull Request aprobado por un revisor distinto al autor, e historial inmutable de commits en código y Wiki.

> **Brecha declarada:** No se instituye un Comité de Control de Cambios (CCB) formal externo ni auditorías físicas/funcionales de configuración (PCA/FCA) independientes, ni un sistema automatizado de gestión de licencias (ISO 19770); el control es ejercido por el equipo mediante Pull Requests y revisión cruzada.

### 8.5 Gestión de la información *(Information management)*

#### 8.5.1 Documentación *(Documentation)*

El proceso de Gestión de la Información (`6.3.6`) centraliza toda la documentación no entregable y entregable en GitHub Wiki, estructurada por pasos en la barra lateral (`_Sidebar.md`) y catalogada en el **Índice de entregables** de [[04b-Declaracion-Alcance]]. Cada artefacto sigue plantillas estandarizadas (formularios YAML de Issues para módulos, RF, RNF, riesgos y actividades; moldes de caracterización en la Wiki) y pasa por revisión cruzada antes de pasar a línea base. Los datos sensibles de pruebas en *staging* se manejan anonimizados.

#### 8.5.2 Comunicación y publicidad *(Communication and publicity)*

La comunicación interna se articula mediante comentarios en Issues, revisiones en Pull Requests, actas en la Wiki y reuniones de cierre de incremento; la comunicación externa con el adquirente se canaliza a través de reportes de estado por hito (`1.1.4`) y las sesiones de revisión/sustentación. El glosario de términos y siglas se consolida en la Cláusula 3 de este PMP.

> **Brecha declarada:** Las actividades de publicidad, mercadeo y difusión comercial del producto están explícitamente excluidas del alcance del proyecto (`04b`), siendo responsabilidad exclusiva del adquirente. Tampoco existe un protocolo formal de escalamiento a niveles directivos externos fuera del comité evaluador.

### 8.6 Aseguramiento de la calidad *(Quality assurance)*

El aseguramiento de la calidad (`6.3.8`) garantiza la adherencia tanto a los procesos adaptados de ISO 12207/CMMI como a los 17 RNF del producto. Se articula directamente con Verificación y Validación (8.9), Revisiones (8.8) y Gestión de la Configuración (8.4), y se operativiza mediante la evaluación objetiva de la arquitectura (`GP 2.9` en `07c`), las revisiones entre pares con lista OWASP (`VER SG 2` en `07e`) y el seguimiento a no conformidades en Issues (como la detección de la ausencia de umbral en `RNF-15`).

> **Brecha declarada (Entrega 1 → Entrega 2):** La estrategia de aseguramiento de calidad de producto basada en la serie **ISO/IEC 25000** y el plan formal de auditorías de aseguramiento independiente se completarán en la **Entrega 2** y se incorporarán en la versión `v2.0` de este PMP.

### 8.7 Medición *(Measurement)*

> **Brecha declarada (Entrega 1 → cubierta en Entrega 2).** En la Entrega 1 solo se dispone de los umbrales de aceptación definidos en los 17 RNF y de la comparación semanal de avance contra la Curva S y los Milestones. El **Plan de Medición** formal (definición operativa, escalas, metas, umbrales de alerta y recolección de medidas de calidad de producto bajo **ISO/IEC 25023**, calidad en uso bajo **ISO/IEC 25022** y KPIs de procesos críticos bajo **GQM**) constituye el núcleo de la **Entrega 2**, tras la cual esta subsección será desarrollada en la versión `v2.0`.

### 8.8 Revisiones y auditorías *(Reviews and audits)*

El proyecto programa cuatro tipos de revisiones:
1. **Revisiones conjuntas adquirente–consultora:** al cierre de cada hito (`H1` a `H6`), para aprobar la arquitectura, validar cada incremento y formalizar la entrega final.
2. **Revisiones de progreso de gestión:** seguimiento semanal liderado por el Director frente al Roadmap, la Curva S y el Registro de Riesgos.
3. **Revisiones entre pares de desarrollo:** revisión obligatoria de código en cada Pull Request antes de la fusión (`VER SG 2`).
4. **Revisión cruzada documental:** verificación integral entre integrantes previa a la consolidación del PMP y el Contrato (evidenciada en el historial de commits y comentarios en Issues).

> **Brecha declarada:** No se contemplan auditorías externas independientes de aseguramiento de calidad ni aprobaciones de entes regulatorios gubernamentales (el cumplimiento legal de protección de datos se cubre a nivel de diseño técnico y cláusulas contractuales en `08b`).

### 8.9 Verificación y validación *(Verification and validation)*

El proceso de Verificación y Validación (`6.4.9` y `6.4.11`) se planifica en la Fase 0 (`ACT-06`: plan y casos de prueba) y se ejecuta al cierre de cada incremento (`ACT-09`, `ACT-13`, `ACT-17`, `ACT-21`) antes de avanzar de hito:
- **Verificación ("construir el producto correctamente"):** pruebas unitarias por módulo con evidencia adjunta en cada PR (`6.4.7.3 b) 6)`), revisiones entre pares, pruebas de integración de interfaces y contratos en *staging* (`6.4.8.3 b) 3)`), pruebas automatizadas RBAC/OWASP, pruebas de carga y escalabilidad (`RNF-01`, `02`, `06`, `13`) y auditoría WCAG 2.1 AA (`RNF-05`).
- **Validación ("construir el producto correcto"):** demostraciones de incremento frente a criterios de aceptación de los 52 RF, pruebas de campo de escaneo QR en modo avión con dispositivos Android/iPhone (`ACT-17`, `RNF-14`–`17`) y evaluación de usabilidad SUS con 15 usuarios representativos (`ACT-21`, `RNF-04`).

> **Brecha declarada:** No existe una unidad organizacional de V&V independiente fuera de la consultora; la independencia se garantiza internamente asignando las pruebas de validación y aceptación al rol de Responsable de calidad (`Jchamorrob`), distinto de los desarrolladores del código evaluado.

---

## 9. Planes adicionales *(Additional plans)*

Para satisfacer las obligaciones contractuales y de calidad del proyecto, este PMP se complementa con dos instrumentos externos referenciados:
1. **Contrato de desarrollo del prototipo EventMaster ([[08b-Contrato]]):** formaliza las obligaciones legales, alcance, hitos de pago, entregas de credenciales por el cliente (`RSG-04`), cláusulas de control de cambios (`RSG-05`), propiedad intelectual, confidencialidad y penalizaciones.
2. **Plan de Calidad y Mejora Continua (Entrega 2):** páginas `E2-01a` a `E2-05a` y vista **Plan de Medición** en GitHub Projects, actualmente en preparación para la segunda fase del proyecto.

> **Brecha declarada:** No se generan un Plan de Gestión de Ingeniería de Sistemas (SEMP), un Plan de Desarrollo de Software (SDP) independiente ni planes de conversión de datos heredados, mantenimiento post-lanzamiento o retiro, dado que EventMaster es un desarrollo *greenfield* de prototipo a 6 meses cuya información técnica de diseño y construcción ya queda consolidada en este PMP y en las páginas de caracterización del Paso 7.

---

## Anexos *(Annexes)*

### Anexo A — Matriz consolidada de brechas y adaptaciones frente a ISO/IEC/IEEE 16326:2009

| Cláusula 16326 | Estado | Brecha o adaptación declarada | Justificación / Dónde se cubre |
|---|---|---|---|
| **4.2** Process improvement plan | Brecha declarada | Sin plan formal de mejora continua en `v1.0` | Alcance de **Entrega 2** (PDCA y prácticas de mejora continua, `v2.0`) |
| **4.3** Infrastructure plan | Parcial | Sin instalaciones físicas ni seguridad física/administrativa | Equipo académico remoto; gastos generales cubren equipos personales |
| **4.5** Product acceptance plan | Parcial | Sin cliente real en sitio; `RNF-15` sin meta numérica original | Simulado por docente; meta de `RNF-15` y reglas formales en [[08b-Contrato]] |
| **4.6.1** External interfaces | Parcial | Sin estructura corporativa superior ni subcontratistas | Consultora autónoma de 5 personas |
| **5.1.2–5.1.4** Staffing, Acquisition & Training | Parcial | Sin reclutamiento externo, liberación física ni formación gerencial | Equipo fijo de 5; capacitación acotada a seguridad (`GP 2.5`) |
| **5.2.5** Procurement plan | Parcial | Sin pliegos ni contratos complejos con subproveedores | Compras directas; licencias productivas a cargo del cliente |
| **6.3–6.4** Schedule & Budget control | Parcial | Sin índices EVM (SPI/CPI) con datos reales | Fase de licitación sin ejecución activa; línea base Curva S lista |
| **6.6** Subcontractor management | No aplica | Ausencia total de subcontratistas | 100 % desarrollo propio; terceros son APIs comerciales (`RSG-04`) |
| **6.7** Project closeout plan | Parcial | Sin reasignación de personal ni *post-mortem* corporativo | Contexto académico; cierre técnico-contractual cubierto en `H6` |
| **7** Product delivery | Parcial | Sin manuales de mantenimiento de largo plazo | Mantenimiento y operación excluidos del alcance (`04b`) |
| **8.1–8.2** Supervision & Decision mgmt | Parcial | Sin políticas RR. HH. ni *trade studies* ponderados globales | Escala de 5 personas; decisiones críticas trazadas en ADR y Pareto |
| **8.4** Configuration management | Parcial | Sin CCB externo formal ni PCA/FCA independientes | Control ágil por ramas protegidas, PRs y líneas base en GitHub |
| **8.5.2** Communication & publicity | Parcial | Sin plan de marketing/publicidad | Publicidad excluida explícitamente del alcance (`04b`) |
| **8.6–8.7** QA & Measurement | Brecha declarada | Sin Plan de Medición ISO 25023/25022 ni KPIs GQM en `v1.0` | Alcance de **Entrega 2** (se integra en `v2.0`) |
| **8.8–8.9** Reviews, Audits & V&V | Parcial | Sin auditores externos, entes regulatorios ni unidad V&V externa | Revisión cruzada interna y rol QA con independencia funcional |
| **9** Additional plans | Parcial | Sin SEMP, SDP independiente ni plan de mantenimiento/retiro | Sistema *greenfield* prototipo; complementado por [[08b-Contrato]] y Entrega 2 |

### Anexo B — Artefactos técnicos y de gestión de soporte en el repositorio

- **Especificación completa de requisitos:** [[01-Extension-Modelo-Verbal]], [[02b-Actores]] a [[02e-Requisitos-Interfaz]], Issues `[MOD-00]`–`[MOD-11]`, 52 `[RF-XX]` y 17 `[RNF-XX]`.
- **Procesos, alcance y ciclo de vida:** [[03a-Mapa-Procesos-Caracterizacion]], `docs/mapa-procesos.md`, [[04b-Declaracion-Alcance]] y [[04c-Modelo-Ciclo-Vida]].
- **Riesgos, estimación, cronograma y presupuesto:** [[05a-Intro-Gestion-Riesgos]], Issues `[RSG-01]`–`[RSG-07]`, [[06a-Intro-Estimacion]] (con libro `.xlsx`), [[06b-Presupuesto-Curva-S]] e Issues `[ACT-01]`–`[ACT-27]`.
- **Aplicación normativa (Pareto y tailoring):** [[07a-Aplicacion-Normativa]] y [[07c-Proceso-Arquitectura-Diseno]] a [[07e-Proceso-Implementacion]].
- **Marco contractual:** [[08b-Contrato]].

---

## Índice *(Index)*

- **Aceptación del producto:** 1.1.1, 4.5, 7
- **ADR (Decisiones de arquitectura):** 3, 4.4, 8.2
- **Alcance y exclusiones:** 1.1.1, 1.1.2, 6.2
- **Arquitectura y Diseño (Proceso crítico):** 4.1, 4.6.3, 8.2
- **Brechas normativas:** Prefacio, 2, 4.2, 6.6, 8.7, Anexo A
- **Capacitación (seguridad / GP 2.5):** 5.1.4
- **Ciclo de vida (iterativo e incremental):** 4.1, 5.2.1
- **Configuración (GitHub / líneas base):** 1.2, 8.4
- **Contrato y pagos:** 1.1.4, 9
- **Cronograma (PERT / CPM / Ruta crítica / Hitos):** 1.1.4, 5.2.2, 6.3
- **Curva S y Presupuesto:** 1.1.4, 5.2.4, 6.4
- **EDT / WBS y Entregables:** 1.1.3, 5.2.1
- **Estimación (FPA y Planning Poker):** 5.1.1
- **Extensiones del equipo (Patrocinadores y QR offline):** 1.1.1, 4.5, 8.3
- **Implementación e Integración (Procesos críticos):** 4.1, 4.4, 5.1.4, 6.5
- **Infraestructura y adquisiciones:** 4.3, 5.1.3, 5.2.5
- **Medición y Entrega 2:** Historial de cambios, 1.2, 4.2, 8.6, 8.7
- **Organización y matriz RACI:** 4.6
- **Requisitos (52 RF, 17 RNF, 15 RI):** 1.1.1, 4.5, 6.1
- **Riesgos (`RSG-01`–`RSG-07`) y reservas:** 1.1.4, 5.2.4, 8.3
- **Transición y entrega:** 7
- **Verificación y validación (V&V):** 4.5, 8.8, 8.9