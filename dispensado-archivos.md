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
| `Cntr_Cin_UR3_RoboDk_1_.slx` | Modelo de Simulink con la secuencia de dos piezas, trayectoria, cinemática y enlace con la estación. |
| `Estacion_Decorado.rdk` | Archivo de estación de RoboDK. |
| `LineaPasteleria_RoboDK.m` | Actualiza el robot, el avance de las piezas y la geometría del cordón. |
| `Preparar_estacion_pasteleria.m` | Coloca el robot y los pasteles en el estado inicial. |
| `Geometria/` | Contiene `Fresa.rdkcadv`, `Cacao.rdkcadv`, `Mesa_y_baliza.rdkcadv` y `Rodillo.rdkcadv`. |

## Preparación

El modelo se guardó con **MATLAB y Simulink R2026a Update 4**. La comunicación requiere RoboDK y su [API oficial para MATLAB](https://robodk.com/doc/en/RoboDK-API-MATLAB-API.html), que incluye `Robolink.m` y `RobolinkItem.m`.

1. Extrae el ZIP y conserva `Geometria` junto a los scripts.
2. Abre la estación en RoboDK. El script busca el robot `UR10e`, la referencia `Estacion_decorado` y un objeto `Banda transportadora` directamente dentro de esa referencia. Conserva esos nombres en el árbol de la estación.
3. En MATLAB, selecciona la carpeta extraída como carpeta actual y agrega al path la carpeta de la API de RoboDK.
4. Ejecuta la preparación de la escena y abre el modelo.

```matlab
% Ajustar la ruta según la instalación de RoboDK.
addpath('C:/RoboDK/Matlab')
which Robolink
which RobolinkItem
Preparar_estacion_pasteleria
open_system('Cntr_Cin_UR3_RoboDk_1_.slx')
```

5. Con la estación abierta, pulsa **Run** en Simulink. El modelo está configurado en modo normal, con paso fijo de 0.1 s y tiempo final de 55 s.

Si se muestra un error al cargar una geometría, comprueba la carpeta `Geometria` y sus cuatro nombres de archivo. Si el mensaje indica que falta la banda, revisa el nombre y la ubicación de la banda en el árbol de RoboDK.
