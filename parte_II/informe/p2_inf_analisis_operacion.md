## Análisis de operación del equipo

El equipo desarrollado consiste en un sistema de transmisión infrarrojo multizonas con dos modos: maestro y esclavo. El modo maestro actúa como el emisor de un mensaje, la torre continua enviando el mensaje indefinidamente hasta que recibe confirmación de recepción. Por otro lado, el modo esclavo actúa como receptor y retransmisor del mensaje: recibe, decodifica y retransmite el mensaje a la siguiente torre en la secuencia, o bien recibe el mensaje. Como interfaz con el usuario se tiene un programa de alto nivel en Python que permite configurar la operación del dispositivo y activar el sistema en un modo dado. Debido a la gran cantidad de tareas que debe ejecutar el controlador, se tiene una máquina de estados con ocho (8) estados que ordena y dicta el orden de ejecución de cada proceso. A continuación se detalla la implementación de cada estado, el hardware empleado y la interfaz con el usuario desarrollado.

### Máquina de estados

La máquina de estados del sistema posee ocho estados los cuales son: read config from PC, set zone, adjust zone, sensors check, send IR, receive IR, send msg PC e IDLE. En la figura (1) puede apreciarse la interrelación entre estados y las banderas empleadas según sea el caso.

![FSM](parte_II/informe/images/ComFun_FSM.png)
*Figura 1: Máquina de estados  del sistema*

- ***Read config from PC:*** este estado permite leer datos enviados por el usuario desde la PC, y configurar el sistema en un modo dado, así como definir el mensaje a enviar. El programa entra en este estado mediante una interrupción por recepción serial en el puerto de comunicación con la computadora. Dicha interrupción posee la máxima prioridad en la FSM, por lo que puede interrumpir cualquier operación para ejecutar una nueva.

- ***Set zone:*** permite ubicar la torre en alguna de las seis zonas definidas. Para ello, el programa mantiene en memoria la posición actual y determina la cantidad de pasos que debe accionar en el motor para posicionarse en el objetivo. Se entra en este estado después de recibir nueva data de configuración de la PC siendo maestro (se prepara para transmitir), o después de recibir data vía infrarrojo y transmitir a la PC siendo esclavo (se posiciona para retransmisión).

- ***Sensors check:*** permite tomar provecho del sonar en la torre para alinearla con el receptor. Para ello toma medidas de distancias en varias posiciones y mediante el estado *adjust zone* desplaza la torre a la posición cuya medición de distancia es menor. Es decir, determina el mínimo local en la posición final. Se entra en este estado siempre después de ubicarse en una zona dada mediante el estado *set zone*.

- ***Adjust zone:*** permite desplazar el motor dos medios pasos en una dirección dada. Se entra en este estado después de *sensors check*. Este estado funciona iterativamente junto con *sensors check*: el anterior determina si el motor debe desplazarse y en que dirección, y este estado ejecuta dicho movimiento.

- ***Send IR:*** permite enviar la data mediante el circuito de transmisión infrarrojo empleado. Para ello entrama la data a transmitir, y emplea un módulo serial del microcontrolador para generar la secuencia binaria RS232 en un pin del dispositivo. Se entra en este estado después de que la torre se ha posicionado correctamente, o posteriormente a una recepción incorrecta en modo master.

- ***Receive IR:*** permite recibir la data vía infrarroja. Decodifica la data y determina si el mensaje recibido es el correcto (modo maestro). Se entra en este estado siempre que ocurra una interrupción de recepción y el estado previo sea *send IR* o *IDLE*.

- ***Send msg to PC:*** permite transmitir un mensaje de un byte a la PC. Se entra en este estado posteriormente de recibir un data vía infrarrojo y el dispositivo esté en modo esclavo o maestro (y se reciba un mensaje válido).

- ***IDLE:*** en este estado el sistema se encuentra en reposo y no realiza ninguna acción. Se encuentra a la espera de alguna interrupción por configuración o recepción infrarroja.

### Hardware empleado.

El proyecto desarrollado involucró las siguientes funciones en hardware:
- ***Transmisión infrarroja:*** emplea un LED infrarrojo NTE30047, el cual recibe una señal modulada mediante una compuerta AND. Dicha señal posee una frecuencia de portadora de 36kH. La moduladora proviene del microcontrolador a 3600 baud.
- ***Recepción infrarroja:*** emplea un receptor infrarrojo TSOP1136, el cual recibe la señal modulada y genera una salida invertida a 3600 baud. Dicha inversión se toma en cuenta en el firmware.
- ***Desplazamiento de la torre:*** la torre se encuentra montada sobre un motor de pasos Airpax con driver ULN2064. El microcontrolador genera la secuencia de pasos necesario para mover dicho motor según la configuración enviada desde la PC.
- ***Medición de la distancia hasta la siguiente torre:*** emplea un sonar DEVANTECH SRF04 el cual es manejado desde el microcontrolador para generar una medición de la distancia a la siguiente torre.

### Interfaz con el usuario.

La interfaz con el usuario permite realizar las siguientes tareas:
- Seleccionar el modo de operación: maestro o esclavo.
- Seleccionar las zonas de la ruta a seguir.
- Definir el mensaje a enviar.
- Visualizar los mensajes recibidos vía infrarrojo.

A continuación se presenta una captura de pantalla de la interfaz desarrollada:
![GUI](parte_II/informe/images/InterfazRecepcion.png)
*Figura : GUI*

[Siguiente](https://github.com/USB-EC3883-III-2019/EC3883-G06/wiki/p2_inf_procedimiento_experimental)  
[Regresar a HOME](https://github.com/USB-EC3883-III-2019/EC3883-G06/wiki)
