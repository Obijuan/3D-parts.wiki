![](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/images/board-clamp-01.jpg)

## Repositorio

[Github repo](https://github.com/Obijuan/3D-parts/tree/master/2017-04-04-Board-clamp)

## Introducción

Piezas para **fijar placas** con conector hembra abrochado a un **tablero de corcho, cartón o foam**, y así poder trabajar mejor. Diseñadas en [FreeCAD](https://www.freecadweb.org/)

Las he diseñado para usarlas con los **periféricos** de la placa con FPGA [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki), y poder fijarlos al panel de corcho para hacer pruebas

![](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/images/board-clamp-02.jpg)

## Características

La **pieza básica** tiene un carril central por el que se encaja el **conector hembra abrochado de tres posiciones**

![](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/images/board-clamp-03.png)
![](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/images/board-clamp-04.png)
En los laterales están situados los alojamientos para **2 chinchetas**, que permiten fijar la placa periférica al panel de corcho, cartón o foam

![](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/images/board-clamp-05.png)

La parte inferior es plana, y sólo tiene los **agujeros** para las chinchetas

![](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/images/board-clamp-08.png)

La pieza es **paramétrica**, de forma que se puede indicar **el número de carriles** que lleva: 1, 2, 3... para poder colocar varios periféricos en paralelo

![](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/images/board-clamp-06.png)
![](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/images/board-clamp-07.png)

Los diferentes elementos se muestran en este **diagrama explosionado**

![](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/images/board-clamp-10.png)

| Pieza   | Descripción     |
|---------|-----------------|
|   1     |  Chinchetas    |
|   2     |  Pieza fijadora |
|   3     |  Conector hembra abrochado de 3 posiciones         |
|   4     |  Placa periférica        |
|   5     |  Tablero  |

## Pieza Paramétrica

La pieza es paramétrica. Se puede especificar el número de abrazaderas que se quieren tener, para fijar múltiples placas al panel. Por defecto, están generadas las piezas con 1, 2, 3 y 4 abrazaderas. Para generar una pieza con un número mayor, hay que seguir los siguientes pasos:

### Paso 1: Abrir el fichero con las fuentes de la pieza en FreeCAD

Por defecto, aparecerá una pieza con sólo 1 abrazadera

![](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/images/Board-clamp-parametric-01.png)

### Paso 2: Abrir la hoja de cálculo

Pinchar en el **objeto param** situado en la izquierda, para abrir la hoja de datos con el parámetro que permite cambiar el **número de abrazadoras** (number of clamps)

![](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/images/Board-clamp-parametric-02.png)

### Paso 3: Establecer el nuevo número de abrazaderas

Cambiar el parámetro al número que se quiera. Por ejemplo 10

![](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/images/Board-clamp-parametric-03.png)

Si ahora cambiamos la pestaña para ver la pieza, observamos cómo ha cambiado y tiene 10 abrazaderas

![](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/images/Board-clamp-parametric-04.png)

### Paso 4: Exportar a STL la nueva pieza

Finalmente seleccionamos la pieza pinchando en el objeto **board-clamp-generic-fusion** que se encuentra en la carpeta **src-board-clamp-generic** y la exportamos a formato STL desde el menú Archivo/Exportar

![](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/images/Board-clamp-parametric-05.png)

Ya la tenemos lista para **imprimir**

## Instrucciones

Para usar el fijador de placas seguir las siguientes instrucciones:

### Paso 1: Imprimir la pieza

El primer paso es **seleccionar la pieza** que se quiere: simple, doble, triple... o con N abrazaderas, e imprimirla. En este ejemplo utilizaremos una **pieza simple**, con hueco para una placa

![](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/images/boad-clamp-inst-01.png)

Es importante fijarse en la **muesca** indicada. Hay que colocar la pieza de forma que quede a la izquierda. **Esto es muy importante**


### Paso 2: Preparar el conector

Colocar el **conector** como se indica en la figura, de forma que su **parte trasera** se apoye sobre la parte frontal de la pieza. **¡Muy importante!** La **muesca** tiene que quedar a la izquierda

![](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/images/boad-clamp-inst-02.jpg)

### Paso 3: Insertar el conector

Haremos fuerza para que el conector entre en la abrazadera y se deslice. **Es necesario ejercer presión**, ya que los laterales de la abrazadera tiene que doblarse ligeramente para aprisionar el conector

![](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/images/boad-clamp-inst-03.jpg)

### Paso 4: Conectar la placa

Ahora ya se puede **conectar** la placa al conector

![](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/images/boad-clamp-inst-04.jpg)

### Paso 5: Fijar la pieza al tablero con chinchetas

Y por último se usan **dos chinchetas para fijar** la placa al panel de corcho, cartón o foam. Según la placa conectada, el conector se puede deslizar para estar más o menos saliente

![](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/images/boad-clamp-inst-05.jpg)


## Descargas

| Fichero       | Descripción |
| ------------- |-------------|
| [board-clamp.fcstd](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/board-clamp.fcstd) | Piezas fija-placas. Ensamblaje. Explosionado. Fichero fuente en **FreeCAD** |
| [board-clampx1.stl](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/stl/board-clampx1.stl) |  Pieza fija-placas simple. Fichero **STL** |
| [board-clampx2.stl](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/stl/board-clampx2.stl) | Pieza fija-placas doble. Fichero **STL** |
| [board-clampx3.stl](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/stl/board-clampx3.stl) | Pieza fija-placas. Triple. Fichero **STL** |
| [board-clampx4.stl](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/stl/board-clampx4.stl) | Pieza fija-placas. Cuadruple. Fichero **STL** |
| [board-clampx1.step](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/step/board-clampx1.step) | Pieza fija-placas simple. Fichero **Step** |
| [board-clampx2.step](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/step/board-clampx1.step) | Pieza fija-placas doble. Fichero **Step** |
| [board-clampx3.step](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/step/board-clampx1.step) | Pieza fija-placas triple. Fichero **Step** |
| [board-clampx4.step](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/step/board-clampx1.step) | Pieza fija-placas cuadruple. Fichero **Step** |
| [board-clampx5.step](https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/step/board-clamp-assembly.step) | Ensamblaje. Fichero **Step** |

## Fotos

| [Album de fotos en Google](https://goo.gl/photos/qNpB3kGczGFRE8AD6)   |           |
|------------|----------|
| [[https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/images/board-clamp-11.jpg|width=300px]]     | [[https://github.com/Obijuan/3D-parts/raw/master/2017-04-04-Board-clamp/images/board-clamp-09.png|width=300px]] |
| [[|width=300px]]     | [[|width=300px]] |
| [[|width=300px]]     | [[|width=300px]] |
| [[|width=300px]]     | [[|width=300px]] |


## Autor
[Juan González Gómez](https://github.com/Obijuan) (Obijuan)

## Licencia

![](https://github.com/Obijuan/3D-parts/raw/master/2016-1015-Penrose-P2-tiles-box/images/attribution-share-alike-creative-commons-license.png)

Licensed under a  [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)

## Enlaces
* [Pieza en Youmagine](https://www.youmagine.com/designs/board-clamp)
* [Freecad](https://www.freecadweb.org/)

## Noticias
* **12/Abril/2017**: Añadida la pieza a esta wiki
