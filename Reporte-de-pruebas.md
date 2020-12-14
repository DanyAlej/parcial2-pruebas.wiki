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

***

Mutante: 1000

Forma de replicar: Ingresa a la aplicación e intenta ingresar a la pestaña statistics y la aplicación se cerrará de forma inesperada.
<div class="row">
<img src="https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/img/vrt1000_1.png" width="200" style="margin-right: 80px;">
<img src="https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/img/vrt1000.png" width="200" style="margin-right: 80px;">
<img src="https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/img/mutant1000.png" width="200" style="margin-right: 80px;">
</div>


Mutante: 1110

Forma de replicar: Ingresa a la aplicación e intenta ingresar a la pestaña Vehicles y podrá visualizar el error.
<div class="row">
<img src="https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/img/vrt1110_1.png" width="200" style="margin-right: 80px;">
<img src="https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/img/vrt1110.png" width="200" style="margin-right: 80px;">
<img src="https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/img/mutant1110.png" width="200" style="margin-right: 80px;">
</div>

Mutante: 1220

Forma de replicar: Ingresa a la aplicación e intenta añadir un nuevo registro en la pestaña Fillup. Al momento de presionar en el botón Save Fillup se cerrará la aplicación inesperadamente. Además, en este mismo mutante si intenta ingresar a la pestaña Statistics la aplicación se cerrará inesperadamente.
<div class="row">
<img src="https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/img/vrt1220_1.png" width="200" style="margin-right: 80px;">
<img src="https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/img/vrt1000.png" width="200" style="margin-right: 80px;">
<img src="https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/img/mutant1220_1000Estatistics.png" width="200" style="margin-right: 80px;">
</div>

Mutante: 1400

Forma de replicar: Ingresa a la aplicación y esta inmediatamente se cerrará.
<div class="row">
<img src="https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/img/vrt1400_1.png" width="200" style="margin-right: 80px;">
<img src="https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/img/vrt1000.png" width="200" style="margin-right: 80px;">
<img src="https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/img/mutant1400.png" width="200" style="margin-right: 80px;">
</div>

Mutante: 1650

Forma de replicar: Ingresa a la aplicación y verá que los nombres de las pestañas no se encuentran ahí.
<div class="row">
<img src="https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/img/vrt1650_1.png" width="200" style="margin-right: 80px;">
<img src="https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/img/vrt1650.png" width="200" style="margin-right: 80px;">
<img src="https://github.com/DanyAlej/parcial2-pruebas/blob/main/images/img/mutant1650.png" width="200" style="margin-right: 80px;">
</div>

## Código de ejecución

Para ejecutar las pruebas VRT, utilizamos adb para la automatización de las acciones. Para esto, definimos diferentes tipos de gestos (o comandos) y creamos una lista organizada de los pasos a seguir.
```javascript
const vrtInicialCommands = [
  {
    type: Types.Tap,
    content: '134 302',
  },
  {
    type: Types.Screenshot,
    content: fillupScreenName,
  },
  {
    type: Types.Pull,
    content: fillupScreenName,
  },
  {
    type: Types.Tap,
    content: '398 302',
  },
  {
    type: Types.Screenshot,
    content: historyScreenName,
  },
  {
    type: Types.Pull,
    content: historyScreenName,
  },
  {
    type: Types.Tap,
    content: '704 302',
  },
  {
    type: Types.Screenshot,
    content: statisticsScreenName,
  },
  {
    type: Types.Pull,
    content: statisticsScreenName,
  },
  {
    type: Types.Tap,
    content: '895 302',
  },
  {
    type: Types.Screenshot,
    content: vehiclesScreenName,
  },
  {
    type: Types.Pull,
    content: vehiclesScreenName,
  },
  {
    type: Types.Tap,
    content: '249 458',
  },
  {
    type: Types.Screenshot,
    content: vehicleDetailScreenName,
  },
  {
    type: Types.Pull,
    content: vehicleDetailScreenName,
  },
  {
    type: Types.Tap,
    content: '259 2229',
  },
  {
    type: Types.Tap,
    content: '457 2078',
  },
]
```

Una función `buildCommands` construye los comandos completos y los ejecuta.

```javascript
function buildCommands(commands, res, path) {
  commands.reverse()

  let execCommands = []

  for (let i = 0; i < commands.length; i++) {
    const command = commands[i]
    let execCommand = 'adb'

    switch (command.type) {
      case Types.Tap:
        execCommand += ' shell input tap ' + command.content
        break

      case Types.Screenshot:
        execCommand += ' shell screencap -p /sdcard/' + command.content
        break

      case Types.Pull:
        execCommand +=
          ' pull /sdcard/' + command.content + ` ${path}` + command.content
        break
    }

    execCommands.push(execCommand)
  }

  executeCommand(execCommands, res)
}
```

Como se puede ver, utilizamos gestos de tap y screenshot para poder hacer las pruebas de VRT. Finalmente, sólo faltaba hacer la comparación:

```javascript
compareImages(
        fs.readFileSync(
          `/Users/andresdonoso/Desktop/final/images/original/${image}`
        ),
        fs.readFileSync(
          `/Users/andresdonoso/Desktop/final/images/mutants/mutant${i}/${image}`
        )
      )
        .then((data) => {
          fs.writeFileSync(`images/vrt/mutant${i}/${image}`, data.getBuffer())

          res.send('Done')
        })
        .catch((error) => {
          console.error(error)
        })
```

***
Otra forma de realizar VRT sobre los mutantes fue usando el siguiente script cada vez que se instalaba un nuevo mutante. Este Script se ejecutaba usando la herramienta construida en el curso, que a su vez realizaba la comparación con las imágenes base:
```
@echo off

echo Start
cd C:\Users\teo-1\AppData\Local\Android\Sdk\platform-tools
set folder=C:\Users\teo-1\Desktop\MISO4208-Proyecto\nuevoBackend\backend\utils\mod_images
adb shell monkey -p com.evancharlton.mileage -c android.intent.category.LAUNCHER 1
ping -n 2 127.0.0.1 > nul
adb shell screencap /sdcard/screen.png
adb pull /sdcard/screen.png %folder%\vrt1.png

adb shell input tap 805 2096
ping -n 2 127.0.0.1 > nul
adb shell input tap 805 2096
adb shell screencap /sdcard/screen.png
adb pull /sdcard/screen.png %folder%\vrt2.png

adb shell input tap 189 425
adb shell input text 100
adb shell input tap 720 425
adb shell input text 1
adb shell input tap 189 562
adb shell input text 1
adb input keyevent 4
adb shell screencap /sdcard/screen.png
adb pull /sdcard/screen.png %folder%\vrt3.png
adb shell input tap 570 2162
ping -n 2 127.0.0.1 > nul
adb shell screencap /sdcard/screen.png
adb pull /sdcard/screen.png %folder%\vrt4.png

adb shell input tap 670 172
ping -n 2 127.0.0.1 > nul
adb shell screencap /sdcard/screen.png
adb pull /sdcard/screen.png %folder%\vrt5.png

adb shell input swipe 488 1860 488 600 200
ping -n 2 127.0.0.1 > nul
adb shell screencap /sdcard/screen.png
adb pull /sdcard/screen.png %folder%\vrt6.png

adb shell input tap 940 182
ping -n 2 127.0.0.1 > nul
adb shell screencap /sdcard/screen.png
adb pull /sdcard/screen.png %folder%\vrt7.png

echo End

exit

```