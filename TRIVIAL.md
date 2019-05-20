# **_BIENVENIDO A LA PÁGINA OFICIAL DE TRIVIAL!_**
![](https://github.com/aigora/twQ103-trivial/blob/master/logo.png)

## Aqui te explicaremos como funciona nuestra aplicación y que debeis hacer para utilizarla.

### Descripción de la aplicación. 
***
 TRIVIAL es un juego de preguntas y respuestas, en el cual los jugadores atraviesan un tablero de opciones dinámicas, consta de 4 categorías de preguntas: televisión y cine, deportes, ciencias y geografía. Para obtener la victoria el jugador debe acumular el quesito correspondiente a cada categoría.   

### Objetivo. 
***
Obtener el quesito correspondiente a cada categoría, sumando un total de 4 quesitos.   

### Funcionamiento. 
***
_**1.  Diagrama de flujo general.**_ 

En primer lugar se muestra el diagrama de flujo que representa el funcionamiento general del programa realizado.

![](https://github.com/aigora/twQ103-trivial/blob/master/Imagenes/Diagrama_de_Flujo_TRIVIAL.png)

Como se puede comprobar en el diagrama anterior, tenemos una serie de acciones posibles a realizar siguiendo un menú con opciones. A continuación se explican los códigos asociados al menú y a la ejecución del juego. 

_**2. Menú.**_

El menú presenta 3 opciones: 
* Reglas del juego: Imprime las reglas y condiciones para iniciar la partida. 
* Iniciar partida: Opción asociada a la ejecución del juego. 
* Salir del juego: Se cierra la aplicación con un saludo: "Hasta pronto". 

La función "menu" imprime estas opciones y permite escoger cual de ellas se desea ejecutar, a continuación se muestra la impresión por pantalla del menú de la aplicación y el diagrama de flujo que explica la ejecución de esta función.

![](https://github.com/aigora/twQ103-trivial/blob/master/Imagenes/menu.png)

La siguiente imagen se corresponde con las reglas del juego disponibles para cada jugador que pueden consultar antes de iniciar una partida nueva.

![]( https://github.com/aigora/twQ103-trivial/blob/master/Imagenes/reglas_trivial.png) 


_**3. Configuración de partida.**_ 

Esta imagen corresponde con la configuración de la partida, donde te pregunta cuántos jugadores serán, que nombres tienen, la elección de ficha para el tablero y quién tendrá el primer turno en la partida.

![]( https://github.com/aigora/twQ103-trivial/blob/master/Imagenes/Configuracion_del_juego.png )

*Asignación de turnos: 
En primer luga el programa ejecuta la función "turno" para hacer que cada jugador tire el dado y selecciona cual es el jugador que ha tirado el dado de mayor puntuación. Luego, dentro del main hay un bucle for que reordena a los jugadores tomando como referencia el jugador con mayor puntuación en los dados, creando una nueva estructura llamada "jugadores_orden". La manera en que se ordenan los jugadores es señalada en el siguiente ejemplo:

![](https://github.com/aigora/twQ103-trivial/blob/master/Imagenes/Asignacion_Turnos.png)

_**3. Ejecución de la partida.**_

A continuación se explica cómo el  programa ejecuta el juego y las acciones asociadas a dicha ejecución. 

* Tablero:

A continuación se muestra el tablero del juego, cada casilla tiene asignada una función según la leyenda que se muestra a continuación. 

![](https://github.com/aigora/twQ103-trivial/blob/master/Imagenes/tablero_con_leyenda.png)

* Preguntas:

Las preguntas, opciones de respuesta, el número de pregunta, respuesta correcta y categoría se almacenan en un fichero llamado "preguntas.txt", se guardan siguiendo el formato _"Pregunta? OpcionA OpcionB Numero_de_pregunta Respuesta_Correcta_Categoria"_, un ejemplo de dicho formato es el siguiente:

**Quien_es_coronado_King_In_The_North_en_la_temporada_6_de_Games_Of_Thrones? A._Rob_Stark B._Rikon_Stark C._Jhon_Snow 1 C Tele** 

El programa cambia los "_" por espacios y almacena en una estructura llamada "preguntas", la pregunta, sus opciones, categoría, número y respuesta correcta.

Con la función rand se escoge una pregunta (seleccionando un número de pregunta aleatorio del 1 al 4) correspondiente a la categoría de la casilla donde se encuentre el jugador en el tablero.   

En esta imagen se muestra cómo se van mostrando las preguntas a responder por cada jugador. Si es correcta, se muestra un mensaje y se vuelve a repetir el turno de dicho jugador, si no, pasa el turno al siguiente jugador.  

![]( https://github.com/aigora/twQ103-trivial/blob/master/Imagenes/Ronda_Preguntas.png )