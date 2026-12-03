---
layout: default
title: "Demostración y validación"
parent: "Dispensado con UR10e"
nav_order: 4
permalink: /dispensado/resultados/
---

# Demostración y validación

En RoboDK se observa la aproximación del dispensador, el trazado de las caras superior y frontal del primer pastel, el avance de la banda y la repetición sobre el segundo. Al final, ambas piezas se desplazan hacia la salida.

<figure class="dispensado-figure dispensado-video">
  <video controls playsinline preload="metadata" poster="{{ '/assets/dispensado/vista-estacion.png' | relative_url }}" aria-label="Demostración del ciclo de decorado de dos pasteles en RoboDK">
    <source src="{{ '/assets/dispensado/ciclo-de-decorado.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption>Demostración en RoboDK, 23 s de video. El modelo tiene 55 s de tiempo de simulación.</figcaption>
</figure>

<p><a href="{{ '/assets/dispensado/ciclo-de-decorado.mp4' | relative_url }}">Abrir video en MP4</a></p>

## Comprobación de la cinemática

Recalculamos de forma numérica las ecuaciones del planificador y de la inversa geométrica para los **551 instantes** de 0 a 55 s con paso de 0.1 s. Aplicamos la cinemática directa con el TCP de la boquilla a cada vector de articulaciones y comparamos la pose reconstruida con la referencia.

| Indicador | Resultado |
|---|---:|
| Máximo de la distancia entre el TCP deseado y el reconstruido | 6.23 × 10⁻¹⁶ m |
| RMS de esa distancia | 2.78 × 10⁻¹⁶ m |
| Máximo del ángulo entre las orientaciones deseada y reconstruida | 9.53 × 10⁻¹⁶ rad |

La distancia se calcula como la norma de la diferencia de posiciones. El ángulo se obtiene de la rotación relativa entre los marcos de la herramienta. Las diferencias tienen el orden del redondeo numérico al aplicar las dos transformaciones con parámetros nominales. El video aporta evidencia visual del movimiento y la sincronización en el simulador. La prueba numérica verifica la coherencia matemática de las poses calculadas.

## Conclusión

El UR10e completó en simulación los contornos superior y frontal de los dos pasteles con una misma trayectoria. La banda colocó cada pieza en la zona de trabajo y la referencia del TCP permitió girar la boquilla entre caras manteniendo fija la posición de su punta durante el giro.

La reconstrucción de las 551 poses comprobó la coherencia entre la cinemática inversa, la cinemática directa y la transformación de la boquilla para el recorrido programado. El modelo de Simulink permite además observar la convergencia del control cinemático en un ensayo separado sobre la primera esquina.
