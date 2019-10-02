## Metodología

### Diagrama de conexión del SOLINDAR

A continuación se muestra el diagrama de conexión del proyecto:

![Diagrama de conexión](parte_I/anteproyecto/images/DiagramaConexion.png)
*Figura X. Diagrama de conexión del sistema SOLINDAR*

Como se puede apreciar el microcontrolador se encarga de controlar el motor de paso y el trigger del sensor de sonido, y de procesar las señales de ambos sensores para luego enviar la información digitalizada y procesada a través del módulo bluetooth hacia la computadora, la cual mostrara la información del mapeo del entorno al usuario a través de una interfaz gráfica.

Vale la pena destacar la presencia de circuitos intermedios entre los módulos, los cuales se encargan de acondicionar la señal en el caso de los sensores y de permitir el control del motor de paso en el caso del circuito entre el motor y el microcontrolador.

### Medición de la posición angular del motor de paso

Para medir la posición angular del motor de paso se empleará un contador, el cual se incrementará cada vez que el microcontrolador le dé la señal al motor de paso de ir al siguiente paso. Luego sabiendo el recorrido angular de cada paso se calculará la posición angular relativa del motor con respecto a una línea de referencia. En el caso de que se requiera cambiar la referencia, simplemente se cambiará el lugar de la línea de referencia al lugar deseado, se moverá el motor hasta esa posición y se le hará _reset_ al contador del microcontrolador.

### Medición y procesamiento de las señales provenientes de los sensores

Para ambos sensores se emplearán circuitos de acondicionamiento para adecuar su señal de salida al microcontrolador. En el caso del sensor infrarrojo, su señal irá al DAC del microcontrolador para su digitalización, mientras que en el caso del sensor ultrasonido irá a la entrada digital del microcontrolador por ser ya una señal digital.

Luego de obtener digitalmente ambas señales, se dará la opción de acitvar o no (mediante la interfaz gráfica) un filtro digital, el cual consistirá básicamente en obtener el promedio de las muestras recibidas.

### Protocolo de comunicación

Se muestra a continuación el diagrama del protocolo de comunicación a utilizar:

![Diagrama de Protocolo de comunicación](parte_I/anteproyecto/images/ProtocoloCom.png)
*Figura X. Protocolo de comunicación*

Como se puede apreciar en la figura X, el dato a transmitir hacia la PC consta de 4 bytes, el cual se transmite en paquetes de 1 byte. El encabezado del protocolo de comunicación a utilizar se basa en la presencia de dos 0 al inicio del paquete para indicar que es el primero del grupo o un 1 para indicar que no lo es. La existencia de 2 bits de encabezado en el primer segmento se debe a que no son necesarios más bits para garantizar la correcta transmisión de los datos, por lo cual se asignó el sobrante al encabezado.

Se asignaron 6 bits para medir la posición angular del motor debido a que como el motor de paso es de 42 pasos y se tiene una restricción angular hasta los 270º, la cantidad máxima de pasos que el motor puede tomar son 63 pasos (en el caso de medios pasos), por lo que el uso de 6 bits es suficiente para contarlos todos.

Por otra parte, para el sensor ultrasonido se asignaron 9 bits debido a que la precisión ya es suficiente para procesar correctamente la señal.

En el caso de los bits asignados para el sensor infrarrojo, se eligieron 12 debido a que la resolución máxima del DAC del microcontrolador son 12 bits, por lo que añadir más bits no haría diferencia alguna.


### Interfaz gráfica para la visualización de los datos

La interfaz gráfica sera programada en el lenguaje _python_, usando la librería _PyQt_. Esta librería trata cada elemento de la interfaz como _Widget_, los cuales se asignan a una porción de la ventana de la aplicación y cumplen una determinada función. Este enfoque permite un intuitivo desarrollo de la aplicación, facilitando su realización.

El prototipo de la interfaz consiste en ubicar en la región superior de la interfaz la gráfica a mostrar con su respectiva _toolbar_, para luego añadir botones en la parte inferior que permitan seleccionar las opciones de filtro (activado o desactivado) y el modo de operación (_SONAR_, _LiDAR_ o _FUSIÓN_).

A continuación se muestra un prototipo de la interfaz gráfica:

![Interfaz Gráfica](parte_I/anteproyecto/images/Interfaz.PNG)<br>
*Figura X. Prototipo para la interfaz gráfica*






[Siguiente](https://github.com/USB-EC3883-III-2019/EC3883-G06/wiki/p1_ant_recursos_disponibles)  
[Regresar a HOME](https://github.com/USB-EC3883-III-2019/EC3883-G06/wiki)
