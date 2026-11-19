# Paso 2.5 — Requisitos de Interfaz

_Interacciones con otros sistemas o servicios mencionados o inferidos
(APIs, pasarelas de pago, servicios de notificación, etc.)._

|  ID  | Interfaz | Con quién | Descripción |
| --- | --- | --- | --- |
| RI-01 | Interfaz web del organizador | Organizador | Gestión de eventos, registro, agenda, proveedores y presupuesto. Intuitiva y adaptable a móvil. |
| RI-02 | Interfaz web del asistente | Asistente | Registro, información del evento, agenda, pase digital y encuesta. Prioriza uso móvil. |
| RI-03 | Panel de control | Administrador | Supervisión, usuarios e informes. |
| RI-04 | Interfaz del proveedor | Proveedor | Perfil de servicios y gestión de solicitudes. |
| RI-05 | API interna frontend–backend | Sistema | Comunicación entre React y el backend con PostgreSQL. *(supuesto: API REST en JSON sobre HTTPS)* |
| RI-06 | Pasarela de pagos | Servicio externo | *(supuesto)* Cobro de inscripciones de eventos de pago. |
| RI-07 | Notificaciones | Servicio externo | Envío de correos, SMS o push para confirmaciones, recordatorios, cambios y entrega del pase. |
| RI-08 | Servicio de mapas | Servicio externo | *(supuesto)* Visualización y validación del lugar del evento. |
| RI-09 | Autenticación multifactor | Servicio externo | Segundo factor mediante aplicación autenticadora o SMS. |
| RI-10 | Exportación de datos | Usuario | Listas de asistentes e informes en CSV o PDF. Agenda exportable a calendario *(supuesto)*. |
| RI-11 | Espacio del patrocinador | Patrocinador | Carga de recursos, asociación a eventos y tablero de métricas de impresiones y clics. |
| RI-12 | Espacios publicitarios en vistas del evento | Asistente | Zonas de la vista del evento que muestran banners y logotipos con carga asíncrona y enlaces promocionales. |
| RI-13 | Pase digital con QR | Asistente | Pase único visible y descargable desde la cuenta del asistente y enviado por correo. |
| RI-14 | Validación de accesos desde móvil | Personal logístico | Pantalla móvil de escaneo y validación de QR en los puntos de ingreso, con resultado inmediato y modo sin conexión. |
| RI-15 | Cámara del dispositivo móvil | Dispositivo | Lectura de códigos QR con la cámara del móvil del personal logístico. |