## Análisis de operación del equipo

   El equipo desarrollado consiste de un sistema capaz de generar un mapa 2D mediante mediciones sucesivas de sensor de distancia infrarrojo (lidar) y un sensor de distancia de ultrasonido (sonar). Para lograr su propósito junto con los requerimientos técnicos planteados, se tienen tres grandes etapas de procesamiento: accionamiento, transducción y acondicionamiento; adquisición, control, procesamiento y transmisión; recepción, registro y presentación. A continuación se describe en detalle la implementación de cada etapa según los requerimientos técnicos planteados.

### Accionamiento, transducción y acondicionamiento.

  Esta primera etapa tiene como propósito accionar un motor de pasos para el desplazamiento de los sensores, obtener la información del entorno mediante transducción, así como acondicionar dicha señal para ser adquirida posteriormente por un microcontrolador. Esto se logra mediante la implementación de un circuito electrónico que cumpla con dicho objetivo. Para el accionamiento se emplea un motor de pasos Airpax con driver ULN2064. Los trasductores a usar son el sensor de medición infrarrojo **SHARP GP2D12** y el sensor de ultrasonido **DEVANTECH SRF04**. A continuación se presentan las características técnicas y circuitos empleados para cada componente:

  - Sensor de infrarrojo:
    - Rango de 10 cm a 80 cm.
    - Alimentación de 4.5V a 5.5V.
    - Salida analógica.
    - Diagrama de bloques.
      ![Diagrama de bloques IR](parte_I/informe/images/IR_sensor_block_diagram.PNG)
    - Voltaje de salida en función de la distancia.
      ![Salida IR](parte_I/informe/images/IR_sensor_graph.PNG)
    - Linealidad de la medida.
      ![Linealidad IR](parte_I/informe/images/IR_distance.PNG)
    - Circuito de acondicionamiento: en este caso se empleó un simple filtro pasabajo pasivo con frecuencia de corte de 20 Hz, así como un buffer en la salida de este. Esto permite filtrar el ruido de alta frecuencia y evitar problemas de aliasing en la adquisición.
      ![Filter IR](parte_I/informe/images/lidar_circuit.jpg)

  - Sensor de ultrasonido:
    - Rango de 3cm a 3m.
    - Alimentación de 5V y 50mA.
    - Frecuencia de 40kHz.
    - Trigger de 10us.
    - Salida PWM TTL.
    - Diagrama de bloques:
      ![Pinout](parte_I/informe/images/US_pinout.PNG)    
    - Diagrama de timing:
      ![Timing](parte_I/informe/images/US_timing.PNG)
    - Circuito de acondicionamiento: para este caso se empleó un simple divisor de tensión para hacer compatible la salida de 5V del sensor con la entrada digital de 3V del microcontrolador.
    - Motor y driver:
      - Motor de 42 pasos.
      - Alimentación de 5V.
      - Emplea driver ULN2064.
      - Secuencia de pasos
        ![Secuencia de pasos](parte_I/informe/images/motor_sequence.PNG)
      - Circuito de potencia: a continuación se presenta el esquemático de conexión del motor y el driver.
        ![Driver](parte_I/informe/images/motor_driver.PNG)

   Adicionalmente se emplea un regulador de 5V para alimentar la circuitería y el motor.

### Control, adquisición, procesamiento y transmisión.


### Recepción, registro y presentación.


[Siguiente](https://github.com/USB-EC3883-III-2019/EC3883-G06/wiki/p1_inf_procedimiento_experimental)  
[Regresar a HOME](https://github.com/USB-EC3883-III-2019/EC3883-G06/wiki)   
