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

# Pruebas BDD

**Importante: Estas pruebas se ejecutaron sobre un Pixel 2 con API level 26.**

Las pruebas bdd se hicieron utilizando android-calabash sobre cada uno de los primeros 30 mutantes, sin embargo los scripts se pueden ajustar para correr en cada uno de ellos. Adicionalmente se prueba con mayor detalle la primera tab de la página que es fillup y se ejecuta también pruebas de orientación.

```
Feature: Test Fillup Feature

  Scenario: Save without filling fields
    Then I press button number 3
    Then I take a screenshot named "save_without_filling_fields__end"

  Scenario: Interact with the checkbox
    Then I toggle checkbox number 1
    Then I take a screenshot named "interact_with_the_checkbox__set_checkbox"
    Then I toggle checkbox number 1
    Then I take a screenshot named "interact_with_the_checkbox__unset_checkbox"

  Scenario: Write non numeric characters
    Then I wait for 1.0 seconds
    Then I enter text "-321ßå∂˚¡–ºß123" into field with id "price"
    Then I take a screenshot named "write_non_numeric_characters__write_price"
    Then I enter text "åß9∂º–ç¬  ß29å∂˚¡–ºß123" into field with id "volume"
    Then I take a screenshot named "write_non_numeric_characters__write_volume"
    Then I enter text "=+œå∑ß≈´∂ç®ƒ√†©∫¡™£" into field with id "odometer"
    Then I take a screenshot named "write_non_numeric_characters__write_odometer"

  Scenario: Write zero on editable
    Then I wait for 1.0 seconds
    Then I enter text "000" into field with id "price"
    Then I press button number 3
    Then I take a screenshot named "write_zero_on_editable__write_price"
    Then I enter text "000" into field with id "volume"
    Then I press button number 3
    Then I take a screenshot named "write_zero_on_editable__write_volume"
    Then I enter text "000" into field with id "odometer"
    Then I press button number 3
    Then I take a screenshot named "write_zero_on_editable__write_odometer"

  Scenario: Write good scenario text
    Then I wait for 1.0 seconds
    Then I enter text "23" into field with id "price"
    Then I take a screenshot named "write_good_scenario_text__write_price"
    Then I enter text "49" into field with id "volume"
    Then I take a screenshot named "write_good_scenario_text__write_volume"
    Then I enter text "12" into field with id "odometer"
    Then I take a screenshot named "write_good_scenario_text__write_odometer"
    Then I wait for 1.0 seconds
    Then I press button number 3
    Then I take a screenshot named "write_good_scenario_text__save_1"
    Then I select tab number 1
    Then I wait for 1.0 seconds
    Then I enter text "54" into field with id "price"
    Then I enter text "100" into field with id "volume"
    Then I enter text "14" into field with id "odometer"
    Then I wait for 1.0 seconds
    Then I press button number 3
    Then I take a screenshot named "write_good_scenario_text__save_2"
    
    Then I press list item number 1
    Then I take a screenshot named "write_good_scenario_text__item1"
    Then I press button number 2
    Then I take a screenshot named "write_good_scenario_text__item2"
    Then I press button number 1
    Then I take a screenshot named "write_good_scenario_text__item1_again"
    Then I press back button
    
    Then I select tab number 3
    Then I take a screenshot named "write_good_scenario_text__tab_3"
    Then I touch the "Average fuel economy" text
    Then I take a screenshot named "write_good_scenario_text__no_license"

  Scenario: Write large text
    Then I wait for 1.0 seconds
    Then I enter text "98879898249712372391" into field with id "price"
    Then I take a screenshot named "write_large_text__write_price"
    Then I enter text "98879891284721092831" into field with id "volume"
    Then I take a screenshot named "write_large_text__write_volume"
    Then I enter text "74394723984721092831" into field with id "odometer"
    Then I take a screenshot named "write_large_text__write_odometer"
    Then I wait for 1.0 seconds
    Then I press button number 3
    Then I take a screenshot named "write_large_text__save_1"
    
    Then I select tab number 1
    Then I wait for 1.0 seconds
    Then I enter text "97123743947239847210" into field with id "price"
    Then I enter text "98123743947721092831" into field with id "volume"
    Then I enter text "98879898284721092831" into field with id "odometer"
    Then I wait for 1.0 seconds
    Then I press button number 3
    Then I take a screenshot named "write_large_text__save_2"

    Then I press list item number 1
    Then I take a screenshot named "write_large_text__item1"
    Then I press button number 2
    Then I take a screenshot named "write_large_text__item2"
    Then I press button number 1
    Then I take a screenshot named "write_large_text__item1_again"
    Then I press back button

    Then I select tab number 3
    Then I take a screenshot named "write_large_text__tab_3"
    Then I touch the "Average fuel economy" text
    Then I take a screenshot named "write_large_text__no_license"
```

La automatización  de la herramienta se dio por medio de archivos .bat como runFeatures.bat, killEmulator.bat entre otros. Finalmente, se tiene que dado el poco número de apps se necesita analizar con mayor detenimiento los logs y ejecutar más pruebas sobre los mismos para poder definir el impacto de cada una de las pruebas. 