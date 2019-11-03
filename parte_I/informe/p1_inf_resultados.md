## Resultados experimentales

### Circuito de regulación y acondicionamiento

Se construyó el circuito de regulación y acondicionamiento de señales, el cual se implementó en un protoboard. El circuito hecho se muestra a continuación:

![Circuito](parte_I/informe/images/montaje_II.jpeg)
*Figura 13. Circuito de regulación y acondicionamiento*

### Caracterización de los sensores.

- **Lidar:** se tomaron diversas medidas y se construyó un modelo no lineal que relaciona la medida obtenida con la distancia real del objeto. Se halló una relación lineal entre la distancia del objeto y el inverso del valor medido (entero del ADC). A continuación se presenta la curva de ajuste obtenida.

![Lidar carac](parte_I/informe/images/lidar_carac.PNG)
*Figura 14.*

- **Sonar:** se pudo comprobar que existe una relación lineal entre la medida obtenida (entero que representa el ancho del pulso) y la distancia del objeto. Para este caso en particular se tiene que: distancia (cm) = 1.0468*(valor medido).

- **Varianzas:** se calcularon diversas medidas para caracterizar las varianzas de los sensores. Los resultados indican una varianza constante con la distancia para el sonar de 0.4893 cm2. Por otro lado, el lidar presenta una varianza con dependencia cuadrática con la distancia, cuya curva de ajuste se puede apreciar en la gráfica siguiente.

![Var carac](parte_I/informe/images/var_carac.PNG)
*Figura 15.*

### Interfaz y Sonar

Luego de haber diseñado e implementado todo el software necesario para mostrar el mapeo del entorno en pantalla se obtuvo el siguiente resultado para el mapeo del entorno mediante el sonar:

![Sonar](parte_I/informe/images/Mapeo_Sonar.png)
*Figura 16. Mapeo del entorno mediante el sonar*

En primer lugar, en la figura 16 se puede apreciar el diseño final de la interfaz con el usuario. Se puede mencionar la presencia de una barra de herramientas y el canvas de la gráfica en la parte superior y central respectivamente. Por otro lado, en la parte inferior se encuentra todo el menú de opciones, así como todos los indicadores de distancias, posición y filtro. Dentro del menú de opciones se encuentran "checkboxes", los cuales se encargan de seleccionar cuál de las medidas será mostrada en la gráfica. Además, se encuentra un "Combobox" con el cual se puede indicar la escala a utilizar. Por otra parte, dentro de los indicadores se tiene un LED que indica el estado del filtro, así como monitores de las medidas de distancia y posición.

En cuanto al comportamiento del sonar, las medidas reportadas por el mismo fueron coherentes con las distancias a las cuales fueron puestos los obstáculos. Además, los indicadore de posición y distancia reportada por el sonar se comportaron de la manera esperada.

### Lidar

Prosiguiendo con el lidar, se puede observar en la siguiente imagen un mapeo de prueba utilizando solamente el lidar:

![Lidar](parte_I/informe/images/Mapeo_Lidar.png)
*Figura 17. Mapeo del entorno mediante el lidar*

Como se puede apreciar en la imagen 17, el mapeo del entorno mediante el lidar resultó exitoso y las medidas reportadas coincidieron con las distancias a las que fueron puestos los obstáculos. Asimismo, el indicador de distancia reportada por el lidar mostró una medida coherente con lo reportado en la gráfica del mapeo del entorno.

### Fusión

Al realizar los ajustes de la varianza se determinó que la varianza del sonar se podía ajustar con una constante, mientras que la varianza del lidar se podia ajustar con un polinomio de grado 2. Por esta razón, a cortas distancias la varianza del lidar es la menor y el algoritmo de fusión asigna un mayor peso al lidar, mientras que a largas distancias la varianza del sonar es mucho menor que la del lidar, por lo cual se asigna un peso mayor a la medida del sonar. El resultado de aplicar el algoritmo de fusión al mapera el entorno se muestra a continuación:

![Fusión](parte_I/informe/images/Mapeo_Fusión.png)
*Figura 18. Mapeo del entorno mediante el algoritmo de fusión*

Al ver la figura 18 se puede observar la medición del algoritmo de fusión. Al variarse las distancias se observó como el peso de las medidas de los sensores variaban tal como era lo esperado. Asimismo, el indicador de distancia se comportó de la manera prevista.

### Visualización de todos los modos de operación

En la imagen mostrada debajo se aprecia un mapeo de entorno en el cual se muestran las medidas reportadas por los dos sensores más el algoritmo de fusión:

![Sonar+lidar+fusión](parte_I/informe/images/Mapeo_Todos.png)
*Figura 19. Mapeo del entorno mediante todos los métodos de operación*

Tal como se puede ver en la figura 19 las medidas de todos los modos de operación son mostradas en la gráfica simulatáneamente. Como la distancias medidas son relativamente pequeñas se puede notar como la medida reportada por el algoritmo de fusión se aproximó más a la medida indicada por el lidar que a la del sonar. Por lo tanto, el comportamiento de la aplicación fue el esperado.

### Filtro

En la figura a continuación se muestran los cambios en la interfaz cuando se presiona el botón de filtro en el microcontrolador:

![Filtro](parte_I/informe/images/Todos_Filtro.png)
*Figura 20. Activación del filtro*

Tal como se puede apreciar en la figura 20 el indicador LED se enciende una vez se activa el filtro para indicar al usuario que el filtro se encuentra activado. Por otra parte, al activar el filtro se observan los cambios esperados, como son una menor velocidad de giro del motor así como el reporte de medidas con una menor desviación.

### Cambio de escala

Se implementaron 2 cambios de escala, los cuales muestran la gráfica con una distancia máxima de 80 cm y 300 cm respectivamente. A contiuacion se muestra el estado final de la gráfica una vez se aplica el cambio de escala a Dmáx = 300cm:

![Escala](parte_I/informe/images/Mapeo_Escala.png)
*Figura 21. Cambio de escala*

En la figura 21 se puede observar el mapeo del entorno para una escala con una distancia máxima de 300 cm, la cual es la distancia máxima efectiva para el Sonar. Las medidas reportadas fueron coherentes con las distancias a las cuales se ubicaban los obstáculos, por lo que se considera exitosa la implementación.

### Log

Se muestra a continuación un ejemplo de log hecha por la aplicación:

![Log](parte_I/informe/images/Log.png)

*Figura 22. Log para un obstáculo ubicado en D = 5 cm*

Como se puede apreciar en la figura 22, el log muestra el estado del filtro y las mediciones de posición y distancia para cada modo de operación. Como el log fue programado para que guardara la información en formato .csv, esta información puede ser abierta fácilmente en excel para realizar cálculos de manera rápida. En resumen, la implementación del log resultó tal como era esperado.

[Siguiente](https://github.com/USB-EC3883-III-2019/EC3883-G06/wiki/p1_inf_conclusiones)  
[Regresar a HOME](https://github.com/USB-EC3883-III-2019/EC3883-G06/wiki)   
