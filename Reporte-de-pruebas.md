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

## Código de ejecución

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