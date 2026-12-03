# Paso 3 — Mapa de Procesos y Modelo de Ciclo de Vida

## 1. Qué se hace aquí y qué se hace en GitHub Actions

Esta página es el lugar donde se caracteriza el **mapa de procesos completo** del proyecto: procesos **estratégicos**, **de apoyo** y **clave/misionales**.

El workflow de GitHub Actions (`.github/workflows/mapa-procesos-*.yml`), que genera `docs/mapa-procesos.md`, **solo representa los procesos clave/misionales** — es decir, los procesos técnicos del ciclo de vida del software (p. ej. Requisitos, Diseño, Implementación, Testing). Los procesos estratégicos y de apoyo **no se representan ahí**: se caracterizan únicamente en esta página.

En resumen:

| Tipo de proceso | Dónde se caracteriza |
|---|---|
| Estratégico | Solo aquí |
| De apoyo | Solo aquí |
| Clave / misional | Aquí **y** en `docs/mapa-procesos.md` (vía el workflow de Actions) |

## 2. Selección y tailoring de procesos

Para responder a las restricciones de EventMaster —plazo de seis meses, entrega de un prototipo funcional probado y lanzado al mercado, arquitectura web (React y PostgreSQL) y requisitos críticos de desempeño, seguridad y operación *offline*—, el equipo realizó un ejercicio de *tailoring* sobre la ISO/IEC/IEEE 12207:2017 seleccionando **12 procesos** agrupados en tres niveles:

- **Procesos estratégicos (3):** Planificación del Proyecto, Evaluación y Control del Proyecto, y Gestión de Riesgos. Garantizan el cumplimiento del plazo de seis meses, el presupuesto y la mitigación de riesgos técnicos (como concurrencia en registros o sincronización *offline*).
- **Procesos de apoyo (3):** Gestión de la Configuración, Aseguramiento de la Calidad y Gestión de la Información. Soportan la trazabilidad en GitHub, el cumplimiento de los RNF (SUS ≥ 80, WCAG 2.1, tiempos de respuesta) y la documentación del PMP.
- **Procesos clave / misionales (6):** Definición de Requisitos, Arquitectura y Diseño, Implementación, Integración, Verificación y Validación, y Transición. Cubren el ciclo completo desde las necesidades del modelo verbal extendido hasta el despliegue del prototipo funcional.

**Procesos excluidos en el tailoring:** Se omiten procesos organizacionales de portafolio/recursos humanos a gran escala y procesos técnicos de etapa tardía como *Operación*, *Mantenimiento* a largo plazo y *Retiro (Disposal)*, ya que el alcance contractual actual cubre hasta el lanzamiento del prototipo funcional y su primera fase de adopción, sin incluir soporte post-garantía ni desmantelamiento del sistema.

---

## 3. Molde de caracterización (copiar y pegar por cada proceso)

Use este bloque una vez por cada proceso seleccionado, sin importar su tipo:

```
### Proceso: <Nombre del proceso>

- **Tipo:** Estratégico / De apoyo / Clave
- **Justificación de la selección:** <por qué se incluye este proceso en el tailoring del proyecto>
- **Entradas:** <...>
- **Actividades:** <...>
- **Salidas:** <...>
- **Recursos:** <...>
```

### 3.1 Procesos estratégicos

### Proceso: Planificación del Proyecto

- **Tipo:** Estratégico
- **Justificación de la selección:** Es indispensable para traducir el alcance de los 11 módulos funcionales y las restricciones de 6 meses en una EDT, un cronograma con ruta crítica y un presupuesto defendible ante el cliente en la licitación.
- **Entradas:** Modelo verbal extendido (`01-Extension-Modelo-Verbal`), línea base de requisitos (Paso 2), restricciones de tiempo (6 meses) y tecnológicas (React/PostgreSQL).
- **Actividades:** Definir alcance y exclusiones, construir la EDT/WBS, seleccionar el modelo de ciclo de vida, estimar esfuerzos (FPA y Planning Poker), definir cronograma (PERT/Gantt) y establecer presupuesto con reservas.
- **Salidas:** Declaración de alcance, EDT/WBS, modelo de ciclo de vida, cronograma en GitHub Projects (Roadmap), presupuesto con curva S y PMP consolidado.
- **Recursos:** Equipo de 5 integrantes, GitHub Wiki y Projects, hojas de cálculo de estimación, guía ISO/IEC/IEEE 16326:2009.

### Proceso: Evaluación y Control del Proyecto

- **Tipo:** Estratégico
- **Justificación de la selección:** Permite monitorear el avance de cada iteración ágil frente a los hitos del cronograma y tomar acciones correctivas tempranas ante desviaciones en esfuerzo, costo o alcance.
- **Entradas:** Plan de Gestión del Proyecto (PMP), cronograma (Roadmap), estado de Issues/Milestones y reportes de avance de cada iteración.
- **Actividades:** Medir el progreso frente a la línea base (alcance, tiempo y costo), revisar el cumplimiento de entregables por hito, gestionar solicitudes de cambio y reportar el estado a los interesados.
- **Salidas:** Reportes de estado de iteración, acciones correctivas/preventivas y solicitudes de cambio aprobadas o rechazadas.
- **Recursos:** GitHub Projects (vistas Roadmap y Registro de Requisitos), reuniones de seguimiento del equipo, métricas de avance.

### Proceso: Gestión de Riesgos

- **Tipo:** Estratégico
- **Justificación de la selección:** EventMaster presenta riesgos técnicos y operativos específicos del dominio —picos de concurrencia en registros, fallos de red en recintos durante el check-in QR, sobrecarga por banners de patrocinadores e integración con servicios externos (pagos, MFA, notificaciones)— que requieren identificación y mitigación continua.
- **Entradas:** Línea base de requisitos (RF/RNF), requisitos de interfaz (`02e-Requisitos-Interfaz`), declaración de alcance y lecciones aprendidas.
- **Actividades:** Identificar riesgos técnicos y de gestión, realizar análisis cualitativo (probabilidad × impacto), definir estrategias de respuesta (evitar, mitigar, transferir, aceptar) y monitorear disparadores.
- **Salidas:** Registro de Riesgos (`[RSG-XX]` en GitHub Issues/Project) y planes de contingencia actualizados.
- **Recursos:** Equipo de proyecto, GitHub Issues (label `riesgo`), matriz de probabilidad e impacto.

---

### 3.2 Procesos de apoyo

### Proceso: Gestión de la Configuración

- **Tipo:** De apoyo
- **Justificación de la selección:** Asegura la integridad y trazabilidad de todos los artefactos (código React/backend, esquemas PostgreSQL, documentación en Wiki e Issues), evitando conflictos entre los cinco integrantes y manteniendo líneas base auditables.
- **Entradas:** Código fuente, scripts de base de datos, páginas de la Wiki, Issues de requisitos y riesgos, y workflows de GitHub Actions.
- **Actividades:** Versionar código y documentación, gestionar ramas y Pull Requests, controlar líneas base (requisitos, alcance y versiones liberadas) y auditar el historial de cambios.
- **Salidas:** Repositorio versionado en GitHub, líneas base etiquetadas (releases) e historial auditable de commits y revisiones.
- **Recursos:** Git, GitHub (repositorio principal y `.wiki.git`), convenciones de commits y políticas de revisión cruzada.

### Proceso: Aseguramiento de la Calidad

- **Tipo:** De apoyo
- **Justificación de la selección:** Garantiza de forma objetiva que tanto los procesos del equipo como el producto cumplan los estándares normativos y los 17 RNF críticos (disponibilidad 99.9%, tiempos de respuesta ≤ 500 ms / ≤ 400 ms / < 300 ms, seguridad MFA/cifrado y usabilidad SUS ≥ 80).
- **Entradas:** Estándares del proyecto, requisitos no funcionales (`[RNF-01]` a `[RNF-17]`), artefactos generados en cada fase y reportes de pruebas.
- **Actividades:** Realizar revisiones cruzadas de documentos y código, verificar adherencia al flujo de trabajo y a los criterios de aceptación, y hacer seguimiento al cierre de no conformidades.
- **Salidas:** Registros de revisión cruzada, reportes de cumplimiento de calidad y lista de no conformidades resueltas.
- **Recursos:** Checklists de calidad, rúbrica/estándares (ISO 12207, CMMI, WCAG 2.1), herramientas de análisis estático y revisión en GitHub.

### Proceso: Gestión de la Información

- **Tipo:** De apoyo
- **Justificación de la selección:** Centraliza y estructura la información generada a lo largo de los 8 pasos (especificaciones, actas, diagramas, estimaciones y contrato) para que sea accesible, consistente y reutilizable por cualquier integrante durante la ejecución y sustentación.
- **Entradas:** Artefactos técnicos y de gestión generados por los procesos estratégicos, de apoyo y clave.
- **Actividades:** Estructurar la taxonomía documental en la Wiki y el repositorio, mantener actualizado el índice de entregables y la barra lateral (`_Sidebar.md`), y asegurar la consistencia entre documentos.
- **Salidas:** Base de conocimiento consolidada en GitHub Wiki, índice de entregables actualizado y documentación técnica sincronizada.
- **Recursos:** GitHub Wiki, Markdown, herramientas de diagramación libre.

---

### 3.3 Procesos clave / misionales

> Recuerde: estos procesos, además de caracterizarse aquí, deben quedar representados en `docs/mapa-procesos.md` mediante el workflow de GitHub Actions correspondiente (flujo único o paralelo, según el modelo de ciclo de vida) — ver el `README.md` del repositorio.

### Proceso: Definición de Requisitos

- **Tipo:** Clave
- **Justificación de la selección:** Traduce el modelo verbal de EventMaster y las extensiones del equipo (Patrocinadores y Check-in QR) en requisitos verificables, trazables y priorizados que alimentan cada iteración de diseño y desarrollo.
- **Entradas:** Modelo verbal original de EventMaster, extensión del modelo verbal (`01-Extension-Modelo-Verbal`), retroalimentación de interesados.
- **Actividades:** Identificar actores, definir necesidades de negocio e interesados, especificar requisitos funcionales (historias de usuario con criterios de aceptación), requisitos no funcionales con métricas y requisitos de interfaz.
- **Salidas:** Actores (`02b`), Necesidades (`02c`, `02d`), Interfaces (`02e`), y línea base de 11 módulos, RF y RNF en GitHub Issues (vista Registro de Requisitos).
- **Recursos:** Guía BABOK v3, GitHub Wiki e Issues, sesiones de análisis del equipo.

### Proceso: Arquitectura y Diseño

- **Tipo:** Clave
- **Justificación de la selección:** Define la estructura técnica necesaria para cumplir los atributos de calidad más exigentes del dominio: carga asíncrona de banners (≤ 400 ms), validación QR en < 300 ms con modo *offline* cifrado e idempotente, autenticación MFA y escalabilidad en picos de registro.
- **Entradas:** Línea base de requisitos funcionales y no funcionales, requisitos de interfaz (`02e-Requisitos-Interfaz`) y restricciones tecnológicas (React y PostgreSQL).
- **Actividades:** Diseñar la arquitectura frontend-backend (API REST sobre HTTPS), modelar la base de datos en PostgreSQL, definir el esquema de almacenamiento local cifrado y sincronización *offline*, y diseñar prototipos de interfaz accesibles (WCAG 2.1).
- **Salidas:** Vistas arquitectónicas, modelo entidad-relación de PostgreSQL, especificación de endpoints API y prototipos UI/UX.
- **Recursos:** Herramientas de modelado y prototipado, especificaciones de React y PostgreSQL, pautas WCAG 2.1.

### Proceso: Implementación

- **Tipo:** Clave
- **Justificación de la selección:** Materializa de forma iterativa e incremental los 11 módulos del sistema (gestión de eventos, registro, proveedores, agenda, presupuesto, notificaciones, encuestas, administración, patrocinadores y control de acceso QR).
- **Entradas:** Especificación de arquitectura y diseño, historias de usuario priorizadas por iteración y estándares de codificación.
- **Actividades:** Codificar interfaces en React, desarrollar lógica de negocio y APIs del backend, implementar persistencia en PostgreSQL, programar la carga diferida de banners y el módulo móvil de lectura QR *offline*, y ejecutar pruebas unitarias.
- **Salidas:** Componentes de software funcionales por módulo, migraciones de base de datos y resultados de pruebas unitarias.
- **Recursos:** Entorno de desarrollo (VS Code, Node.js, React, PostgreSQL), Git/GitHub, librerías de escaneo QR y cifrado.

### Proceso: Integración

- **Tipo:** Clave
- **Justificación de la selección:** EventMaster depende de la articulación fluida entre módulos internos (por ejemplo, que el check-in QR efectivo en `MOD-11` habilite la encuesta post-evento en `MOD-08`) y múltiples servicios externos (pasarela de pagos, notificaciones, mapas, MFA y cámara móvil).
- **Entradas:** Componentes de software implementados y probados unitariamente, especificación de interfaces externas (`02e-Requisitos-Interfaz`).
- **Actividades:** Ensamblar frontend React con el backend y PostgreSQL, conectar servicios externos (notificaciones, MFA, mapas y pagos), verificar la sincronización idempotente del padrón *offline* y ejecutar pruebas de integración.
- **Salidas:** Sistema EventMaster integrado en ambiente de pruebas y reporte de pruebas de integración.
- **Recursos:** Ambiente de integración/staging, APIs/sandboxes de servicios externos, herramientas de pruebas de API.

### Proceso: Verificación y Validación

- **Tipo:** Clave
- **Justificación de la selección:** Asegura que el producto construido funcione sin defectos críticos y satisfaga tanto las metas de calidad cuantitativas (RNF) como las expectativas de negocio de organizadores, asistentes, patrocinadores y personal logístico antes del lanzamiento.
- **Entradas:** Sistema integrado, criterios de aceptación de los 52 RF y umbrales de los 17 RNF (`[RNF-01]` a `[RNF-17]`).
- **Actividades:** Ejecutar pruebas funcionales de extremo a extremo, pruebas de carga y rendimiento (tiempos de respuesta y concurrencia), pruebas de seguridad (MFA y cifrado), validación de modo *offline* QR y pruebas de usabilidad (SUS ≥ 80) y accesibilidad (WCAG 2.1).
- **Salidas:** Reporte consolidado de pruebas, registro de defectos corregidos y acta de validación del prototipo funcional.
- **Recursos:** Plan y casos de prueba, herramientas de pruebas de rendimiento/carga, dispositivos móviles para pruebas de campo QR, encuestas SUS.

### Proceso: Transición

- **Tipo:** Clave
- **Justificación de la selección:** Cubre el despliegue controlado del prototipo funcional al entorno productivo al finalizar el plazo de seis meses, habilitando su adopción rápida en el mercado y la recolección de retroalimentación continua.
- **Entradas:** Prototipo funcional verificado y validado, manuales/guías de usuario y plan de despliegue.
- **Actividades:** Aprovisionar infraestructura productiva con alta disponibilidad (uptime ≥ 99.9%), desplegar aplicación y base de datos, configurar monitoreo de incidencias (MTTR < 24 h) y entregar la plataforma al cliente.
- **Salidas:** Plataforma EventMaster operando en producción, actas de entrega y canales activos de retroalimentación de usuarios.
- **Recursos:** Infraestructura cloud/hosting, scripts de despliegue, herramientas de monitoreo y alertas, documentación de usuario.

## 4. Diagrama del mapa de procesos

Elabore un diagrama (herramienta libre) que muestre los tres tipos de procesos y su relación entre sí, y arrástrelo directamente a este editor — GitHub lo sube y genera el enlace automáticamente.


<img width="900" height="732" alt="mapa-de-procesos-paso-3" src="https://github.com/user-attachments/assets/060d67f0-7805-4397-8fe2-d55599ec115a" />

