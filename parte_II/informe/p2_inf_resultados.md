## Resultados experimentales

### Modo Master

### Configuración del microcontrolador

El mensaje que fue enviado desde la PC fue recibido correctamente por el microcontrolador, el cual se configuraba en el modo Master y llenaba las variables pertinentes para efectuar el envío del mensaje. En resumen, el comportamiento fue el esperado.

### Movimiento del motor hacia cada zona

El microcontrolador efectuó correctamente el ajuste de posición del motor hacia la zona respectiva indicada por el mensaje. Asimismo, luego de establecerse en la zona, el microcontrolador procedió a hacer el ajuste de la posición final usando las medidas del SONAR de acuerdo a lo esperado.

### Envío del mensaje

Luego del motor establecerse en la zona respectiva, se midió el voltaje en el transmisor para verificar que se estuviera enviando el mensaje correctamente. Se muestra a coontinuación la medida para la letra "p":

![Transmisión](parte_II/anteproyecto/images/Transmisor.jpg)
*Figura 1. Señal Transmitida*

Como se puede apreciar en la figura el mensaje enviado es correcto tal como estaba previsto.

### Recepción del mensaje

Al recibir un mensaje, este era mostrado en la pantalla si correspondía con el mensaje original envíado, tal como era previsto. Se muestra a continuación la medición hecha en el receptor infrarrojo para verificar que efectivamente se recibía el mensaje:

![InterfazMaster](parte_II/anteproyecto/images/InterfazMaster.png)
*Figura 2. Señal Recibida en interfaz master*

### Modo Slave

### Configuración del microcontrolador

Se verificó, que al mandar el mensaje de configuración de la computadora al microcontrolador, este se configurara correctamente. Se obtuvo que la configuración del microcontrolador ocurrió tal como lo esperado.

### Recepción del mensaje

En primer lugar se midió que el mensaje llegara al receptor. Se muestra a continuación el mensaje medido en el osciloscopio:


![Recepción](parte_II/anteproyecto/images/Receptor.jpg)
*Figura 3. Señal Recibida*

Tal como se puede observar en la imagen el mensaje es captado correctamente por el receptor infrarrojo.

Posteriormente, se verificó que se mostrara el mensaje recibido correctamente en pantalla, lo cual ocurrió satisfactoriamente. A continuación se muestra la captura pertinente:

![InterfazRecepcion](parte_II/anteproyecto/images/InterfazRecepcion.png)
*Figura 4. Señal Recibida en interfaz esclavo*

### Movimiento del motor y retransmisión del mensaje

Al recibir el mensaje, se observó que el motor se trasladaba hacia la zona respectiva indicada por el mensaje, y que el mensaje era enviado. 

[Siguiente](https://github.com/USB-EC3883-III-2019/EC3883-G06/wiki/p2_inf_conclusiones)  
[Regresar a HOME](https://github.com/USB-EC3883-III-2019/EC3883-G06/wiki) 