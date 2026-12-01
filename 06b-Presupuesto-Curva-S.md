# Paso 6.4 — Presupuesto y Curva S
 
Continuación de [[06a-Intro-Estimacion]]. Todas las cifras salen de la hoja de cálculo adjunta en 06a (hojas **Costos**, **Reservas**, **Distribución** y **Curva S**). Los valores están en pesos colombianos (COP) y el proyecto inicia el lunes 18 de enero de 2027.
 
## Reservas
 
| Concepto | Valor | Justificación |
|---|---|---|
| Reserva de contingencia | **$17 873 172** | Riesgos identificados (*known-unknowns*). Es la suma del valor monetario esperado (probabilidad × impacto) de los riesgos R-A a R-G de [[07a-Aplicacion-Normativa]]. El impacto se expresa en días de trabajo del equipo completo y se convierte a pesos con el costo diario del equipo ($2 336 362). Equivale al 8.1 % del costo base y forma parte de la línea base de costos. |
| Reserva de gestión | **$11 966 392** | Riesgos no identificados (*unknown-unknowns*): 5 % de la línea base de costos. No forma parte de la línea base; usarla requiere aprobación del director y una solicitud de cambio. |
 
> **Provisional:** el Registro de Riesgos del Paso 5 aún no tiene issues `[RSG-XX]`. Cuando exista, se reemplazan R-A a R-G por los riesgos registrados y la hoja recalcula la contingencia.
 
### Cálculo de la reserva de contingencia
 
| ID | Riesgo | Fase donde impacta | Probabilidad | Impacto (días-equipo) | Impacto (COP) | Valor monetario esperado |
|---|---|---|---|---|---|---|
| R-A | Picos de concurrencia en las inscripciones degradan respuesta y tasa de éxito | Incremento 1 | 30 % | 4 | $9 345 450 | $2 803 635 |
| R-B | Fallos de red en recintos y desincronización del padrón local | Incremento 3 | 40 % | 5 | $11 681 812 | $4 672 725 |
| R-C | Banners de patrocinadores sobrecargan las vistas del evento | Incremento 4 | 20 % | 2 | $4 672 725 | $934 545 |
| R-D | Fallas o cambios en servicios externos (pagos, MFA, notificaciones, mapas) | Incremento 1 | 35 % | 4 | $9 345 450 | $3 270 907 |
| R-E | Subestimación del esfuerzo de 11 módulos y 52 RF | Todo el proyecto | 30 % | 6 | $14 018 174 | $4 205 452 |
| R-F | Vulnerabilidades que expongan datos sensibles o credenciales | Incremento 4 | 15 % | 5 | $11 681 812 | $1 752 272 |
| R-G | Pérdida de integridad o trazabilidad de artefactos | Todo el proyecto | 10 % | 1 | $2 336 362 | $233 636 |
| | **Total** | | | | | **$17 873 172** |
 
### Presupuesto consolidado
 
| Concepto | Valor (COP) | % del presupuesto total |
|---|---|---|
| Costo de personal | $188 799 706 | 75.1 % |
| Gastos generales | $18 879 971 | 7.5 % |
| Otros costos (no personal) | $13 775 000 | 5.5 % |
| **Costo base** | $221 454 677 | 88.1 % |
| Reserva de contingencia | $17 873 172 | 7.1 % |
| **Línea base de costos** | $239 327 849 | 95.2 % |
| Reserva de gestión | $11 966 392 | 4.8 % |
| **Presupuesto total del proyecto** | $251 294 242 | 100.0 % |
 
El costo de personal se calcula por actividad: duración esperada (TE) × fracción de la jornada de cada rol × costo diario del rol. Los gastos generales son el 10 % del costo de personal (equipos, conectividad y administración).
 
| Rol | Salario mensual | Costo mensual con prestaciones (× 1.52) | Costo diario (÷ 21 días) |
|---|---|---|---|
| Director del proyecto | $9 000 000 | $13 680 000 | $651 429 |
| Arquitecto de software | $7 996 006 | $12 153 929 | $578 759 |
| Desarrollador backend | $6 282 685 | $9 549 681 | $454 747 |
| Desarrollador frontend y móvil | $5 000 000 | $7 600 000 | $361 905 |
| Responsable de calidad (QA) | $4 000 000 | $6 080 000 | $289 524 |
 
*Fuentes de salarios:* Indeed Colombia, promedios para Medellín (ingeniero/a de software y desarrollador/a senior); el resto son supuestos del equipo documentados en la hoja **Supuestos**.
 
| Otros costos | Valor | Tipo | Semana(s) del proyecto |
|---|---|---|---|
| Infraestructura de staging en la nube | $150 000 | semanal | 1 a 25 |
| Infraestructura de producción con alta disponibilidad | $375 000 | semanal | 19 a 25 |
| Dispositivos de prueba (2 Android de gama baja y 1 iPhone) | $4 200 000 | único | 14 |
| Licencias y herramientas de gestión | $600 000 | único | 1 |
| Créditos de sandbox (SMS, MFA y pagos) | $500 000 | único | 8 |
| Incentivos para pruebas de usabilidad SUS (15 participantes) | $600 000 | único | 23 |
| Herramienta e infraestructura temporal para pruebas de carga | $1 500 000 | único | 23 |
 
**Conciliación con el FPA.** El esfuerzo del cronograma (3 387 h) queda 457 horas por debajo del FPA (3 844 h), unos $26 686 632 al costo horario promedio del equipo. Las dos reservas suman $29 839 565, así que cubren esa diferencia si la estimación de abajo hacia arriba resultara optimista.
 
## Curva S
 
<img width="1600" height="896" alt="Curva-S-EventMaster" src="https://github.com/user-attachments/assets/84cb6586-3842-427a-a4d5-d4068d45bec5" />

_Figura 1. Curva S del proyecto: costo base acumulado, línea base de costos (costo base + contingencia) y presupuesto total con reserva de gestión. Las líneas verticales marcan los hitos H1 a H6._
 
| Semana | Inicio (lunes) | Costo base semanal | Costo base acumulado | Línea base acumulada |
|---|---|---|---|---|
| 1 | 18 ene 2027 | $7 868 121 | $7 868 121 | $8 020 268 |
| 2 | 25 ene 2027 | $7 260 876 | $15 128 997 | $15 433 137 |
| 3 | 1 feb 2027 | $7 987 044 | $23 116 041 | $23 587 696 |
| 4 | 8 feb 2027 | $8 537 455 | $31 653 496 | $32 696 131 |
| 5 | 15 feb 2027 | $8 912 655 | $40 566 151 | $42 775 336 |
| 6 | 22 feb 2027 | $8 912 655 | $49 478 806 | $52 854 541 |
| 7 | 1 mar 2027 | $8 912 655 | $58 391 461 | $62 933 746 |
| 8 | 8 mar 2027 | $10 785 017 | $69 176 478 | $75 068 012 |
| 9 | 15 mar 2027 | $8 848 555 | $78 025 033 | $85 074 583 |
| 10 | 22 mar 2027 | $4 376 918 | $82 401 951 | $90 014 221 |
| 11 | 29 mar 2027 | $8 659 818 | $91 061 769 | $99 023 948 |
| 12 | 5 abr 2027 | $8 907 961 | $99 969 731 | $108 119 108 |
| 13 | 12 abr 2027 | $10 160 908 | $110 130 639 | $118 493 997 |
| 14 | 19 abr 2027 | $14 220 207 | $124 350 846 | $133 486 270 |
| 15 | 26 abr 2027 | $9 430 498 | $133 781 344 | $144 050 292 |
| 16 | 3 may 2027 | $9 430 498 | $143 211 842 | $154 614 314 |
| 17 | 10 may 2027 | $8 086 296 | $151 298 138 | $163 669 953 |
| 18 | 17 may 2027 | $8 619 441 | $159 917 579 | $173 323 855 |
| 19 | 24 may 2027 | $12 251 114 | $172 168 694 | $186 741 957 |
| 20 | 31 may 2027 | $8 376 982 | $180 545 675 | $195 724 324 |
| 21 | 7 jun 2027 | $7 585 073 | $188 130 748 | $203 897 855 |
| 22 | 14 jun 2027 | $10 085 540 | $198 216 288 | $214 803 281 |
| 23 | 21 jun 2027 | $10 532 427 | $208 748 715 | $226 013 828 |
| 24 | 28 jun 2027 | $9 787 440 | $218 536 155 | $236 358 166 |
| 25 | 5 jul 2027 | $2 918 522 | $221 454 677 | $239 327 849 |
 
La curva es casi recta en el tramo central porque el equipo es pequeño y estable: la S se ve en el arranque (Fase 0, con los desarrolladores dedicados parcialmente) y en el cierre (Transición, con dedicación decreciente). Hay saltos puntuales en las semanas con compras (dispositivos de prueba en la semana 14, insumos de las pruebas de carga y SUS en la semana 23) y en las semanas de revisión de incremento, cuando trabaja todo el equipo. La caída de la semana 10 corresponde a los festivos de San José y Semana Santa. Durante la ejecución, el costo real de cada semana se compara contra esta curva (6.3.2, línea base de control).
 
---
 
## Resumen y conclusión del trabajo práctico en GitHub Projects
 
- **Hitos:** seis Milestones, uno por hito de la EDT ([[04b-Declaracion-Alcance]]). Su fecha es la fecha de fin de la actividad que los cierra:
| Hito | Descripción | Cierra con | Fecha | Semana del proyecto | Semana de referencia (04b) | Diferencia (semanas) |
|---|---|---|---|---|---|---|
| H1 | Línea base de requisitos y arquitectura aprobada | ACT-04 | 11 feb 2027 | 4 | 4 | 0 |
| H2 | Incremento 1 validado: núcleo y registro | ACT-10 | 29 mar 2027 | 11 | 10 | +1 |
| H3 | Incremento 2 validado: logística y planificación | ACT-14 | 20 abr 2027 | 14 | 15 | -1 |
| H4 | Incremento 3 validado: acreditación QR y evaluación | ACT-18 | 26 may 2027 | 19 | 20 | -1 |
| H5 | Incremento 4 validado: sistema completo | ACT-22 | 30 jun 2027 | 24 | 24 | 0 |
| H6 | Prototipo desplegado y entregado | ACT-27 | 8 jul 2027 | 25 | 26 | -1 |
 
- **Actividades:** 27 issues `[ACT-01]` a `[ACT-27]` con label `actividad`, creados con el formulario *Actividad de cronograma*. Cada uno tiene en su cuerpo el análisis PERT (O, M, P, TE y σ) y el CPM (ES, EF, LS, LF y holgura), su Milestone y sus fechas *Start date* y *Target date*.
- **Ruta crítica:** 21 actividades con holgura cero, marcadas con el label `ruta-critica`: ACT-03 → ACT-04 → ACT-07 → ACT-08 → ACT-09 → ACT-10 → ACT-11 → ACT-12 → ACT-13 → ACT-14 → ACT-15 → ACT-16 → ACT-17 → ACT-18 → ACT-19 → ACT-20 → ACT-21 → ACT-22 → ACT-24 → ACT-26 → ACT-27. Es la cadena Fase 0 → incrementos 1 a 4 → Transición del modelo de flujo único.
- **Actividades con holgura:** ACT-01 (11.66 días); ACT-02 (15.66 días); ACT-05 (4.17 días); ACT-06 (5.33 días); ACT-23 (15.34 días); ACT-25 (19.51 días).
- **Duración y probabilidad:** la duración esperada es de **116.68 días hábiles** (σ = 4.04 días) frente a **123 días hábiles** disponibles hasta la fecha límite (16 jul 2027). Eso deja 6.32 días de holgura de proyecto y una **probabilidad del 94.1 %** de terminar a tiempo (Z = 1.56). La fecha de fin esperada es el **8 jul 2027**.
- **Gantt:** vista **Roadmap** del Project, agrupada por Milestone, con *Start date* y *Target date* de cada actividad.
- **Diferencias con la referencia de 04b:** H2 se corre una semana porque el incremento 1 es el más grande (79 puntos de historia). H3, H4 y H6 se adelantan una semana porque el incremento 2 es más pequeño de lo que suponía la tabla de 04c. El plazo total no cambia, y la semana 26 queda como margen.
**Conclusión.** Con un costo base de $221 454 677, una línea base de costos de $239 327 849 y un presupuesto total de **$251 294 242**, el prototipo de EventMaster cabe en los seis meses con alta probabilidad. La mayor incertidumbre del cronograma está en la implementación de los incrementos 1 y 3 (σ de 2.00 y 1.83 días), y la mayor contingencia por riesgo técnico corresponde al incremento 3 (R-B, validación QR sin conexión). Estas cifras son las que el PMP y el contrato del Paso 8 deben usar como plazo y valor de referencia.