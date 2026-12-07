# Paso 4.1-4.2 — Declaración de Alcance, EDT y Entregables

## 1. Objetivos del proyecto

| Objetivo | Descripción | Necesidad de negocio |
| -------- | ----------- | -------------------- |
| **OBJ-01 (general)** | Entregar, en un periodo estimado de seis meses, un prototipo funcional, probado y listo para su lanzamiento al mercado, que centralice en una sola plataforma el ciclo de vida de un evento: planificación, registro, proveedores, agenda, presupuesto y evaluación. | NEG-01, NEG-02, NEG-05 |
| OBJ-02 | Implementar los módulos funcionales `MOD-01` a `MOD-11`, incluidas las dos extensiones del equipo (patrocinadores y acreditación QR), con sus requisitos funcionales trazables en Issues. | NEG-01, NEG-08, NEG-09 |
| OBJ-03 | Cumplir los 17 requisitos no funcionales: carga ≤ 3 s (`RNF-01`), respuesta ≤ 500 ms en interacciones críticas (`RNF-02`), disponibilidad 99.9 % (`RNF-03`), SUS ≥ 80 (`RNF-04`), accesibilidad WCAG 2.1 AA (`RNF-05`), escalabilidad a 1 000 usuarios concurrentes (`RNF-06`), compatibilidad móvil desde 360 px y navegadores (`RNF-07`), autenticación multifactor y cifrado (`RNF-08`, `RNF-09`, `RNF-17`), éxito ≥ 95 % (`RNF-10`), MTTR < 24 h (`RNF-11`), MTBF ≥ 1 000 h (`RNF-12`), carga diferida de banners ≤ 400 ms (`RNF-13`) y validación QR < 300 ms sin conexión y sin duplicados (`RNF-14`, `RNF-15`, `RNF-16`). | NEG-04, NEG-08, NEG-09 |
| OBJ-04 | Desarrollar el producto de forma iterativa e incremental, con revisión y retroalimentación al cierre de cada incremento (ver [[04c-Modelo-Ciclo-Vida]]). | NEG-07 |
| OBJ-05 | Dejar la plataforma desplegada, con monitoreo y canales de retroalimentación de usuarios, para habilitar su adopción rápida tras el lanzamiento. | NEG-06 |
| OBJ-06 | Gestionar el proyecto con trazabilidad completa en GitHub (wiki, Issues, Project y Actions), PMP según ISO/IEC/IEEE 16326:2009 y procesos tomados de ISO/IEC/IEEE 12207:2017 y CMMI. | — |

## 2. Restricciones del proyecto

| Tipo | Restricción |
| ---- | ----------- |
| Tiempo | Periodo estimado de seis meses (≈ 26 semanas), que incluye la fase inicial de investigación y diseño, el desarrollo por incrementos y las pruebas previas al lanzamiento. |
| Tecnológica | Frontend en un framework web moderno (React) y base de datos PostgreSQL. API REST en JSON sobre HTTPS _(supuesto del equipo, RI-05)_. |
| Tecnológica | Compatibilidad con dispositivos móviles y distintos navegadores. Lectura de QR desde la cámara del móvil, con modo sin conexión y almacenamiento local cifrado. |
| Tecnológica | Dependencia de servicios externos _(supuestos)_: pasarela de pagos, notificaciones (correo/SMS/push), mapas y proveedor de autenticación multifactor (RI-06 a RI-09). |
| Recursos humanos | Equipo de 5 integrantes; cada uno lidera y debe poder defender un ejercicio de _tailoring_. Ningún artefacto es propiedad de una sola persona (revisión cruzada). |
| Gestión | El proyecto se gestiona con las herramientas de GitHub (wiki, Issues, Project, Actions). El PMP sigue la ISO/IEC/IEEE 16326:2009 y el modelo de ciclo de vida es iterativo e incremental. |
| Calidad | Umbrales de los requisitos no funcionales del enunciado y de las extensiones: 500 ms (`RNF-02`), 400 ms en banners de patrocinadores (`RNF-13`), 300 ms en validación QR (`RNF-14`), 3 s de carga (`RNF-01`), 99.9 % de disponibilidad (`RNF-03`). |
| Alcance de entrega | El resultado es un **prototipo funcional**, no un producto con soporte de largo plazo. |
| Presupuesto | El enunciado no fija un monto; se define en el Paso 6 (presupuesto con reservas y curva S). |

## 3. Qué entra en el alcance

**Fase de investigación y diseño inicial**
- Definición de requisitos: actores, necesidades, requisitos funcionales y no funcionales, y de interfaz.
- Arquitectura y diseño: arquitectura frontend–backend, modelo de datos en PostgreSQL, esquema offline cifrado, especificación de la API y prototipos de interfaz accesibles.

**Producto (prototipo funcional), por módulo**
- `MOD-00` Transversal: requisitos globales del sistema (rendimiento, seguridad, accesibilidad, disponibilidad, compatibilidad).
- `MOD-01` Gestionar usuarios y perfiles, incluida la autenticación multifactor.
- `MOD-02` Gestionar eventos (fecha, lugar, configuración).
- `MOD-03` Gestionar registro de asistentes e invitaciones.
- `MOD-04` Gestionar proveedores.
- `MOD-05` Planificar agenda y horarios.
- `MOD-06` Gestionar presupuesto.
- `MOD-07` Notificaciones.
- `MOD-08` Retroalimentación y satisfacción (encuesta post-evento).
- `MOD-09` Administración y reportes (panel de control, usuarios, informes).
- `MOD-10` Patrocinadores y visibilidad de marca _(extensión del equipo)_.
- `MOD-11` Acreditación digital y control de acceso en sitio por QR, con modo offline _(extensión del equipo)_.

**Integraciones:** pasarela de pagos, notificaciones, mapas, autenticación multifactor y cámara del dispositivo móvil, probadas contra entornos de prueba (_sandbox_) de los servicios.

**Calidad y entrega**
- Pruebas por incremento: unitarias, de integración, funcionales, de carga y rendimiento, de seguridad, de usabilidad (SUS) y de accesibilidad.
- Despliegue del prototipo en un entorno productivo con alta disponibilidad y monitoreo de incidencias.
- Documentación de usuario, acta de entrega y canales de retroalimentación de usuarios.

**Gestión:** PMP, registro de riesgos, estimación, cronograma, presupuesto, caracterización de procesos y contrato.

## 4. Qué NO entra en el alcance

- **Operación, mantenimiento a largo plazo y retiro** del sistema después de la entrega (coherente con los procesos excluidos en [[03a-Mapa-Procesos-Caracterizacion]]), así como el soporte post-garantía.
- **Evolución posterior al lanzamiento:** nuevas funcionalidades derivadas de la retroalimentación de usuarios reales tras la Transición. El modelo las contempla, pero no forman parte de este contrato.
- **Cumplimiento de la meta de adopción rápida** en los primeros seis meses posteriores al lanzamiento: depende de la estrategia comercial del cliente y no tiene meta numérica en el enunciado.
- **Marketing, ventas y campañas de captación** de organizadores o asistentes.
- **Desarrollo propio** de la pasarela de pagos, del servicio de notificaciones, de mapas o de autenticación multifactor: se integran servicios existentes. _(Las licencias, tarifas y cuentas de terceros en producción quedan a cargo del cliente.)_
- **Aplicaciones móviles nativas** publicadas en tiendas: el acceso móvil, incluido el escaneo QR, se hace desde la web adaptable.
- **Hardware:** lectores de QR dedicados, impresión de credenciales físicas o dispositivos para el personal logístico.
- **Internacionalización** a varios idiomas y **analítica avanzada o predictiva** más allá de los informes definidos. _(Decisión del equipo.)_

> Los criterios de aceptación y las exclusiones no se redactan como
> secciones separadas: quedan cubiertos implícitamente por los
> requisitos no funcionales y por lo declarado aquí como fuera de alcance.

## 5. EDT / WBS

La EDT está organizada por el **ciclo de vida seleccionado** ([[04c-Modelo-Ciclo-Vida]]): gestión del proyecto, Fase 0, cuatro incrementos y Transición. Los nodos de nivel 3 son entregables concretos (ver diccionario) y los hitos H1 a H6 son la base de los Milestones del Paso 6.

![Diagrama EDT/WBS del proyecto EventMaster](image.png)

_Figura 1. EDT/WBS: gestión del proyecto, Fase 0, cuatro incrementos y Transición. Los rombos amarillos (H1 a H6) son los hitos que se convertirán en Milestones en el Paso 6._

Archivo editable de la figura: (se abre en <https://drive.google.com/file/d/1R2cl57PQlRV6g8fh8jEEKkAct9HAY2a1/view?usp=sharing>).

### Diccionario de la EDT (entregables)

Los nodos de nivel 3 son **entregables**, no actividades. Cada uno indica el proceso del mapa del Paso 3 que lo produce; las actividades para obtenerlos se detallan en el cronograma del Paso 6.

| Código | Entregable | Proceso del Paso 3 que lo produce |
|---|---|---|
| 1.1.1 | PMP, declaración de alcance, EDT, modelo de ciclo de vida y contrato | Planificación del Proyecto |
| 1.1.2 | Registro de riesgos: introducción con _tailoring_ e issues `[RSG-XX]` | Gestión de Riesgos |
| 1.1.3 | Estimación (FPA y Planning Poker), cronograma (PERT, ruta crítica, Gantt en Roadmap), presupuesto y curva S | Planificación del Proyecto |
| 1.1.4 | Reportes de estado por incremento y solicitudes de cambio resueltas | Evaluación y Control del Proyecto |
| 1.1.5 | Repositorio y wiki versionados, índice de entregables y líneas base etiquetadas | Gestión de la Configuración y Gestión de la Información |
| 1.1.6 | Registros de revisión cruzada y lista de no conformidades | Aseguramiento de la Calidad |
| 1.2.1 | Línea base de requisitos: actores, necesidades, interfaces, y módulos, RF y RNF en Issues | Definición de Requisitos |
| 1.2.2 | Vistas de arquitectura, modelo entidad-relación (PostgreSQL), especificación de endpoints y prototipos UI/UX | Arquitectura y Diseño |
| 1.2.3 | Plan y casos de prueba, criterios de aceptación por incremento (se elabora aquí como insumo de la verificación) | Arquitectura y Diseño / Verificación y Validación |
| 1.3.1 · 1.4.1 · 1.5.1 · 1.6.1 | Módulos del incremento construidos: componentes funcionales, migraciones y pruebas unitarias | Implementación |
| 1.3.2 · 1.4.2 · 1.5.2 · 1.6.2 | Incremento integrado en staging, con pruebas de integración y de regresión (en el incremento 4, el sistema completo) | Integración |
| 1.3.3 · 1.4.3 · 1.5.3 · 1.6.3 | Reporte de pruebas, defectos corregidos y acta de validación (en el incremento 4, incluye pruebas de carga y de RNF) | Verificación y Validación |
| 1.3.4 · 1.4.4 · 1.5.4 · 1.6.4 | Acta de revisión del incremento, backlog repriorizado y solicitudes de cambio | Revisión del incremento (con Evaluación y Control) |
| 1.7.1 | Entorno de producción con alta disponibilidad | Transición |
| 1.7.2 | Aplicación y base de datos desplegadas | Transición |
| 1.7.3 | Guías de usuario y acta de entrega al cliente | Transición |
| 1.7.4 | Monitoreo de incidencias (MTTR < 24 h) y canales de retroalimentación activos | Transición |

### Hitos (base de los Milestones del Paso 6)

| Hito | Descripción | Semana de referencia |
|---|---|---|
| H1 | Línea base de requisitos y arquitectura aprobada | 4 |
| H2 | Incremento 1 validado: núcleo y registro | 10 |
| H3 | Incremento 2 validado: logística y planificación | 15 |
| H4 | Incremento 3 validado: acreditación QR y evaluación | 20 |
| H5 | Incremento 4 validado: sistema completo | 24 |
| H6 | Prototipo desplegado y entregado | 26 |

## 6. Índice de entregables del proyecto

A continuación se enumeran todos los artefactos que componen este proyecto, dónde viven y qué contienen, a modo de índice rápido de todo el repositorio.

| Artefacto                                         | Ubicación                                                                                          | Contenido, según la rúbrica                                                                                                                                                                                                                |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Extensión del modelo verbal                       | Wiki: `01-Extension-Modelo-Verbal`                                                                 | Funcionalidad adicional no contemplada explícitamente en el enunciado, junto con el requisito de calidad asociado, señaladas como decisión del equipo.                                                                                     |
| Tailoring de requisitos (referencia)              | Wiki: `02a-Tailoring-Normativo-Requisitos`                                                         | Ejemplo resuelto de _tailoring_ de ISO/IEC/IEEE 12207 y CMMI, articulado con BABOK v3, para el proceso de requisitos. Material de referencia, no es un entregable evaluable por sí mismo.                                                  |
| Actores                                           | Wiki: `02b-Actores`                                                                                | Actores y roles mencionados o inferibles del modelo verbal y de su extensión.                                                                                                                                                              |
| Necesidades del negocio                           | Wiki: `02c-Necesidades-Negocio`                                                                    | El porqué de alto nivel del proyecto: qué problema de negocio resuelve.                                                                                                                                                                    |
| Necesidades de los interesados                    | Wiki: `02d-Necesidades-Interesados`                                                                | Necesidades derivadas de los actores y de las necesidades de negocio: qué requiere cada actor para que la necesidad de negocio se satisfaga.                                                                                               |
| Requisitos de interfaz                            | Wiki: `02e-Requisitos-Interfaz`                                                                    | Interacciones con otros sistemas o servicios mencionados o inferidos (APIs, pasarelas de pago, notificaciones, etc.).                                                                                                                      |
| Requisitos funcionales/no funcionales             | Issues: módulos (`tipo:modulo`, issues padre) y requisitos (`tipo:funcional` / `tipo:no-funcional`, sub-issues) + Project, vista **Registro de Requisitos** | Requisitos de solución: funcionales, agrupados por módulo del sistema, y no funcionales.                                                                                                                                                   |
| Mapa de procesos (completo)                       | Wiki: `03a-Mapa-Procesos-Caracterizacion`                                                           | Selección justificada de los procesos del ciclo de vida (estratégicos, de apoyo y clave), con su desglose de Entradas, Actividades, Salidas y Recursos, y el diagrama del mapa de procesos resultante.                                     |
| Mapa de procesos (clave, generado)                | `docs/mapa-procesos.md`                                                                            | Representación interactiva, generada por el workflow de GitHub Actions, de las Entradas, Actividades, Salidas y Recursos de los procesos clave seleccionados.                                                                              |
| Tailoring de planificación (referencia)           | Wiki: `04a-Tailoring-Normativo-Planificacion-Proyecto`                                             | Ejemplo resuelto de _tailoring_ de ISO/IEC/IEEE 12207 y CMMI para el proceso de planificación del proyecto. Material de referencia, no es un entregable evaluable por sí mismo.                                                            |
| Alcance, EDT y entregables                        | Wiki: `04b-Declaracion-Alcance`                                                                    | Objetivos, restricciones, declaración de alcance (qué entra y qué no entra en el proyecto) y Estructura de Desglose del Trabajo (EDT/WBS), con su diagrama correspondiente.                                                                |
| Modelo de ciclo de vida                           | Wiki: `04c-Modelo-Ciclo-Vida`                                                                      | Definición formal y justificada del modelo de ciclo de vida del proyecto, a partir del mapa de procesos del Paso 3, con su representación gráfica.                                                                                         |
| Introducción a gestión de riesgos                 | Wiki: `05a-Intro-Gestion-Riesgos`                                                                   | _Tailoring_ de ISO/IEC/IEEE 12207 y CMMI aplicado a la gestión de riesgos, con cita textual de las cláusulas seleccionadas, e introducción de cómo el equipo la abordará.                                                                  |
| Registro de riesgos                               | Issues (label `riesgo`) + Project, vista **Registro de Riesgos**                                   | Riesgos identificados, documentados con causa, efecto, responsable, análisis cualitativo (probabilidad × impacto) y plan de acción, consolidados como línea base de riesgos del proyecto.                                                  |
| Introducción a estimación + FPA/Planning Poker    | Wiki: `06a-Intro-Estimacion`                                                                        | _Tailoring_ de ISO/IEC/IEEE 12207 y CMMI aplicado a la estimación, el cronograma y el presupuesto, con cita textual de las cláusulas seleccionadas; estimación de esfuerzos mediante Análisis de Puntos de Función (FPA) y Planning Poker. |
| Cronograma, PERT y ruta crítica                   | Issues (label `actividad`) + Project, vista **Roadmap**                                            | Cronograma por hitos y actividades, con estimación PERT (optimista, más probable, pesimista), análisis de ruta crítica y diagrama de Gantt.                                                                                                |
| Presupuesto y curva S                             | Wiki: `06b-Presupuesto-Curva-S`                                                                     | Presupuesto con reservas de contingencia y de gestión, integrado en una tabla o gráfico de curva S.                                                                                                                                        |
| Aplicación normativa (identificación y selección) | Wiki: `07a-Aplicacion-Normativa`                                                                   | Identificación de los procesos involucrados en la gestión de calidad, riesgos y ruta crítica, y selección justificada de un mínimo de tres procesos críticos, siguiendo el principio de Pareto.                                            |
| Caracterización de procesos (una por proceso)     | Wiki: [[07b-Molde-Caracterizacion-Proceso]] (molde, no se modifica), [[07c-Proceso-Arquitectura-Diseno]], [[07d-Proceso-Integracion]] y [[07e-Proceso-Implementacion]]                 | Caracterización de cada proceso seleccionado según ISO/IEC/IEEE 12207 y CMMI, con cita textual de cada cláusula, y narrativa de implementación que integra explícitamente todos los elementos seleccionados.                               |
| PMP                                               | Wiki: `08a-PMP`                                                                                    | Estructura del Plan de Gestión del Proyecto según la ISO 16326:2009, con la cobertura explícita de cada sección de la norma a partir de lo desarrollado en los Pasos 1 a 7.                                                                |
| Contrato                                          | Wiki: `08b-Contrato`                                                                               | Contrato del proyecto, según la forma y estructura explicada en clase.                                                                                                                                                                     |

> **Nota:** cualquier página de wiki nueva que se genere durante el proyecto (por ejemplo, al duplicar el molde de caracterización del Paso 7 para procesos adicionales) debe añadirse **tanto a este índice como a la barra de navegación** (`_Sidebar.md`). Un artefacto que no aparece en ninguno de los dos lugares se considera, a efectos prácticos, inexistente para quien lo califica.
