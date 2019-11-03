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
       *Figura 2.*
    - Voltaje de salida en función de la distancia.
      ![Salida IR](parte_I/informe/images/IR_sensor_graph.PNG)
       *Figura 3.*
    - Linealidad de la medida.
      ![Linealidad IR](parte_I/informe/images/IR_distance.PNG)
       *Figura 4.*
    - Circuito de acondicionamiento: en este caso se empleó un simple filtro pasabajo pasivo con frecuencia de corte de 20 Hz, así como un buffer en la salida de este. Esto permite filtrar el ruido de alta frecuencia y evitar problemas de aliasing en la adquisición.
      ![Filter IR](parte_I/informe/images/lidar_circuit.jpg)
       *Figura 5.*

  - Sensor de ultrasonido:
    - Rango de 3cm a 3m.
    - Alimentación de 5V y 50mA.
    - Frecuencia de 40kHz.
    - Trigger de 10us.
    - Salida PWM TTL.
    - Diagrama de bloques:
      ![Pinout](parte_I/informe/images/US_pinout.PNG)
       *Figura 6.*    
    - Diagrama de timing:
      ![Timing](parte_I/informe/images/US_timing.PNG)
       *Figura 7.*
    - Circuito de acondicionamiento: para este caso se empleó un simple divisor de tensión para hacer compatible la salida de 5V del sensor con la entrada digital de 3V del microcontrolador.
    - Motor y driver:
      - Motor de 42 pasos.
      - Alimentación de 5V.
      - Emplea driver ULN2064.
      - Secuencia de pasos
        ![Secuencia de pasos](parte_I/informe/images/motor_sequence.PNG)
         *Figura 8.*
      - Circuito de potencia: a continuación se presenta el esquemático de conexión del motor y el driver.
        ![Driver](parte_I/informe/images/motor_driver.PNG)        
         *Figura 9.*

   Adicionalmente se emplea un regulador de 5V para alimentar la circuitería y el motor.

### Control, adquisición, procesamiento y transmisión.

   Esta genera las señales eléctricas necesarias para controlar el motor de pasos y los transductores, adquiere las mediciones obtenidas, las procesa mediante un filtro y transmite la información relevante a un computador mediante una conexión RS232.

   - **Motor:**
   El motor se controla mediante cuatro pines digitales del microcontrolador, los cuales emulan la secuencia de medios pasos mostrados en la etapa anterior. El patrón de los ocho medios pasos son almacenados en un arreglo booleano bidimensional, de modo que mediante un contador es posible referenciar la configuración necesaria en un instante dado. Debido a que se desea un recorrido de 270° con retorno, se tiene un contador que se incrementa hasta 63 medios pasos, luego se decrementa hasta cero y se repite la secuencia. El módulo de dicho contador (%) por 8 representa la referencia en el arreglo que contiene la correcta  configuración de los pines que controlan el motor en un instante dado.

   ![code_seq](parte_I/informe/images/code_seq.PNG)
  *Figura 10: Arreglo con el patrón de los 8 medios pasos.*

- **Lidar:**
  El lidar no requiere señal de control alguna, ya que el mismo actualiza su salida análogica automáticamente cada 30ms aproximadamente, de modo que simplemente es necesario tomar una medida en intervalos de tiempo iguales o superiores a 30 ms. Efectivamente, esto se realiza mediante una interrupción tipo timer y el módulo ADC (transformador análogico-digital) en el microcontrolador. Cada vez que se genera una interrupción (30ms), se solicita una conversión al ADC y se obtiene la medición de este transductor.

- **Sonar:**
  El manejo del sonar a nivel de firmware es un poco más complejo ya que este requiere de un trigger para iniciar una medición. Dicha medición puede tardar tanto como 36ms (objetivo fuera de alcance). De modo que para manejar al máximo la capacidad del microcontrolador, se genera un trigger en un tiempo de alrededor 250us y posteriormente el resultado se obtiene mediante una interrupción. El valor de interés consiste en el ancho del pulso de salida posterior al trigger. Este valor se obtiene mediante un pin digital sensible a interrupciones dadas por transiciones positivas y negativas de la señal. Después de cada transmisión positiva se inicia un contador, y en la transición negativa se lee el valor acumulado. De este modo, solo gasta tiempo de procesamiento cuando ocurren las interrupciones.

- **Filtro:**
   Debido a la naturaleza de las señales obtenidas, es posible obtener resultados óptimos simplemente mediante un promedio de varias mediciones de los transductores para una posición dada. De este modo, se define una variable como la cantidad de mediciones a realizar y otra como un contador que indica las mediciones realizadas en el instante actual. Por otro lado, se tiene un acumulador para cada medida, los cuales inicia en cero. El programa toma tantas medidas como el valor máximo indique, sumando todos los valores obtenidos en los acumuladores respectivos. Cuando se llega a la cantidad de medidas deseadas, el valor de cada acumulador es dividido por la cantidad de medidas y su resultado guardado en el registro del valor actual de cada medición. Finalmente, los contadores y acumuladores se resetean.
- **Comunicación:**
  La comunicación emplea un entramado descrito por el siguiente diagrama.

  ![Com protocol](parte_I/informe/images/Com_Prot_Final.png)
  *Figura 11: Protocolo de entramado.*

  En el diagrama de entramado es posible observar la los espacios asignados al sonar (9 bits), al lidar (12 bits), la posición del motor (6 bits) y el estado del filtro (1 bit). Este protocolo se emplea tanto en el microcontrolador para codificar como el programa de alto nivel para decodificar la data. La información es transmitida en bloques de 4 bytes, únicamente cuando las condiciones están dadas. Dichas condiciones corresponden al estado del motor y transductores. Cada uno tiene un flag para indicar que el motor fue movido y las medidas fueron tomadas y filtradas exitósamente. Una vez todos los flags están en high, se procede a enviar el bloque y limpiar los flags.

### Recepción, registro y presentación.

  En esta etapa la información es recibida, decodificada, almacenada en un log, y presentada en tiempo real mediante una intefaz con el usuario. La interfaz permite mostrar el mapa 2D generado por cada transductor así como una fusión de ambos. La fusión mezcla los rangos de ambos sensores, de modo que escoge un sensor cuando el otro está fuera de rango. Cuando la medida está dentro del rango de ambos sensores, el valor fusionado se define mediante una suma pesada de ambas mediciones. Los coeficientes de dicha suma pesada se determinan mediante las varianzas de cada sensor, mediante la siguiente ecuación.

  ![Fusion eq 1](parte_I/informe/images/fusion_eq1.PNG), ![Fusion eq 2](parte_I/informe/images/fusion_eq2.PNG)

  De este modo, el sensor con menor varianza posee un mayor peso en el valor fusionado. El sonar presenta una varianza constante en todo el rango de medición, sin embargo el lidar debido a su no linealidad presenta una varinza variable proporcional al cuadrado de la distancia. Todos estos valores fueron caracterizados con el fin de obtener la fusión más idónea.

  La interfaz igualmente escoger el mapa 2D a generar según el transductor así como escoger un rango de distancias a presentar. Asimismo indica la posición y medición actual para cada sensor. A continuación se presenta la misma.

  ![Interfaz](parte_I/informe/images/Mapeo_Escala.png)
  *Figura 12: Interfaz con el usuario.*

[Siguiente](https://github.com/USB-EC3883-III-2019/EC3883-G06/wiki/p1_inf_procedimiento_experimental)  
[Regresar a HOME](https://github.com/USB-EC3883-III-2019/EC3883-G06/wiki)   
