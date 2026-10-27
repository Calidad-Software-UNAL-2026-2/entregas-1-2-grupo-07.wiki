# Paso 1 — Extensión del Modelo Verbal

EventMaster es una plataforma web (React en el frontend, PostgreSQL en el backend) que centraliza el ciclo de vida de un evento. El organizador crea el evento (fecha, lugar, agenda, proveedores y configuración del registro). Los asistentes se registran, reciben confirmaciones y notificaciones, y al final dan retroalimentación. El administrador supervisa la plataforma, gestiona usuarios y genera informes.

El modelo es deliberadamente incompleto, así que el equipo asume lo siguiente. Los patrocinadores aparecen en el contexto, pero no tienen funcionalidad asociada, por lo que quedan fuera del alcance del prototipo. Los proveedores son registros que administra el organizador, no usuarios con cuenta propia. El tiempo de carga de 3 segundos se entiende como la carga completa de una página, y los 500 ms como la respuesta del servidor en interacciones críticas como el registro. El 99.9 % de disponibilidad mide si el sistema está en pie, y el 95 % de éxito mide si los procesos terminan bien. Quedan sin definir la "alta demanda" y el nivel WCAG 2.1, que fijamos en AA. Además, las notificaciones se mencionan solo como aviso de confirmación e información del evento, sin ningún aviso previo a su realización, y de ahí sale la extensión.

## Funcionalidad adicional propuesta por el equipo

Recordatorio automático 24 horas antes del evento. El sistema envía un correo a cada asistente con inscripción confirmada, un día antes de la fecha del evento, con la fecha, la hora, el lugar y el enlace a la información del evento. Técnicamente es lo más sencillo posible: una tarea programada que se ejecuta una vez al día, consulta los eventos del día siguiente y reutiliza el módulo de notificaciones que ya existe, sin tablas ni pantallas nuevas.

## Requisito de calidad asociado

El recordatorio deberá enviarse a todos los asistentes con inscripción confirmada, y una sola vez a cada uno, sin duplicados. La verificación es crear un evento de prueba para el día siguiente con cinco asistentes de prueba, ejecutar la tarea programada dos veces seguidas y comprobar que se registraron exactamente cinco envíos, uno por asistente.

## Justificación de la decisión

Al leer y clarificar el modelo verbal, encontramos que las notificaciones se mencionan únicamente como aviso de confirmación e información del evento, sin ningún aviso previo a su realización. El modelo no contempla que el asistente reciba un recordatorio antes del evento, y esa ausencia tiene una consecuencia práctica: las ausencias por olvido y la carga manual del organizador, que hoy tendría que recordarles a sus asistentes por su cuenta.

La extensión se eligió precisamente porque cierra ese hueco: reutiliza el módulo de notificaciones que el modelo ya contempla, no crea tablas ni pantallas nuevas y no altera el flujo principal (crear evento, registrarse, recibir confirmaciones, dar retroalimentación). Por eso es viable dentro del plazo de seis meses y no afecta la estimación de los demás pasos.