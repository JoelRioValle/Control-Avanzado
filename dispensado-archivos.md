---
layout: default
title: "Archivos y puesta en marcha"
parent: "Dispensado con UR10e"
nav_order: 5
permalink: /dispensado/archivos/
---

# Archivos y puesta en marcha

<p><a class="btn btn-primary" href="{{ '/assets/dispensado/Simulacion_Dispensado_UR10e.zip' | relative_url }}">Descargar simulación del UR10e · ZIP</a></p>

| Archivo | Función |
|---|---|
| `UR10e_Pasteles.slx` | Modelo de Simulink con planificación del ciclo, control cinemático, comprobación del TCP y conexión con RoboDK. |
| `Estacion_Decorado.rdk` | Estación de RoboDK con el montaje de decorado. |
| `LineaPasteleria_RoboDK.m` | Actualiza el robot, el avance de las piezas y la geometría del cordón. |
| `Preparar_estacion_pasteleria.m` | Coloca el robot y los pasteles en el estado inicial. |
| `Geometria/` | Contiene `Fresa.rdkcadv`, `Cacao.rdkcadv`, `Mesa_y_baliza.rdkcadv` y `Rodillo.rdkcadv`. |

## Preparación

El modelo se guardó con **MATLAB y Simulink R2026a Update 4**. La comunicación requiere RoboDK y su [API para MATLAB](https://robodk.com/doc/en/RoboDK-API-MATLAB-API.html), que incluye `Robolink.m` y `RobolinkItem.m`.

1. Extrae el ZIP y conserva `Geometria` junto a los scripts.
2. Abre `Estacion_Decorado.rdk` en RoboDK. El script utiliza el robot `UR10e`, la referencia `Estacion_decorado` y el objeto `Banda transportadora` dentro de esa referencia.
3. En MATLAB, selecciona la carpeta extraída como carpeta actual y agrega al path la carpeta de la API de RoboDK.
4. Ejecuta la preparación de la escena y abre el modelo.

```matlab
% Ajustar la ruta según la instalación de RoboDK.
addpath('C:/RoboDK/Matlab')
which Robolink
which RobolinkItem
Preparar_estacion_pasteleria
open_system('UR10e_Pasteles.slx')
```

## Ejecutar el ciclo de decorado

1. Deja **Prueba de punto fijo** en **0**.
2. Selecciona la **entrada superior** del **Manual Switch** para enviar los ángulos de la inversa a RoboDK.
3. Cambia **Stop Time** de **10** a **55 s**. El paso fijo del modelo es de 0.1 s.
4. Con la estación abierta, pulsa **Run** en Simulink.

Para ensayar la convergencia a la primera esquina, selecciona **Prueba de punto fijo** en **1**, la **entrada inferior** del **Manual Switch** y **10 s** de tiempo final. Los alcances de convergencia y error de la [rama de control cinemático](dispensado-cinematica.md) muestran cómo se acerca el TCP a la referencia.

Si se muestra un error al cargar una geometría, comprueba la carpeta `Geometria` y sus cuatro nombres de archivo. Si el mensaje indica que falta la banda, revisa el nombre y la ubicación de la banda en el árbol de RoboDK.
