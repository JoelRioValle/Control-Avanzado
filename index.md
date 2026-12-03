---
layout: default
title: Inicio
nav_order: 1
permalink: /
description: "Proyecto de Control Avanzado sobre dispensado con un UR10e, Simulink y RoboDK."
---

<header class="course-hero portada-robot" aria-labelledby="titulo-portada">
  <div class="portada-robot__contenido">
    <p class="portada-robot__contexto">Proyecto de Control Avanzado</p>
    <h1 id="titulo-portada">Dispensado <span>con UR10e</span></h1>
    <p>El UR10e coordina el movimiento de la boquilla con una banda transportadora para decorar la cara superior y frontal de cada pastel.</p>
    <div class="project-actions">
      <a class="btn btn-primary" href="{{ '/dispensado/resultados/' | relative_url }}">Ver demostración</a>
      <a class="btn portada-robot__secundario" href="{{ '/dispensado/' | relative_url }}">Explorar el proyecto</a>
    </div>
    <dl class="portada-robot__datos">
      <div><dt>Duración simulada</dt><dd>55 s</dd></div>
      <div><dt>Piezas por ciclo</dt><dd>2 pasteles</dd></div>
    </dl>
  </div>
  <figure class="portada-robot__vista">
    <img src="{{ '/assets/dispensado/vista-estacion.png' | relative_url }}" alt="Brazo UR10e con boquilla de dispensado frente a dos pasteles sobre una banda transportadora." width="890" height="817" fetchpriority="high">
    <figcaption>Estación de decorado en RoboDK</figcaption>
  </figure>
</header>

<section class="accesos-proyecto" aria-labelledby="titulo-accesos">
  <h2 id="titulo-accesos">Documentación del proyecto</h2>
  <div class="accesos-proyecto__lista">
    <a class="project-card acceso-proyecto" href="{{ '/dispensado/trayectoria/' | relative_url }}">
      <strong>Planificación del ciclo</strong>
      <span>Recorrido de la boquilla y sincronización de la banda.</span>
    </a>
    <a class="project-card acceso-proyecto" href="{{ '/dispensado/cinematica/' | relative_url }}">
      <strong>Modelo de Simulink</strong>
      <span>Diagramas de cinemática y conexión con RoboDK.</span>
    </a>
    <a class="project-card acceso-proyecto" href="{{ '/dispensado/archivos/' | relative_url }}">
      <strong>Archivos y puesta en marcha</strong>
      <span>Modelo, estación y pasos para reproducir el ciclo.</span>
    </a>
  </div>
</section>
