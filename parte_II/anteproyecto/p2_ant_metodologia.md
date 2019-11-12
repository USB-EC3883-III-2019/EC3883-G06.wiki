## Metodología

### Estructura de conexión

A continuación se muestra un esquema de la esctructa a ser usada para lograr la comunicación entre las torres:

![Estructura de comunicación](parte_II/anteproyecto/images/Estructura_de_comunicacion.png)
*Figura 1. Estructura de conexión entre las distintas torres*

Tal como se puede ver en la imagen 1, solo una de las torres actuará como maestro y será el que envíe el mensaje inicial. Luego, las torres esclavo recibirán y reenviarán el mensaje a otra torre hasta llegar a la torre maestro de nuevo. Vale la pena destacar que el transmisor podrá moverse mediante el uso de un motor de paso, mientras que el receptor permanecerá fijo en una posición, con el propósito de que siempre se tenga el conocimiento de hacia qué dirección debe transmitirse el haz para llegar a la torre respectiva.

### Protocolo de comunicación

En la siguiente imagen se muestra el esquema del protocolo de comunicación a utilizar:

![Protocolo de comunicación](parte_II/anteproyecto/images/Protocolo_de_Comunicacion2.png)
*Figura 2. Protocolo de comunicación*

Al igual que se puede observar en la figura 2, el protocolo de comunicación consiste en 4 bytes, en los cuales será envíado el mensaje en los dos primeros bytes y las zonas en los bytes 3 y 4. La zona 1 y el bit de maestro/esclavo solo serán enviados desde la PC hacia el microcontrolador (para indicarle la primera zona adonde se debe enviar el mensaje y su modo de operación), por lo que no serán enviados al resto de los microcontroladores. La zona 1 y el bit maestro/esclavo serán sustuidos por ceros una vez el microcontrolador detecte la zona a la cual debe enviar el mensaje y su modo. Es importante aclarar que los encabezados fueron escogidos de esa manera para evitar problemas de sincronización a nivel de capa física una vez que se envíe la señal a través del infrarrojo.

### Esquema de conexión

En la siguiente figura se muestra el esquema de conexión de todos los componentes del proyecto:

![Esquema de conexión](parte_II/anteproyecto/images/Esquema_de_conexion.png)
*Figura 3. Esquema de conexión*

### Circuitos de acondicionamiento.

  Los detalles de los circuitos de acondicionamiento aun están por definirse. Sin embargo, se plantea lo siguiente:

  - **Acondicionamiento para el sensor IR:**  se requerirá filtrar la señal con una frecuencia de corte de 10Hz, lo cual se puede implementar mediante un filtro pasabajo pasivo y un seguidor de voltaje con OpAm.
  - **Acondicionamiento para el sensor de ultrasonido**: debido a que la salida es TTL 5V, es necesario atenuar la señal hasta 3V. Esto se puede lograr mediante un simple divisor de voltaje.
  - **Acondicionamiento transmisor IR**: el transmisor consiste en un simple LED IR NTE30047. Se emplea un transistor NPN en régimen corte-saturación con el transmisor en el colector. La señal modulada se aplica en la base del transistor, de modo que el transmisor reproduzca la secuencia de pulsos digitales deseados. Las resistencias de la base y el colector de calculan de tal manera que el transistor siempre opera en corte-saturación y la corriente sea inferior a 150mA (máximo soportada por el transmisor).
  - **Acondicionamiento receptor IR**: el receptor TSOP1136 implementa en el integrado todo el circuito de acondicionamiento necesario, de modo que simplemente se requiere una resistencia entre los pines de salida y tierra para obtener los pulsos digitales. Dicha resistencia se escoge de un valor de 120k ohms.

### Estructura del firmware.

-  **Medición de la posición angular del motor de paso**

Para medir la posición angular del motor de paso se empleará un contador, el cual se incrementará cada vez que el microcontrolador le dé la señal al motor de paso de ir al siguiente paso. Luego sabiendo el recorrido angular de cada paso se calculará la posición angular relativa del motor con respecto a una línea de referencia. En el caso de que se requiera cambiar la referencia, simplemente se cambiará el lugar de la línea de referencia al lugar deseado, se moverá el motor hasta esa posición y se le hará _reset_ al contador del microcontrolador.

- **Medición y procesamiento de las señales provenientes de los transductores de distancia**

Para ambos sensores se emplearán circuitos de acondicionamiento para adecuar su señal de salida al microcontrolador. En el caso del sensor infrarrojo, su señal irá al DAC del microcontrolador para su digitalización, mientras que en el caso del sensor ultrasonido irá a la entrada digital del microcontrolador por ser ya una señal digital.

- **Recepción y transmisión por infrarrojo:**

Para esto se empleará el módulo de comunicación serial asíncrono del microcontrolador. Esto permitirá condificar la información deseada en bits, siendo necesario asegurar un canal estable mediante los transceivers infrarrojos. La conexión RX-TX se muestra en la próxima figura, siendo en este caso substituido los cables por enlaces infrarrojos. 

![Conexion serial](parte_II/anteproyecto/images/serial_com.PNG)

*Figura 3. Conexión serial entre microcontroladores.*

### Interfaz gráfica para la visualización de los datos

La interfaz gráfica sera programada en el lenguaje _python_, usando la librería _PyQt_. Esta librería trata cada elemento de la interfaz como _Widget_, los cuales se asignan a una porción de la ventana de la aplicación y cumplen una determinada función. Este enfoque permite un intuitivo desarrollo de la aplicación, facilitando su realización.

![Interfaz en PyQt](parte_II/anteproyecto/images/Interface.png)

*Figura 4. Prototipo para la interfaz gráfica*

Como se puede observar en el prototipo de interfaz gráfica se tienen dos "Displays" en los que se mostrarán el mensaje que será enviado y el mensaje que se ha recibido. Además, exite una sección para elegir el modo de operación y otra para designar las zonas a las cuales enviará el mensaje cada una de las torres. Por último, se colocó un botón que debe ser presionado para enviar el mensaje.

[Siguiente](https://github.com/USB-EC3883-III-2019/EC3883-G06/wiki/p2_ant_recursos_disponibles)  
[Regresar a HOME](https://github.com/USB-EC3883-III-2019/EC3883-G06/wiki)
