## Descripción de la aplicación Mileage:

Mileage es una aplicación que te permite hacer seguimiento a los costos de la gasolina y su rendimiento en tu automóvil. A través de reportes personales puedes agregar la información de cada vez que llenes el tanque de tu carro. La aplicación guardará el histórico de las llenadas de tanque y además te dará estadísticas útiles sobre el rendimiento de tu automóvil, como cada cuanto haz tenido que ir a la gasolinera, costos promedio, costo por km y mucho más.

## Estrategia de pruebas:

Se considera que para probar la aplicación se tendrá un costo de 8 horas/persona teniendo en cuenta la exploración inicial de todas las posibles interfaces encontradas GUI. 
Estas pruebas serán E2E.

## Presupuesto de pruebas:

Infraestructura disponible

Para las pruebas se cuenta con el dispositivo de las siguientes características:<br/>
1.
| Característica      | Descripción                                                                 |
|---------------------|-----------------------------------------------------------------------------|
| Operating System    | macOS Mojave version 10.14.5 |
| System Model        | MacBook Pro (13-inch, 2019, Two Thunderbolt 3 ports)                                                           
| Processor           | 1.4 GHz Intel Core i5                  |
| Memory              | 8 GB 2133 MHz LPDDR3                                                              |
| Graphics    | Intel Iris Plus Graphics 645 1536 MB                                              |

2.
| Característica      | Descripción                                                                 |
|---------------------|-----------------------------------------------------------------------------|
| Operating System    | Android 27 |
| System Model        | Motorola Moto One 4GB de RAM 
| Processor           | Snapdragon 625 2GHz                 |
| Memory              | 3 GB 2133 MHz LPDDR3                                                              |

3. 
| Característica      | Descripción                                                                 |
|---------------------|-----------------------------------------------------------------------------|
| Operating System    | Windows 10     |
| System Model        | Asus Pro B9440UA
| Processor           | Intel Core i7                |
| Memory              | 16 GB                                                              |

## Herramientas usadas:

* Cucumber version 2.99.0
* calabash-android version 0.9.8
* json version 1.8.6
* rubyzip version 1.2.1
* Resemble.js version 3.2.4
* Python3
* Herramientas del Android SDK

## Consideraciones:

Es de suma importancia realizar las pruebas con las APK firmadas haciendo uso de los scripts signAPKs.bat y signAPKs.py como tener un emulador con la segunda versión disponible de Android Oreo

## Funcionalidades a probar:

En el Marco de las pruebas E2E creamos los siguientes features a probar (después de cada pantalla se toma una captura de pantalla y crean los logs con el objetivo de realizar VRT):

* Fillup: Se realizaron más de 20 steps en cinco escenarios, estos haciendo uso de los predefined steps de cucumber prueban los diferentes cálculos de el formulario, también hacen verificaciones de que si se ingresan datos inválidos las correspondientes alertas sean observadas por el usuario.
Ver: fillup.feature
* History: Se comprueba que todos los casos agregados en fillup se encuentren correctamente en history y ademas se ingresa a cada uno de ellos y se verifica que todos los datos estén correctamente mostrados.
También se intento borrar cada transacción para verificar que esa funcionalidad estuviese bien.
* Statistics: Hemos probado que las estadísticas se muestren correctamente y que sean correctas.
* Vehicles: Cambiamos el vehículo por default y verificamos que todos los fields estén correctos y que los cambios se efectúen.