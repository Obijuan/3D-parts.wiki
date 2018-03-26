![](https://github.com/Obijuan/3D-parts/raw/master/2018-03-24-Servo-SM-430R-support/images/servo-support-1.jpg)

## Repositorio

[Github repo](https://github.com/Obijuan/3D-parts/tree/master/2018-03-24-Servo-SM-430R-support)

## Introducción

Soporte para fijar los servos de **rotación continua** **SM 4303R** a un tablero de **corcho**, mediante **chinchetas**, en posición vertical. Es muy útil para hacer pruebas. Yo los estoy usando para el diseño de circuitos de control de robots educativos con **FPGAs libres**


![](https://github.com/Obijuan/3D-parts/raw/master/2018-03-24-Servo-SM-430R-support/images/servo-support-2.jpg)

## Características

El soporte está diseñado con [FreeCAD](https://www.freecadweb.org/) 0.17. El servo se inserta mediante **presión**. La parte interior del soporte está hecha en **cuña**, de forma que a medida que se profundiza las paredes se estrechan, para que quede **perfectamente ajustado**, sin tener que usar tornillos para su fijación 


![](https://github.com/Obijuan/3D-parts/raw/1aac0d9036bd18e8675b441800f78f2b857b25f2/2017-03-20-Servo-position-dashboard/images/servobit-dashboard-03.png)

Además, se pueden añadir más piezas para tener el **Servobit completo**:

![](https://github.com/Obijuan/3D-parts/raw/master/2017-03-20-Servo-position-dashboard/images/servobit-dashboard-04.png)

|  Pieza  |  Descripción |
|---------|--------------|
|  1      |  [Puntero para servo](https://github.com/Obijuan/3D-parts/wiki/Puntero-para-Servo-Futaba-3003) |
|  2      | Chincheta americana (opcional) |
|  3      | [Servo pins](https://github.com/Obijuan/3D-parts/wiki/Servo-pins-para-Futaba-3003)
|  4      | Chincheta de cabeza plana (opcional) |
|  5      | Tablero indicador impreso |
|  6      | Servo Futaba 3003 |
|  7      | [Soporte para Servo](https://github.com/Obijuan/3D-parts/wiki/Soporte-para-servo-Futaba-3003) |

## Probando el tablero

El tablero se puede probar con [este circuito en icestudio 0.3-rc1](https://github.com/Obijuan/3D-parts/raw/master/2017-03-20-Servo-position-dashboard/test/servobit-test1.ice)

![](https://github.com/Obijuan/3D-parts/raw/master/2017-03-20-Servo-position-dashboard/images/servobit-test1.png)


En esta foto se está probando en una [Icezum Alhambra v1.1](https://github.com/FPGAwars/icezum/wiki), a la que se le ha conectado una placa [Alhambra-button](https://github.com/PCBPrints/Alhambra-button/wiki) con un pulsador externo. Cada vez que se apriete el **pulsador**, el servo **cambiará de posición**, alternando entre 0 y 1

![](https://github.com/Obijuan/3D-parts/raw/master/2017-03-20-Servo-position-dashboard/images/servobit-dashboard-05.jpg)

## Instrucciones de montaje

Para el montaje del servobit completo, hay que seguir **los siguientes pasos**:

### Paso 1: Componentes necesarios

![](https://github.com/Obijuan/3D-parts/raw/master/2017-03-20-Servo-position-dashboard/images/servobit-dashboard-mounting-01.jpg)

Será necesario un **Servo Futaba 3003** y las siguientes **piezas impresas**: [tablero](https://github.com/Obijuan/3D-parts/raw/master/2017-03-20-Servo-position-dashboard/stl/servo-position-dashboard.stl), [soporte](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-support/stl/servo-support.stl), [puntero](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/stl/servo-pointer-horn1-2.stl) y [clavijas de agarre](https://github.com/Obijuan/3D-parts/raw/master/2017-02-12-Servo-pins/stl/Servo-pin-2.stl) (servo clips). Opcionalmente dos chinchetas, bien de cabeza plana o americanas

### Paso 2: Colocar el tablero indicador en el servo

![](https://github.com/Obijuan/3D-parts/raw/master/2017-03-20-Servo-position-dashboard/images/servobit-dashboard-mounting-02.jpg)

Colocar el panel sobre el servo, como se indica en la imagen

![](https://github.com/Obijuan/3D-parts/raw/master/2017-03-20-Servo-position-dashboard/images/servobit-dashboard-mounting-03.jpg)

Colocar las **clavijas impresas** ([Servo pins](https://github.com/Obijuan/3D-parts/wiki/Servo-pins-para-Futaba-3003)) para amarrar el tablero al servo. 

![](https://github.com/Obijuan/3D-parts/raw/master/2017-03-20-Servo-position-dashboard/images/servobit-dashboard-mounting-04.jpg)

Simplemente hay que ejercer presión sobre su base hasta que sobresalgan por la parte inferior. Se deberá oir un *clac* cuando entren

### Paso 3: Añadir el soporte del servo

![](https://github.com/Obijuan/3D-parts/raw/master/2017-03-20-Servo-position-dashboard/images/servobit-dashboard-mounting-05.jpg)

Colocamos el servo encima del soporte y presionamos ligeramente

![](https://github.com/Obijuan/3D-parts/raw/master/2017-03-20-Servo-position-dashboard/images/servobit-dashboard-mounting-06.jpg)

### Paso 4: Colocar las chinchetas indicadoras (opcional)

Opcionalmente se pueden colocar **chinchetas** para marchas las posiciones 0 y 1. Las chinchetas de **cabeza** plana se colocan en los **agujeros centrales**, pero si son **americanas** (con la cabeza saliente) se colocan en los **agujeros de los extremos** (para que no choquen con el puntero)

![](https://github.com/Obijuan/3D-parts/raw/master/2017-03-20-Servo-position-dashboard/images/servobit-dashboard-mounting-07.jpg)

### Paso 5: Colocar el puntero

Finalmente **colocamos el punter**o que indica la posición actual del servo. Es necesario que el eje del servo se mueva **en sentido horario hasta el tope**, y en esa posición se coloque el puntero apuntando hacia la derecha, marcando la posición 0

![](https://github.com/Obijuan/3D-parts/raw/master/2017-03-20-Servo-position-dashboard/images/servobit-dashboard-mounting-08.jpg)

## Descargas

| Fichero       | Descripción |
| ------------- |-------------|
| [Servo-position-dashboard.fcstd](https://github.com/Obijuan/3D-parts/raw/master/2017-03-20-Servo-position-dashboard/Servo-position-dashboard.fcstd) |  Pieza, ensamblaje y despiece. Fichero fuente en **FreeCAD** |
| [servo-position-dashboard.stl](https://github.com/Obijuan/3D-parts/raw/master/2017-03-20-Servo-position-dashboard/stl/servo-position-dashboard.stl) | Pieza para imprimir. Fichero **STL** |
| [servo-position-dashboard.step](https://github.com/Obijuan/3D-parts/raw/master/2017-03-20-Servo-position-dashboard/step/servo-position-dashboard.step) | Pieza. Formato **STEP** |
| [servo-position-dashboard-assembly.step](https://github.com/Obijuan/3D-parts/raw/master/2017-03-20-Servo-position-dashboard/step/servo-position-dashboard-assembly.step) | Ensamblaje. Formato **STEP** |


## Vídeo

[![Click to see the youtube video](http://img.youtube.com/vi/wZMCaF08eYA/0.jpg)](https://www.youtube.com/watch?v=wZMCaF08eYA)


## Fotos

| [Album de fotos en Google](https://goo.gl/photos/N2GMH4kgggnvaQ5t6)   |           |
|------------|----------|
| [[https://github.com/Obijuan/3D-parts/raw/master/2017-03-20-Servo-position-dashboard/images/Servo-position-dasboard-01.png|width=300px]]     | [[https://github.com/Obijuan/3D-parts/raw/master/2017-03-20-Servo-position-dashboard/images/Servo-position-dasboard-04.png|width=300px]] |
| [[https://github.com/Obijuan/3D-parts/raw/master/2017-03-20-Servo-position-dashboard/images/Servo-position-dasboard-09.png|width=300px]]     | [[https://github.com/Obijuan/3D-parts/raw/master/2017-03-20-Servo-position-dashboard/images/Servo-position-dasboard-10.png|width=300px]] |

## Autor
[Juan González Gómez](https://github.com/Obijuan) (Obijuan)

## Licencia

![](https://github.com/Obijuan/3D-parts/raw/master/2016-1015-Penrose-P2-tiles-box/images/attribution-share-alike-creative-commons-license.png)

Licensed under a  [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)

## Enlaces
* [Pieza en Youmagine](https://www.youmagine.com/designs/servo-binary-position-dashboard)
* [Freecad](https://www.freecadweb.org/)

## Noticias
* **26/Marzo/2017**: Añadida la pieza a esta wiki



