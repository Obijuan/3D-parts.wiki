![](https://github.com/Obijuan/3D-parts/raw/master/2020-01-08-cherry-buttons/images/pcbprint-cherry-02.png)

## Repositorio

[Github repo](https://github.com/Obijuan/3D-parts/tree/master/2020-01-08-cherry-buttons)

## Introducción

PCBPrint para pruebas con los pulsadores Cherry-mx. Diseñados especialmente para conectarse fácilmente a la tarjeta de desarrollo con FPGA [Alhambra II](https://github.com/FPGAwars/Alhambra-II-FPGA/wiki)

![](https://github.com/Obijuan/3D-parts/raw/master/2020-01-08-cherry-buttons/images/pcbprint-cherry-03.png)

## Características

El PCBPrint está diseñado con [FreeCAD](https://www.freecadweb.org/) 0.19


![](https://github.com/Obijuan/3D-parts/raw/master/2020-01-08-cherry-buttons/images/pcbprint-cherry-04.png)


En este **diagrama explosionado** se pueden ver todas las parte
![](https://github.com/Obijuan/3D-parts/raw/master/2020-01-08-cherry-buttons/images/pcbprint-cherry-05.png)

|  Pieza  |  Descripción |
|---------|--------------|
|  1      | Capuchón de la tecla (keycap) |
|  2      | Pulsador cherry-mx  |
|  3      | PCB imprimible |
|  4      | Conector de 3 pines acodado |
|  5      | Conector hembra de 3 pines |

## Pruebas
Para probar la PCBprint usamos este **escenario**, en el que hay una placa [Alhambra II](https://github.com/FPGAwars/Alhambra-II-FPGA/wiki) con la **PCBPrint-Cherry-mx** conectada al **pin D0**

![](https://github.com/Obijuan/3D-parts/raw/master/2020-01-08-cherry-buttons/images/pcbprint-cherry-12.png)

En la **Alhambra II** cargamos este circuito ([pcbprint-test-01.ice](https://github.com/Obijuan/3D-parts/raw/master/2020-01-08-cherry-buttons/icestudio-test/pcbprint-test-01.ice)), hecho con **Icestudio 0.5.1-nightly**:

![](https://github.com/Obijuan/3D-parts/raw/master/2020-01-08-cherry-buttons/images/pcbprint-cherry-14.png)

Cada vez que se **aprieta el botón** se **enciende el LED0** y se envía la cadena "1\n" por el **puerto serie** para mostrarlo en un [terminal serie web](https://obijuan.github.io/FPGA-WEB-Serial/WebTerm/index.html)

![](https://github.com/Obijuan/3D-parts/raw/master/2020-01-08-cherry-buttons/images/pcbprint-cherry-11.gif)

En este [vídeo de Youtube](https://www.youtube.com/watch?v=98ZIol9Joa0) lo puedes ver con más calidad

## Descargas

| Fichero       | Descripción |
| ------------- |-------------|
| [pcbprint-cherry-mx.FCStd](https://github.com/Obijuan/3D-parts/raw/master/2020-01-08-cherry-buttons/pcbprint-cherry-mx.FCStd) | PCBPrint Cherry-mx . Fichero fuente en **FreeCAD** |
| [pcbprint_cherry.stl](https://github.com/Obijuan/3D-parts/raw/master/2020-01-08-cherry-buttons/stl/pcbprint_cherry.stl) | PCBPrint Cherry-mx. Fichero **STL** |
| [pcbprint-cherry-mx.step](https://github.com/Obijuan/3D-parts/raw/master/2020-01-08-cherry-buttons/step/pcbprint-cherry-mx.step) | PCBPrint + Cherry + Capuchón + conector. Ensamblaje. Formato **STEP** |
| [keycap.FCStd](https://github.com/Obijuan/3D-parts/raw/master/2020-01-08-cherry-buttons/keycap.FCStd) | Capuchón de tecla. Fichero fuente en **FreeCAD** |
| [pcbprint_cherry.stl](https://github.com/Obijuan/3D-parts/raw/master/2020-01-08-cherry-buttons/stl/pcbprint_cherry.stl) | Capuchón de Tecla. Fichero **STL** |
| [pcbprint-test-01.ice](https://github.com/Obijuan/3D-parts/raw/master/2020-01-08-cherry-buttons/icestudio-test/pcbprint-test-01.ice) | Circuito de pruebas para icestudio (0.5.1 Nightly) |

## Fotos

| [Album de fotos (Google fotos)](https://photos.app.goo.gl/tmHXMQYNKXa58xVw7)   |           |
|------------|----------|
| [[https://github.com/Obijuan/3D-parts/raw/master/2020-01-08-cherry-buttons/images/pcbprint-cherry-06.png]]     | [[https://github.com/Obijuan/3D-parts/raw/master/2020-01-08-cherry-buttons/images/pcbprint-cherry-07.png]] |
| [[https://github.com/Obijuan/3D-parts/raw/master/2020-01-08-cherry-buttons/images/pcbprint-cherry-08.png]]     | [[https://github.com/Obijuan/3D-parts/raw/master/2020-01-08-cherry-buttons/images/pcbprint-cherry-09.png]] |
| [[https://github.com/Obijuan/3D-parts/raw/master/2020-01-08-cherry-buttons/images/pcbprint-cherry-10.png]]     |  |

## Autor
[Juan González Gómez](https://github.com/Obijuan) (Obijuan)

## Licencia

![](https://github.com/Obijuan/3D-parts/raw/master/2016-1015-Penrose-P2-tiles-box/images/attribution-share-alike-creative-commons-license.png)

Licensed under a  [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)

## Enlaces
* [Diseño publicado en Prusaprinters.org](https://www.prusaprinters.org/prints/18847-pcbprint-cherry-mx-switch)
* [Freecad](https://www.freecadweb.org/)

## Noticias
* **26/Enero/2020**: Añadida la pieza a esta wiki



