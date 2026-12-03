---
layout: default
title: "Herramienta y sistemas de referencia"
parent: "Dispensado con UR10e"
nav_order: 1
permalink: /dispensado/herramienta/
---

# Herramienta y sistemas de referencia

La **brida** es la superficie de montaje en la última articulación del UR10e. El **TCP** (*Tool Center Point*) es el punto que situamos en la punta de la boquilla. Al girar la muñeca, el desplazamiento entre la brida y la punta cambia de dirección junto con la herramienta.

## Parámetros del UR10e

Las transformaciones de la base a la brida se calculan con la convención de Denavit–Hartenberg estándar. El ángulo de cada articulación es la variable del eslabón.

| Articulación | a [m] | d [m] | α [rad] |
|---|---:|---:|---:|
| 1 | 0 | 0.1807 | π/2 |
| 2 | −0.6127 | 0 | 0 |
| 3 | −0.57155 | 0 | 0 |
| 4 | 0 | 0.17415 | π/2 |
| 5 | 0 | 0.11985 | −π/2 |
| 6 | 0 | 0.11655 | 0 |

[Tabla de parámetros de Universal Robots](https://www.universal-robots.com/developer/hardware-and-motion/robot-motion-dh-parameters/)

## Referencia de la estación

La referencia `Estacion_decorado` tiene la orientación de la base del brazo. El script la sitúa en **[457.594, −116.7441, 850] mm** respecto a `UR10e Base`. Los pasteles se mueven sobre su eje Y. La planificación del TCP usa la base del robot y el cordón se dibuja en las coordenadas locales de cada pastel.

## Montaje en RoboDK

En la configuración de la herramienta, RoboDK expresa el TCP respecto a la brida. Usamos metros en el modelo de MATLAB.

| Componente | RoboDK | Modelo cinemático |
|---|---:|---:|
| Desplazamiento en X | 0 mm | 0 m |
| Desplazamiento en Y | −75 mm | −0.075 m |
| Desplazamiento en Z | 221.240 mm | 0.221240 m |
| Giro alrededor de Z | +90° | π/2 rad |

Estos desplazamientos se miden sobre los ejes locales de la brida. Cuando el brazo cambia de postura, el desplazamiento de la boquilla respecto a la base también cambia de dirección.

## De la brida a la punta

Llamamos **0** al marco de la base, **6** al marco de la brida y **TCP** al de la boquilla. En la matriz de montaje, las tres primeras columnas describen la orientación y la última columna ubica el origen de la herramienta en metros.

$$
{}^{6}T_{\mathrm{TCP}} =
\begin{bmatrix}
0 & -1 & 0 & 0 \\
1 & 0 & 0 & -0.075 \\
0 & 0 & 1 & 0.221240 \\
0 & 0 & 0 & 1
\end{bmatrix}
$$

Para conocer la pose de la punta a partir de los ángulos articulares, componemos la pose de la brida con la transformación de montaje.

$$
{}^{0}T_{\mathrm{TCP}}(q) = {}^{0}T_{6}(q)\,{}^{6}T_{\mathrm{TCP}}
$$

Para resolver el problema inverso partimos de la pose **deseada de la punta**. Despejamos la pose de brida que necesita el brazo.

$$
{}^{0}T_{6,d} = {}^{0}T_{\mathrm{TCP},d}\left({}^{6}T_{\mathrm{TCP}}\right)^{-1}
$$

En MATLAB esta operación se escribe <code>T0_6_d = T0_TCP_d / T6_TCP</code>. Así conservamos los parámetros geométricos del UR10e y representamos el montaje del dispensador mediante una transformación independiente.

[Definición del TCP en la documentación de RoboDK](https://robodk.com/doc/en/General-Define-Tool-TCP.html)
