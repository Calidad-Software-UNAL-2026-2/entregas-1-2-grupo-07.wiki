# Paso 4.4 — Modelo de Ciclo de Vida

_Definición formal del modelo de ciclo de vida del proyecto, a partir del mapa de procesos generado en el Paso 3 (ver `docs/mapa-procesos.md` y [[03a-Mapa-Procesos-Caracterizacion]])._

## 1. Modelo seleccionado

**Modelo iterativo e incremental, precedido por una fase inicial de investigación y diseño.**

- **Incremental:** el producto no se entrega de una sola vez; se construye en **cuatro incrementos** funcionales sucesivos, cada uno compuesto por módulos completos de EventMaster (`MOD-01` a `MOD-11`) y integrado con lo ya construido.
- **Iterativo:** dentro de cada incremento el trabajo se hace en **iteraciones cortas (2–3 semanas)** que terminan en una revisión con retroalimentación. Esa retroalimentación puede reabrir requisitos o diseño del resto del producto; es decir, se revisita lo ya hecho en lugar de asumirlo definitivo.
- **Fase inicial:** antes del primer incremento hay una **Fase 0** (Definición de Requisitos + Arquitectura y Diseño) que fija una línea base. Es el equivalente a la "fase de investigación y diseño inicial" del enunciado.

> Es el modelo que representa el workflow `mapa-procesos-flujo-unico.yml`: los 6 procesos clave forman **un solo flujo** (no hay ramas simultáneas), y el carácter iterativo e incremental se documenta aquí, porque un encadenamiento con `needs:` solo puede expresar una pasada lineal.

## Orden y relación entre los procesos seleccionados

_(explicación detallada, apoyándose en el mapa de procesos del Paso 3)_

## Justificación

_(por qué este modelo se adapta al dominio y alcance del proyecto)_
