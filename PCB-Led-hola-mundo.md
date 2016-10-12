![](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-04.jpg)

## Repositorio

[Github repo](https://github.com/Obijuan/3D-parts/tree/master/2016-10-11-printable-led-pcb)

## Introducción

**Circuito** con un led "hola mundo" montado sobre **una placa de circuito impresa imprimible en 3D**. Es una idea creada por **Jonathan Bischof**, donde ha redefinido el concepto **PCB** a [Printable Circuit Board](https://www.youmagine.com/designs/ultimaker-heated-bed-mosfet-relay-hack-v2) :-)  

Para explorar esta idea, he comenzado por crear esta **placa con un led "hola mundo"**, se conecta directamente a los **pines G y 13** de las placas [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki), [Arduino Uno](https://www.arduino.cc/en/Main/ArduinoBoardUno), o cualquiera compatible con Arduino.

![](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-2.png)

La placa está dieñada en [FreeCAD](http://www.freecadweb.org/). En la parte inferior tiene una **canaletas** para doblar la patas de los componentes y hacer la soldadura. En la superior, están los **huecos para insertar los componentes**

## Descargas

| Fichero       | Descripción |
| ------------- |-------------|
| [pcb-led.fcstd](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/pcb-led.fcstd) | Fichero fuente, en **FreeCAD**  |
| [pcb-led.stl](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/stl/pcb-led.stl) | PCB para imprimir.  **STL** |
| [pcb-led.step](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/step/pcb-led.step) | PCB. **STEP** |
| [pcb-led-with-components.step](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/step/pcb-led-with-components.step) | PCB con componentes. **STEP** |

## Fotos

| [Album de fotos en G+](https://goo.gl/photos/fY78beWMbkRVQ1nt7)   |           |
|------------|----------|
| [[https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-1.png|width=300px]]     | [[https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-3.png|width=300px]] |      
| [[https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-mounting-08-1.png|width=300px]]     | [[https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-mounting-08-2.jpg|width=300px]] |    
| [[https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-05.jpg|width=300px]]     | [[https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-06.jpg|width=300px]] |   

## Instrucciones de montaje

### Paso 1: Componentes necesarios

![](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-mounting-01.jpg)

Necesitamos los siguientes **componentes**:

* 1 **Resistencia** entre 260ohm - 1K, de 1/4w
* 1 **Led** de 3mm
* **Conector** macho acodado de 2 pines. Paso 2.54mm
* **PCB impreso en 3D** (Fichero pcb-led.stl)
* Una **chincheta**

**Parámetros** usados en las pruebas de impresión de la placa:
* **Altura de capa**: 0.2mm
* **Velocidad**: 40mm/s (Al ser una pieza pequeña, mejor que vaya lento)
* **Laminador**: Cura 15.04.6
* **Impresora**: Prusa i3
* **Tiempo total de impresión**: 5 minutos

### Paso 2: Repasar los taladros con la chincheta

![](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-mounting-02.jpg)

Si observamos la **placa** impresa por la **parte inferior**, vemos la **canaleta** pero **no los taladros**. Esto es porque hay una capa muy fina de plástico (0.2mm) necesaria para que la canaleta se imprima bien. Usaremos una **chincheta** para **repasar estos taladros**

![](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-mounting-02-2.jpg)

Introducimos la **chicheta** por los **taladros de la parte superior** y presionamos ligeramente hasta que atraviese la capa de plástico y aparezca por la **parte inferior**

![](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-mounting-02-3.jpg)

Repetimos la operación con los **6 taladros** que hay. Todos se deben ver desde la parte inferior

### Paso 3: Insertar el conector de 2 pines

![](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-mounting-03-1.jpg)

Introducir el **conector** acodado de 2 pines a **presión**. Se mete con los dedos, sin ejercer demasiada presión. 

![](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-mounting-03-2.jpg)

Los **pines debe sobresalir** por la parte inferior (dentro de la canaleta). Al darle la vuelta el conector no se debería caer. Debe estar empotrado en su hueco

### Paso 4: Insertar el led de 3mm

![](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-mounting-04-1.jpg)

Insertamos el led de 3mm en su hueco. **¡Cuidado con la polaridad!** ¡**La pata más larga** es la que se pone **más cerca del conector**!

![](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-mounting-04-2.png)

En la imagen se ha marcado con un **+** la posición de la **pata más larga**

![](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-mounting-04-3.jpg)

En la parte inferior, abrir las patas del led para que no se salga

### Paso 5: Insertar la resistencia

![](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-mounting-05-1.jpg)

Meter la resistencia en su hueco. Da igual la orientación de las patas

![](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-mounting-05-2.jpg)

En la parte inferior, abrir las patas para que la resistencia no se caiga

![](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-mounting-05-3.jpg)

### Paso 6: Cortar las patas y meterlas en las canaletas

Con unos **alicates de puntas afiladas** se cortan las patas de los componentes, desde la parte inferior. Hay que hacer que tengan una longitud suficiente para llegar con ellas al pin donde van conectadas

![](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-mounting-06-1.jpg)

Doblar las patas para que queden dentro de las canaletas

![](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-mounting-06-2.jpg)

### Paso 7: Dar tres puntos de soldadura

Usa un **soldador** para unir con estaño las patas, en los tres puntos indicados. No tocas las paredes de las canaletas para no derretir el plástico

![](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-mounting-07-1.png)

### Paso 8: ¡Listo! Conectar a la placa

Conectando el circuito en la [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki)

![](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-mounting-08-1.png)

Conexión a una placa [Arduino Uno](https://www.arduino.cc/en/Main/ArduinoBoardUno)

![](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/pcb-led-mounting-08-2.jpg)

## Autor
[Juan González Gómez](https://github.com/Obijuan) (Obijuan)
## Licencia

![](https://github.com/Obijuan/3D-parts/raw/master/2016-10-11-printable-led-pcb/images/attribution-share-alike-creative-commons-license.png)

Licensed under a  [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)

## Créditos 
* [Jonathan Bischof](https://www.youmagine.com/jonnybischof/designs) es el creador de la idea de hacer placas de circuito impreso con la impresora 3D ¡Gracias!

## Enlaces
* [Pieza en Youmagine](https://www.youmagine.com/designs/hello-world-led-3d-printable-board)
* [Freecad](http://www.freecadweb.org/)
* [Printable Circuit Board](https://www.youmagine.com/designs/ultimaker-heated-bed-mosfet-relay-hack-v2), by Jonathan Bischof
* [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki)
* [Arduino Uno](https://www.arduino.cc/en/Main/ArduinoBoardUno)

## Noticias
* **12/Oct/2016**: Añadida la pieza a esta wiki




