---
layout: default
title: "Dispensado con UR10e"
nav_order: 2
has_children: true
has_toc: false
permalink: /dispensado/
description: "Simulación del decorado de dos pasteles con UR10e, MATLAB, Simulink y RoboDK."
---

<header class="project-page-header">
  <p class="portfolio-eyebrow">MATLAB · SIMULINK · ROBODK</p>
  <h1>Dispensado con UR10e</h1>
  <p>Una boquilla traza un contorno en la superficie superior y otro en la cara frontal de cada pastel. El UR10e cambia de orientación entre caras y la banda coloca la segunda pieza frente al robot.</p>
  <div class="project-actions">
    <a class="btn btn-primary" href="{{ '/dispensado/resultados/' | relative_url }}">Ver demostración</a>
    <a href="{{ '/dispensado/archivos/' | relative_url }}">Archivos de simulación</a>
  </div>
</header>

<div class="dispensado-estacion">
  <div>
    <h2>Estación de decorado</h2>
    <p>El brazo UR10e lleva el dispensador en la brida. La banda sostiene un pastel de fresa y uno de cacao a 230 mm de separación. En la escena también aparecen el rodillo de salida y la mesa de ingredientes con baliza.</p>
    <p>La banda se detiene durante el trazado. Al terminar el primer pastel, avanza hasta alinear el segundo con el mismo punto de trabajo. Los contornos se dibujan progresivamente sobre cada pieza.</p>
  </div>
  <figure class="dispensado-figure">
    <img src="{{ '/assets/dispensado/vista-estacion.png' | relative_url }}" alt="UR10e con boquilla vertical frente a la banda, dos pasteles, mesa de ingredientes y baliza en RoboDK." width="890" height="817">
    <figcaption>Vista de la estación virtual en RoboDK.</figcaption>
  </figure>
</div>

## Documentación

| Sección | Contenido |
|---|---|
| [Herramienta y sistemas de referencia](dispensado-herramienta.md) | Parámetros del UR10e y transformación entre la brida y la punta. |
| [Planificación del ciclo](dispensado-trayectoria.md) | Trayectorias, orientaciones y sincronización con la banda. |
| [Implementación en Simulink](dispensado-cinematica.md) | Señales entre bloques, cinemática y enlace con RoboDK. |
| [Demostración y validación](dispensado-resultados.md) | Video de los dos pasteles y comparación numérica de las poses. |
| [Archivos y puesta en marcha](dispensado-archivos.md) | Modelo, estación, scripts, geometrías y pasos de ejecución. |
