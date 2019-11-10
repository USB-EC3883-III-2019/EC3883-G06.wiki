## Metodología

### Estructura de conexión

A continuación se muestra un esquema de la esctructa a ser usada para lograr la comunicación entre las torres:

![Estructura de comunicación](parte_II/anteproyecto/images/Estructura_de_comunicacion.png)
*Figura 1. Estructura de conexión entre las distintas torres*

Tal como se puede ver en la imagen 1, solo una de las torres actuará como maestro y será el que envíe el mensaje inicial. Luego, las torres esclavo recibirán y reenviarán el mensaje a otra torre hasta llegar a la torre maestro de nuevo. Vale la pena destacar que el transmisor podrá moverse mediante el uso de un motor de paso, mientras que el receptor permanecerá fijo en una posición, con el propósito de que siempre se tenga el conocimiento de hacia qué dirección debe transmitirse el haz para llegar a la torre respectiva.

### Protocolo de comunicación

En la siguiente imagen se muestra el esquema del protocolo de comunicación a utilizar:

![Protocolo de comunicación de comunicación](parte_II/anteproyecto/images/Protocolo_de_Comunicacion.png)
*Figura 2. Protocolo de comunicación*

Al igual que se puede observar en la figura 2, el protocolo de comunicación consiste en 4 bytes, en los cuales será envíado el mensaje en los dos primeros bytes y las zonas en los bytes 3 y 4. La zona 1 solo será enviada desde la PC hacia el microcontrolador maestro (para indicarle la primera zona adonde se debe enviar el mensaje), por lo que no será enviada al resto de los microcontroladores. La zona 1 será sustuida por ceros una vez el microcontrolador detecte la zona a la cual debe enviar el mensaje. Es importante aclarar que los encabezados fueron escogidos de esa manera para evitar problemas de sincronización a nivel de capa física una vez que se envíe la señal a través del infrarrojo.


[Siguiente](https://github.com/USB-EC3883-III-2019/EC3883-G06/wiki/p2_ant_recursos_disponibles)  
[Regresar a HOME](https://github.com/USB-EC3883-III-2019/EC3883-G06/wiki)
