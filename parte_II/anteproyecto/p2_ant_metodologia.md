## Metodología

### Estructura de conexión

A continuación se muestra un esquema de la esctructa a ser usada para lograr la comunicación entre las torres:

![Estructura de comunicación](parte_II/anteproyecto/images/Estructura_de_comunicacion.png)
*Figura 1. Estructura de conexión entre las distintas torres*

Tal como se puede ver en la imagen 1, solo una de las torres actuará como maestro y será el que envíe el mensaje inicial. Luego, las torres esclavo recibirán y reenviarán el mensaje a otra torre hasta llegar a la torre maestro de nuevo. Vale la pena destacar que el transmisor podrá moverse mediante el uso de un motor de paso, mientras que el receptor permanecerá fijo en una posición, con el propósito de que siempre se tenga el conocimiento de hacia qué dirección debe transmitirse el haz para llegar a la torre respectiva.