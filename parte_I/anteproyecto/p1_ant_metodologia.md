## Metodología

### Planteamiento general del sistema.

  El proyecto planteado requiere el desarrollo de un sistema con aspectos tanto de bajo como de alto nivel. Primeramente es necesario transductores de infrarrojo y ultrasonido para aproximar distancias desde el punto de observación, lo que implica circuitos de acondicionamiento capaces de preparar la señal para el microcontrolador a emplear. Igualmente, se necesita un motor perfectamente sincronizado con el período de adquisición de datos. A nivel de firmware es necesario implementar el control del motor, la digitalización de las mediciones, un protocolo de comunicación con un dispositivo informático final, y la sincronización de estas tareas. Finalmente, es necesario procesar la información obtenida en la computadora, de manera que el usuario sea capaz de observar el mapa generado por el barrido de los sensores, así como seleccionar el tipo de vista.

     La interconexión de todos estos elementos a nivel de hardware se pueden apreviar a continuación:

![Diagrama de conexión](parte_I/anteproyecto/images/DiagramaConexion.png)
*Figura X. Diagrama de conexión del sistema SOLINDAR*

### Circuitos de acondicionamiento.

  Los detalles de los circuitos de acondicionamiento aun están por definirse. Sin embargo, se plantea lo siguiente:

  - **Acondicionamiento para el sensor IR:** de ser necesario para mejorar la resolución en el proceso de digitalización, se requerirá la amplificación y el ajuste de nivel de la señal, lo cual se puede implementar satisfactoriamente mediante OpAms en sus configuraciones no inversora y diferencial.
  - **Acondicionamiento para el sensor de ultrasonido**: debido a que la salida es TTL 5V, es necesario verificar la compatibilidad de esta con el receptor PWM del microcontrolador, y en caso de diferir en voltajes, implementar un buffer activado por la circuitería del sensor y alimentado por el voltaje requerido por el microcontrolador.

### Estructura del firmware.

    // in development

### Protocolo de comunicación

El protocolo de comunicaciones a emplear transmite tres elementos de información relevantes para el sistema: la posición del motor de pasos en todo instante de tiempo, el valor PWM de 10 bits correspondiente a la duración del eco de ultrasonido, y el valor de 12 bits del ADC proveniente del sensor IR:
    
Se muestra a continuación el diagrama del protocolo de comunicación a utilizar:

![Diagrama de Protocolo de comunicación](parte_I/anteproyecto/images/ProtocoloCom.png)
*Figura X. Protocolo de comunicación*

### Interfaz gráfica para la visualización de los datos

La interfaz gráfica sera programada en el lenguaje _python_, usando la librería _PyQt_. Esta librería trata cada elemento de la interfaz como _Widget_, los cuales se asignan a una porción de la ventana de la aplicación y cumplen una determinada función. Este enfoque permite un intuitivo desarrollo de la aplicación, facilitando su realización.

El prototipo de la interfaz consiste en ubicar en la región superior de la interfaz la gráfica a mostrar con su respectiva _toolbar_, para luego añadir botones en la parte inferior que permitan seleccionar las opciones de filtro (activado o desactivado) y el modo de operación (_SONAR_, _LiDAR_ o _FUSIÓN_).

A continuación se muestra un prototipo de la interfaz gráfica:

![Interfaz Gráfica](parte_I/anteproyecto/images/Interfaz.PNG)<br>
*Figura X. Prototipo para la interfaz gráfica*

[Siguiente](https://github.com/USB-EC3883-III-2019/EC3883-G06/wiki/p1_ant_recursos_disponibles)  
[Regresar a HOME](https://github.com/USB-EC3883-III-2019/EC3883-G06/wiki)
