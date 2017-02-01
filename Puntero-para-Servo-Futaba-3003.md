![](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-horn-01.jpg)

## Repositorio

[Github repo](https://github.com/Obijuan/3D-parts/tree/master/2017-10-21-Servo-pointer-horn)

## Introducción

**Puntero** para colocar en la corona de los servos **Futaba 3003** y saber hacia dónde está apuntando. 

Se han desarrollado para **mover servos** desde la placa con FPGA [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki), y tener una **representación mecánica** de los bits generados en los circuitos digitales de la FPGA. Aunque este puntero es independiente de esta aplicación, y se puede usar con otros propósitos, claro :-)

![](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-horn-02.jpg)

## Características

La pieza está diseñada con la **herramienta libre** [Freecad](http://www.freecadweb.org/)

![](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-horn-03.png)

Se ha creado para conectarse a la **corona circular** que viene por defecto colocada en los Servos **Futaba 3003**

## Moviendo un servo con la Icezum Alhambra

Usaremos [Icestudio](https://github.com/FPGAwars/icestudio) **0.3** (beta3) para hacer un ejemplo "hola mundo" para mover el servo. El ejemplo se encuentra en este fichero: [Servo-pointer-test1.ice](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/test/Servo-pointer-test1.ice)

![](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-horn-04.png)

El circuito hace que el servo se vaya a dos posiciones separadas por 180 grados, según que su entrada sea 0 ó 1. Al apretar el botón se va a una posición, y al soltarlo a otra

## Montaje

Pasos a seguir para el montaje del puntero:

### Paso 1: Componentes necesarios

[[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-mouting-01.jpg|width=500px]]

* Pieza del **puntero** impresa en 3D
* **Corona** circular del servo (Viene con el servo)
* **2 tornillos** rosca chapa (vienen con el servo)

### Paso 2: Colocar la corona del servo en el hueco de la pieza

[[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-mouting-02.jpg|width=500px]]

Asegurarse de que los **taladros** de la pieza y los de la **corona** están **alineado** y que pasa la luz a través de ellos. Esta es la pieza con la corona vista desde el otro lado

[[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-mouting-03.jpg|width=500px]]

### Paso 3: Colocar los dos tornillos y apretarlos ligeramente

Primero ponemos un tornillo y lo apretamos ligeramente hasta que **su punta asome por la parte inferior**. 

[[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-mouting-04.jpg|width=500px]]

Luego repetimos para el segundo. Así es como debe quedar por la **parte inferior**:

[[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-mouting-05.jpg|width=500px]]

Y así la parte superior. Es necesario poner los dos tornillos así para que la **corona quede alineada** y se pueda apretar correctamente en el siguiente paso

[[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-mouting-06.jpg|width=500px]]

### Paso 4: Apretar los tornillos

Ahora que los tornillos están alineados los **apretamos**, hasta que **su cabeza toque la corona del servo**

[[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-mouting-07.jpg|width=500px]]

 Por la **parte superior** sólo veremos las dos cabezas:

[[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-mouting-08.jpg|width=500px]]

Por la parte inferior, los tornillos **sobresalen** un centímetro aproximadamente

[[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-mouting-09.jpg|width=500px]]

### Paso 5: Cortar los sobrantes de los tornillos

Usamos unos **alicantes** para cortar los tornillos y que **sobresalgan** lo menos posible

[[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-mouting-10.jpg|width=500px]]

Los alicates de corte tienen que ser grandes, para ejercer mayor fuerza. **¡Cuidado al cortar!** La parte sobrante saldrá disparada. **Usar unas gafas de protección**

[[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-mouting-11.jpg|width=500px]]

Así queda el puntero con los **dos tornillos cortados**:

[[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-mouting-12.jpg|width=500px]]


### Paso 6: Colocar el puntero en el servo

Ya tenemos nuestro puntero listo. Lo colocamos en el servo y comprobamos que los salientes de los tornillos **no rozan** en ningún momento con el servo. Girar el puntero a izquierda y derecha, con la mano, para asegurarse de que no hay roces

[[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-mouting-13.jpg|width=500px]]

Por último lo ponemos en la posición que necesitemos para la aplicación que vayamos a hacer y **atornillamos** el puntero usando el tornillo del eje del servo. **¡Nuestro servo con puntero está listo!**

[[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-mouting-14.jpg|width=500px]]

## Descargas

| Fichero       | Descripción |
| ------------- |-------------|
| [servo-pointer-horn-1.fcstd](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/servo-pointer-horn-1.fcstd) | Fichero fuente, en **FreeCAD**  |
| [servo-pointer-horn1-2.stl](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/stl/servo-pointer-horn1-2.stl) | Fichero para imprimir. Formato **STL** |
| [servo-pointer-horn-1.step](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/step/servo-pointer-horn-1.step) | Fichero en formato **STEP** |
| [Servo-pointer-test1.ice](https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/test/Servo-pointer-test1.ice) | Ejemplo Hola mundo para probar el servo en Icestudio 0.3-beta3 |

## Vídeos

* **Pruebas del puntero**, moviendo el servo con la FPGA de la Icezum Alhambra (Vídeo de youtube. Pincha en la imagen para ver el vídeo)

[![Click to see the youtube video](http://img.youtube.com/vi/4BtiAzAIcRc/0.jpg)](https://www.youtube.com/watch?v=4BtiAzAIcRc)

## Fotos

| [Album de fotos en Google](https://goo.gl/photos/uCyj3r9qsxbi78S99)   |           |
|------------|----------|
| [[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-picture-1.jpg|width=300px]]     | [[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-picture-2.jpg|width=300px]] | 
| [[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-picture-3.jpg|width=300px]]     | [[https://github.com/Obijuan/3D-parts/raw/master/2017-10-21-Servo-pointer-horn/images/Servo-pointer-picture-4.jpg|width=300px]] | 

## Autor
[Juan González Gómez](https://github.com/Obijuan) (Obijuan)
## Licencia

![](https://github.com/Obijuan/3D-parts/raw/master/2016-1015-Penrose-P2-tiles-box/images/attribution-share-alike-creative-commons-license.png)

Licensed under a  [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)

## Enlaces
* [Pieza en Youmagine](https://www.youmagine.com/designs/futaba-3003-horn-pointer)
* [Freecad](http://www.freecadweb.org/)
* [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki)
* [Alhambra-button](https://github.com/PCBPrints/Alhambra-button/wiki)
* [Soporte para servo Futaba 3003](https://github.com/Obijuan/3D-parts/wiki/Soporte-para-servo-Futaba-3003)

## Noticias
* **01/Feb/2017**: Añadida la pieza a esta wiki


