---
layout: default
title: "Cinemática en Simulink"
parent: "Dispensado con UR10e"
nav_order: 3
permalink: /dispensado/cinematica/
math: true
---

# Cinemática en Simulink

El modelo `UR10e_Pasteles.slx` calcula la pose de la boquilla y permite enviar a RoboDK los ángulos de la cinemática inversa geométrica o los del lazo de control cinemático. Algunas etiquetas conservan el nombre de la plantilla UR3. Los parámetros del brazo, la herramienta y el robot de la estación corresponden al **UR10e**.

## Planificación y cinemática inversa

`Ciclo_dos_pasteles` genera el tiempo local de cada pieza y la señal `linea`, que lleva el tiempo global, el índice de la pieza activa y el avance de la banda en metros. El bloque **Elegir tiempo de trayectoria** pasa el tiempo local al planificador cuando **Prueba de punto fijo** vale 0. Al cambiarlo a 1, el planificador recibe un tiempo constante de 2 s, que corresponde a la primera esquina del contorno superior.

El planificador entrega la posición deseada `xd, yd, zd` en metros, la orientación `Rd` de 3 × 3 y la matriz `bordes` con la información del cordón en milímetros. La función `CI_UR10e_TCP` aplica la [transformación de la herramienta](dispensado-herramienta.md) para obtener la pose de la brida y resolver los seis ángulos `q_CI` en radianes. La salida `R2D` alimenta el indicador que muestra estos ángulos en grados.

<figure class="dispensado-figure">
  <a href="{{ '/assets/dispensado/simulink-planificacion.png' | relative_url }}">
    <img src="{{ '/assets/dispensado/simulink-planificacion.png' | relative_url }}" alt="Ciclo de dos pasteles, selección de tiempo, planificación y cálculo de q_CI con la inversa del UR10e." width="1400" height="670">
  </a>
  <figcaption>Planificación y cálculo de los ángulos a partir de la pose deseada. Selecciona la imagen para ampliarla.</figcaption>
</figure>

## Control cinemático y envío a RoboDK

El controlador recibe la posición deseada, la velocidad cartesiana de referencia y la posición del TCP devuelta por la cinemática directa. Con el Jacobiano de posición calcula las velocidades articulares. El integrador convierte esas velocidades en los ángulos `q_integrador`.

$$
\dot{\mathbf q} = J_p^{\dagger}\bigl[\dot{\mathbf p}_d + K(\mathbf p_d-\mathbf p)\bigr]
$$

El **Manual Switch** selecciona cuál de los dos vectores de ángulos llega a **Mover robot_RoboDK**. La entrada superior recibe `q_CI` y la inferior, `q_integrador`. El bloque convierte el vector seleccionado a grados y llama a `LineaPasteleria_RoboDK` junto con las señales `bordes` y `linea`.

| Ensayo | Prueba de punto fijo | Entrada del Manual Switch | Tiempo final |
|---|---:|---|---:|
| Ciclo de decorado | 0 | Superior, `q_CI` | 55 s |
| Convergencia a la primera esquina | 1 | Inferior, `q_integrador` | 10 s |

<figure class="dispensado-figure">
  <a href="{{ '/assets/dispensado/simulink-control.png' | relative_url }}">
    <img src="{{ '/assets/dispensado/simulink-control.png' | relative_url }}" alt="Control cinemático, integrador y selector de ángulos que entran al bloque de RoboDK." width="1219" height="592" loading="lazy">
  </a>
  <figcaption>Rama diferencial y selección de las articulaciones que se visualizan en la estación.</figcaption>
</figure>

## Comprobación de la cinemática inversa

La **Directa de comprobación CI** recibe `q_CI` y reconstruye las coordenadas del TCP y su matriz `R_TCP`. Los alcances **CI x deseada y calculada**, **CI y deseada y calculada** y **CI z deseada y calculada** muestran la referencia y el valor calculado en cada eje. Los indicadores de `Rd` y `R_TCP` permiten comparar la orientación en el instante mostrado.

<figure class="dispensado-figure">
  <a href="{{ '/assets/dispensado/simulink-comprobacion-ci.png' | relative_url }}">
    <img src="{{ '/assets/dispensado/simulink-comprobacion-ci.png' | relative_url }}" alt="Cinemática directa alimentada con q_CI, comparaciones por eje y matrices de orientación deseada y calculada." width="1455" height="712" loading="lazy">
  </a>
  <figcaption>Reconstrucción del TCP usando los ángulos de la cinemática inversa.</figcaption>
</figure>

## Realimentación y error de posición

La **Cinemática directa UR3** conectada al integrador calcula la posición realimentada `xr, yr, zr`. Los bloques **Convergencia** comparan esos valores con la referencia. Las señales `ex, ey, ez` de los bloques **error** se obtienen como posición realimentada menos posición deseada, en metros. Esta rama permite revisar la convergencia del controlador de posición al punto fijo.

<figure class="dispensado-figure">
  <a href="{{ '/assets/dispensado/simulink-realimentacion.png' | relative_url }}">
    <img src="{{ '/assets/dispensado/simulink-realimentacion.png' | relative_url }}" alt="Cinemática directa del integrador, alcances de convergencia y cálculo de los errores cartesianos ex, ey y ez." width="1415" height="680" loading="lazy">
  </a>
  <figcaption>Cinemática directa y señales de error de la rama de control cinemático.</figcaption>
</figure>

[Demostración y validación](dispensado-resultados.md)
