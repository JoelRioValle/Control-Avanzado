---
layout: default
title: "Planificación del ciclo"
parent: "Dispensado con UR10e"
nav_order: 2
permalink: /dispensado/trayectoria/
math: true
---

# Planificación del ciclo

El reloj de Simulink alimenta a `Ciclo_dos_pasteles`. El bloque calcula el tiempo local de una pieza, el número del pastel activo y el desplazamiento de la banda. La misma trayectoria de 25 s se ejecuta sobre ambos pasteles.

## Secuencia de la estación

| Tiempo de simulación | Acción | Desplazamiento acumulado |
|---|---|---:|
| 0–25 s | Decorado del pastel de fresa | 0 mm |
| 25–27 s | Traslado para colocar el pastel de cacao bajo la herramienta | 0 a 230 mm |
| 27–52 s | Decorado del pastel de cacao | 230 mm |
| 52–54 s | Traslado de ambos pasteles hacia la salida | 230 a 430 mm |
| 54–55 s | Estación en reposo | 430 mm |

Mientras se mueve la banda, el planificador mantiene la pose final y el índice de pieza vale cero. El script desplaza los pasteles sobre el eje Y de la estación y anima el giro del rodillo en función de ese avance.

## Trayectoria de una pieza

| Tiempo local | Etapa | Pose de la herramienta |
|---|---|---|
| 0–2 s | Aproximación a la esquina A | Boquilla vertical hacia abajo. |
| 2–8 s | Contorno superior A–B–C–D–A | Plano XY, con Z del TCP de 915 mm. |
| 8–15 s | Retirada, giro y aproximación a E | El TCP permanece fijo de 10 a 12 s mientras cambia la orientación. |
| 15–19 s | Contorno frontal E–F–G–H–E | Plano YZ, con X del TCP de 372.594 mm. |
| 19–25 s | Retirada y regreso al inicio | El giro de 22 a 24 s devuelve la boquilla a la orientación vertical. |

El rectángulo superior mide **140 × 100 mm** y el frontal, **90 × 30 mm**. El eje Z del TCP apunta hacia −Z de la base en la cara superior. Para la cara frontal apunta hacia +X con una desviación de 10° hacia +Y.

<figure class="dispensado-figure">
  <img src="{{ '/assets/dispensado/contornos-del-tcp.png' | relative_url }}" alt="Proyecciones de los dos recorridos. A, B, C y D forman el rectángulo superior en XY. E, F, G y H forman el frontal en YZ." loading="lazy">
  <figcaption>Contornos que recorre el TCP, proyectados sobre los planos de trabajo. Las coordenadas se expresan respecto a la base del UR10e.</figcaption>
</figure>

## Interpolación y dibujo del cordón

Entre dos puntos consecutivos, la posición deseada se calcula con un parámetro de avance quíntico. Si el tramo empieza en el instante inicial y dura T, restamos ese instante al tiempo local y dividimos entre T para obtener τ.

$$
s(\tau) = 10\tau^3 - 15\tau^4 + 6\tau^5
$$

$$
\mathbf{p}(t)=\mathbf{p}_i+s(\tau)\left(\mathbf{p}_{i+1}-\mathbf{p}_i\right)
$$

El avance pasa de 0 a 1 con velocidad y aceleración nulas al inicio y al final de cada tramo. La banda usa el mismo perfil en sus dos desplazamientos.

La boquilla conserva una separación de 5 mm respecto a la cara superior en Z y de 5 mm respecto a la frontal en X. Para dibujar el material en la superficie, la salida `bordes` proyecta los vértices y entrega ocho filas en milímetros, una por lado. Cada fila guarda el inicio, el final y la longitud recorrida. RoboDK actualiza la malla del cordón cada 5 mm de avance y completa el extremo al llegar al vértice.
