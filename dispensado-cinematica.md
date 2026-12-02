---
layout: default
title: "Cinemática en Simulink"
parent: "Dispensado con UR10e"
nav_order: 2
permalink: /dispensado/cinematica/
---

# Cinemática en Simulink

El bloque de cinemática inversa geométrica recibe la pose deseada de la boquilla y calcula los ángulos del UR10e. Esta separación permite probar una pose fija y después alimentar el mismo bloque con una trayectoria.

## Señales del modelo

| Señal | Significado | Unidades |
|---|---|---|
| `xd, yd, zd` | Coordenadas deseadas del TCP respecto a la base. | m |
| `Rd` | Matriz de orientación deseada del TCP respecto a la base. Sus columnas son los ejes de la herramienta expresados en la base. | Adimensional, 3 × 3 |
| `q_anterior` | Configuración de referencia para elegir entre las soluciones geométricas. En el primer instante se usa la postura inicial. | rad, 6 valores |
| `q` | Ángulos articulares calculados para la pose. | rad, 6 valores |

Primero construimos la pose del TCP con la posición y la orientación. Después aplicamos la transformación de la herramienta para obtener el objetivo de la brida. La cinemática inversa considera distintas configuraciones de hombro, codo y muñeca. Entre las soluciones válidas se elige una cercana a la configuración anterior para favorecer la continuidad del movimiento.

## Posiciones o velocidades articulares

En la solución geométrica, la salida ya contiene **posiciones articulares**. Para representar esa postura convertimos los seis ángulos de radianes a grados en la interfaz con RoboDK y actualizamos el robot virtual.

El control cinemático diferencial usa el **Jacobiano referido al TCP**. En ese esquema se calculan velocidades articulares y se integran para obtener posiciones. Son dos formas de obtener el movimiento del brazo. El bloque geométrico puede alimentar por sí mismo la visualización de una pose.

## Comprobación de una pose

1. Fijamos la posición y la orientación deseadas de la boquilla respecto a la base.
2. Calculamos las articulaciones y reconstruimos la pose de la punta con la cinemática directa y la transformación de montaje.
3. Comparamos las coordenadas reconstruidas con la referencia. Para revisar la orientación comparamos también los ejes de ambas poses. Una coincidencia en XYZ por sí sola deja abierta la dirección de salida del material.
4. En RoboDK seleccionamos el TCP del dispensador y la misma referencia usada en Simulink. Así podemos leer la pose en la estación y contrastarla con el cálculo.

Esta prueba permite estudiar una configuración del robot. La continuidad entre configuraciones y el trazo que describe la boquilla se evalúan al recorrer una secuencia completa.
