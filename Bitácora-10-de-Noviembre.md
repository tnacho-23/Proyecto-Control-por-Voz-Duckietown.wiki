Se enumeran a continuación los principales objetivos/actividades realizadas y sus resultados, durante las semanas del 25 de Octubre y 1 de Noviembre:
### Investigar sobre control por voz y métodos para hacerlo:

En primer lugar, para familiarizarnos con el proyecto, se busca información general sobre el reconocimiento y control por voz.
### Investigar librerías de python útiles:

Se investiga de forma más específica sobre formas de implementar el control por voz en python. Se llega a la librería Speech_recognition que nos permite utilizar distintos motores para reconocimiento de voz, como Google Speech Recognition o Microsoft Bing Voice Recognition. Esta librería utiliza a su vez, PyAudio (que conecta con PortAudio), para poder capturar la señal de audio a través del micrófono.


###  Armar código que al ejecutarlo convierta entrada de audio en strings

El siguiente paso fue implementar estas librerías y armar un código tal que al ejecutarlo, entregue en forma de strings las palabras/frases que reconozca del micrófono. Este video fue muy útil como guía: https://www.youtube.com/watch?v=KcjHfnCteZg. El código realizado corresponde a "reconocimiento_de_voz.py" en el repositorio.

### Fusionar código con simulador (lograr que el simulador devuelva los comandos recibidos)

Una vez logrado el reconocimiento de voz, tuvimos que buscar una forma de unir esto al simulador. El primer objetivo propuesto fue lograr que al ejecutar el simulador, en la pantalla del cmd, se mostraran las palabras e instrucciones reconocidas (sin controlar el duckiebot, solo que las muestre). Esto se logra, añadiendo un print cuando el string reconocido sea por ejemplo "adelante". Haciendo esto, notamos que tener el micrófono activado de forma continua, hacía que el simulador fuera lento o se cerrara; es por esto, que decidimos hacer que el micrófono se activara solo al apretar la tecla "m".

###  Movimiento del duckiebot
De esta forma, el último paso restante fue que los strings obtenidos del micrófono, se convirtieran en acciones que pueda ejecutar el duckiebot del simulador. Para esto, además de añadir el print, se añade "action[x]=y", donde el número x indicará si es velocidad lineal o radial, e y indica la velocidad específica.

###  Se definieron los siguientes comandos que el duckiebot seguirá:
En reunión, definimos los comandos a implementar y lo que debe hacer cada uno.
  1. Adelante: El duckiebot se mueve hacia adelante 
  2. Detente: El duckiebot se detiene 
  3. Acelera: El duckiebot aumenta su velocidad 
  4. Frena: El duckiebot disminuye su velocidad 
  5. Izquierda: El duckiebot gira 90° hacia la izquierda 
  6. Derecha: El duckiebot gira 90° hacia la derecha 
  7. Media Vuelta: El duckiebot gira en 180° 
  8. Atrás/Reversa: El duckiebot avanza hacia atrás 
### Próximos objetivos:
Para la próxima reunión la tarea de cada uno es agregar al código dos comandos para el movimiento del Duckiebot:
* Nacho: Media vuelta y Atrás/Reversa
* Thomas: Acelera y Frena
* Coty: Izquierda y Derecha