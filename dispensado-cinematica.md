---
layout: default
title: "Cinemática en Simulink"
parent: "Dispensado con UR10e"
nav_order: 3
permalink: /dispensado/cinematica/
---

# Cinemática en Simulink

La simulación calcula la secuencia de poses de la boquilla, resuelve los seis ángulos del UR10e y los envía a la estación virtual. El modelo conserva algunas etiquetas de la plantilla UR3. Sus transformaciones, parámetros DH y robot seleccionado en RoboDK corresponden al **UR10e**.

## Recorrido de las señales

| Bloque o función | Entrada | Salida y destino |
|---|---|---|
| `Ciclo_dos_pasteles` | Tiempo global del reloj, en s | `t_local` hacia el planificador y `linea = [t; pieza; avance]` hacia la animación. |
| Planificación de trayectorias | Tiempo local de la pieza | `xd, yd, zd` en m y `Rd` de 3 × 3 hacia la inversa. `bordes` de 8 × 7 en mm hacia la animación. |
| `CI_UR10e_TCP` | Posición y orientación del TCP respecto a la base | Seis posiciones articulares `q` en radianes. |
| Mover robot RoboDK | `q`, `bordes` y `linea` | Convierte `q` a grados y llama a `LineaPasteleria_RoboDK`. |
| `LineaPasteleria_RoboDK` | Ángulos en grados, cordón en mm y avance de banda en m | Actualiza el UR10e, las piezas, el rodillo y el cordón en la estación abierta. |

## Resolución geométrica

Primero despejamos la pose deseada de la brida con la [transformación fija de la herramienta](dispensado-herramienta.md). La inversa usa esa pose y las dimensiones del brazo para calcular el hombro, la muñeca y el codo mediante trigonometría. Los seis ángulos quedan normalizados entre −π y π. La elección de signos en las ecuaciones fija la rama geométrica usada en este recorrido.

La función que mueve el robot convierte los ángulos una vez. El script envía cada posición articular con `setJoints` en el simulador. Las unidades internas del modelo son metros y radianes. Las poses de la estación y el dibujo del cordón se expresan en milímetros.

## Lazo cinemático y comprobación

El modelo conserva en paralelo un control cinemático de posición. Su Jacobiano calcula las velocidades articulares a partir de la velocidad deseada y del error cartesiano. El integrador de esa rama produce las posiciones articulares que recibe la cinemática directa conectada a los alcances `ex`, `ey` y `ez`.

Para comprobar la pose que se envía a RoboDK, aplicamos la cinemática directa al vector de ángulos de **la inversa geométrica** y comparamos el TCP reconstruido con la consigna. Los resultados de esa prueba están en [Demostración y validación](dispensado-resultados.md).
