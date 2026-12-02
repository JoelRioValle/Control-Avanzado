---
layout: default
title: "Dispensado con UR10e"
nav_order: 2
has_children: true
has_toc: false
permalink: /dispensado/
description: "Modelado de la punta de un dispensador y cálculo de poses para un UR10e en MATLAB, Simulink y RoboDK."
---

<header class="project-page-header">
  <p class="portfolio-eyebrow">MATLAB · SIMULINK · ROBODK</p>
  <h1>Dispensado con UR10e</h1>
  <p>Para colocar material sobre una superficie necesitamos controlar dónde cae la punta de la boquilla y hacia dónde apunta. Ambas condiciones definen la pose que pedimos al robot.</p>
</header>

## Aplicación propuesta

Tomamos como caso de diseño la decoración de un pastel rectangular con glaseado. En la cara superior, la boquilla se aproxima desde arriba. Para dibujar sobre una cara lateral, debe girar hacia esa superficie. La orientación de la boquilla y la trayectoria de aplicación se definen para cada cara.

## Del punto a la pose

En la primera prueba trabajamos con un punto de referencia y una orientación de la herramienta. Esto permite revisar cómo se relacionan el objetivo en Simulink, los seis ángulos articulares y la posición de la punta en la estación virtual. En un recorrido de dispensado, el planificador proporciona una secuencia de estas poses a lo largo del tiempo.

| Etapa | Qué representa en el proyecto |
|---|---|
| Planificación | La posición deseada de la punta y la orientación de la boquilla respecto a la base. |
| Cinemática inversa | La configuración de las seis articulaciones que coloca la herramienta en la pose solicitada. |
| Visualización | La postura del UR10e en RoboDK, con el dispensador montado en la brida. |

## Desarrollo técnico

- [Herramienta y sistemas de referencia]({{ '/dispensado/herramienta/' | relative_url }}). Del montaje en RoboDK a la transformación que usamos en MATLAB.
- [Cinemática en Simulink]({{ '/dispensado/cinematica/' | relative_url }}). Entradas y salidas del bloque geométrico, continuidad entre poses y comprobación de la punta.
