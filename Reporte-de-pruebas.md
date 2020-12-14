# Reporte

# Pruebas VRT
**Importante: Estas pruebas se ejecutaron sobre un Pixel 4 con API level 30.**

Ejecutando un script de VRT sobre las pantallas de la app, logramos encontrar un error de ejecución en algunos mutantes. A continuación mostramos los resultados del VRT.

| Original  | Mutante  | Resultado VRT |
|:-:|:-:|:-:|
|  ![Original fillip](https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/original/fillup_screen.png) | ![Mutante fillip](https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/mutant/fillup_screen.png)  |  ![VRT fillip](https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/vrt/fillup_screen.png) |
| ![Original history](https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/original/history_screen_1.png)  | ![Mutante history](https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/mutant/history_screen_1.png)  |  ![VRT history](https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/vrt/history_screen_1.png) |
| ![Original statistics](https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/original/statistics_screen.png) |![Mutant statistics](https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/mutant/statistics_screen.png)  |![VRT statistics](https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/vrt/statistics_screen.png)  |

Dado que los apks dejaron de funcionar en el tab statistics, el resto de las imágenes saldrán con error. Esto ocurrió en los mutantes 1,2,3 y 4.