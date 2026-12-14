# Entrega 2 · Paso 2a — Calidad en uso

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 2 se documenta en esta página. La calidad en uso siempre se define para **un usuario, una tarea y un contexto** determinados (ISO/IEC 25010:2011 y medidas de la ISO/IEC 25022:2016).

---

## 1. Escenarios de uso

Cada escenario indica el **actor** (de la Entrega 1, página [[02b-Actores]]), la **tarea** que realiza y las **condiciones** en que la realiza (dispositivo, entorno, restricciones del dominio). Cada medida de la sección 3 se asocia a uno de estos escenarios; un mismo escenario puede servir para varias medidas.

| Escenario | Actor | Tarea | Condiciones |
|---|---|---|---|
| ESC-01 | Asistente (Participante) | Buscar un evento, seleccionar tipo de entrada, diligenciar el formulario de registro y completar el pago en línea. | Navegador web móvil en un teléfono inteligente bajo un pico de alta concurrencia (apertura de venta de boletería), con tiempo límite de reserva de cupo y conexión con pasarela de pagos externa. |
| ESC-02 | Staff de acceso (Operador en puerta) | Escanear el código QR de la entrada de los asistentes y registrar su ingreso al recinto. | Dispositivo móvil en el punto de acceso físico del evento, bajo condiciones de conectividad intermitente o sin conexión a internet (modo *offline*), alta afluencia de público en fila e iluminación ambiental variable. |
| ESC-03 | Organizador del evento | Configurar un evento con múltiples sesiones y tipos de entrada, y consultar los reportes de recaudos y asistencia. | Computador de escritorio con navegador web en entorno de oficina, manejando datos personales de asistentes, transacciones financieras y reglas de aforo máximo. |

## 2. Selección de características de calidad en uso

Seleccione **como mínimo tres (3)** de las cinco características, teniendo en cuenta los RNF de la Entrega 1, el modelo verbal y su extensión. Justifique por qué se **incluye** cada característica seleccionada y por qué se **excluye** cada una de las restantes.

| Característica | ¿Se incluye? (Sí / No) | Justificación |
|---|---|---|
| Efectividad | Sí | Es crítica para EventMaster porque el valor central del sistema depende de que los asistentes logren completar su inscripción sin abandonos por errores y de que el staff valide correctamente las entradas en puerta sin rechazos falsos. Se alinea con los RNF de usabilidad y fiabilidad de la Entrega 1. |
| Eficiencia | Sí | La agilidad en la inscripción evita que expire la reserva temporal de cupos durante picos de demanda, y la rapidez en la lectura de códigos QR evita filas y congestión en el acceso al recinto. Se vincula directamente con los RNF de rendimiento y tiempos de respuesta definidos en el modelo verbal. |
| Satisfacción | No | Aunque la experiencia de usuario es relevante, en el alcance operativo de la Entrega 2 se priorizan características objetivas de éxito de tarea, rapidez y mitigación de pérdidas sobre métricas subjetivas de percepción (como encuestas SUS), dado que el uso por parte de asistentes y staff es transaccional y orientado a eventos puntuales. |
| Ausencia de riesgo | Sí | EventMaster procesa pagos en línea y gestiona datos personales y credenciales de acceso. Un fallo transaccional (cobros duplicados o sobreventa de aforo) o una brecha de confidencialidad genera impacto económico y legal directo para el organizador y los asistentes. |
| Cobertura del contexto | Sí | Los eventos presenciales se desarrollan en recintos heterogéneos (sótanos, estadios, espacios abiertos) donde la conectividad móvil falla con frecuencia y participan usuarios con distintos dispositivos y niveles de accesibilidad. El sistema debe operar sin degradarse en modo *offline*. |

## 3. Medidas de calidad en uso

Como mínimo **una medida de la ISO/IEC 25022:2016 por característica seleccionada** (mínimo 3 en total). El objetivo usa la plantilla de Basili, desde el punto de vista del actor del escenario: *"Analizar [el sistema o módulo] con el propósito de evaluarlo con respecto a [característica], desde el punto de vista de [actor], en el contexto de [escenario]"*.

| Característica | Objetivo (Basili) | Medida 25022 (código y nombre) | Escenario | Métrica y definición operativa | Escala | Umbral y justificación | Características de producto (Paso 1) que la influyen |
|---|---|---|---|---|---|---|---|
| | | | | | | | |
| | | | | | | | |
| | | | | | | | |

> **Nota:** para *Satisfacción* puede usarse, por ejemplo, el cuestionario **SUS** visto en clase, con su tabla de interpretación como referencia para el umbral.
>
> **Recuerde:** la calidad de producto influye en la calidad en uso, pero no la garantiza. En la última columna enlace los issues `[CAR-XX]` del Paso 1 con su número precedido de `#`.
