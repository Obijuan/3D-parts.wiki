![](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-support/images/Servo-support-01.jpg)

## Repositorio

[Github repo](https://github.com/Obijuan/3D-parts/tree/master/2017-10-21-Servo-support)

## Introducción

Soporte para apoyar los servos **Futaba 3003** sobre una mesa y poder posicionar su eje **sin que el servo se mueva o caiga**

Se han desarrollado para **mover servos** desde la placa con FPGA [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki), y tener una **representación mecánica** de los bits generados en los circuitos digitales de la FPGA. Aunque este soporte es independiente de esta aplicación, y se puede usar con otros propósitos, claro :-)

![](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-support/images/Servo-support-02.jpg)

## Características

El soporte tiene las paredes verticales del alojamiento en forma de **cuña**, con una pendiente muy ligera, para que el servo se quede **encajado perfectamente**. Esta es la **sección** de la pieza

![](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-support/images/Servo-support-04.png)

El servo se introduciendo ejerciendo una ligera presión. Una vez encajado, **no se cae** aunque se ponga **boca abajo**

![](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-support/images/Servo-support-05.jpg)

La pieza está diseñada con la **herramienta libre** [Freecad](http://www.freecadweb.org/)

![](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-support/images/Servo-support-03.png)

## Moviendo un servo con la Icezum Alhambra

Usaremos [Icestudio](https://github.com/FPGAwars/icestudio) **0.3** (beta2) para hacer un ejemplo "hola mundo" para mover el servo. El ejemplo se encuentra en este fichero: [servo-support-test1.ice](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-support/test/servo-support-test1.ice)

![](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-support/images/servo-support-test1.png)

El circuito hace que el servo se vaya a dos posiciones separadas por 180 grados, según que su entrada sea 0 ó 1. Al apretar el botón se va a una posición, y al soltarlo a otra


## Descargas

| Fichero       | Descripción |
| ------------- |-------------|
| [servo_support.fcstd](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-support/servo_support.fcstd) | Fichero fuente, en **FreeCAD**  |
| [servo-support.stl](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-support/stl/servo-support.stl) | Fichero para imprimir. Formato **STL** |
| [servo-support.step](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-support/step/servo-support.step) | Fichero en formato **STEP** |
| [servo-support-test1.ice](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-support/test/servo-support-test1.ice) | Ejemplo Hola mundo para probar el servo en Icestudio 0.3-beta2 |

## Vídeos

* Colocando el servo sobre el soporte:

[![Click to see the youtube video](http://img.youtube.com/vi/nDwp1yzsIDE/0.jpg)](https://www.youtube.com/watch?v=nDwp1yzsIDE)

* Pruebas del soporte moviendo el servo con la FPGA de la Icezum Alhambra

[![Click to see the youtube video](http://img.youtube.com/vi/8SKXPA_eghE/0.jpg)](https://www.youtube.com/watch?v=8SKXPA_eghE)

## Fotos

| [Album de fotos en Google](https://goo.gl/photos/ECkkC5wFDqgfm4Vr5)   |           |
|------------|----------|
| [[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-support/images/Servo-support-06.jpg|width=300px]]     | [[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-support/images/Servo-support-07.jpg|width=300px]] | 
| [[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-support/images/Servo-support-08.jpg|width=300px]]     | [[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-support/images/Servo-support-09.jpg|width=300px]] | 
| [[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-support/images/Servo-support-10.jpg|width=300px]]     |  | 

## Autor
[Juan González Gómez](https://github.com/Obijuan) (Obijuan)
## Licencia

![](https://github.com/Obijuan/3D-parts/raw/master/2016-1015-Penrose-P2-tiles-box/images/attribution-share-alike-creative-commons-license.png)

Licensed under a  [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)

## Enlaces
* [Pieza en Youmagine](https://www.youmagine.com/designs/futaba-3003-servo-support)
* [Freecad](http://www.freecadweb.org/)
* [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki)
* [Alhambra-button](https://github.com/PCBPrints/Alhambra-button/wiki)


## Noticias
* **28/Ene/2017**: Añadida la pieza a esta wiki
