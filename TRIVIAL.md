# **_BIENVENIDO A LA PÁGINA OFICIAL DE TRIVIAL!_**

![](https://github.com/aigora/twQ103-trivial/blob/master/Imagenes/LOGO_TRIVIAL.png)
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

![]( https://github.com/aigora/twQ103-trivial/blob/master/DF1.0.png )

Como se puede comprobar en el diagrama anterior, tenemos una serie de acciones posibles a realizar siguiendo un menú con opciones. A continuación se explican los codigos asociados al menú y a la ejecucion del juego. 

_**2. Menú.**_

El menú presenta 3 opciones: 
* Reglas del juego: Imprime las reglas y condiciones para iniciar la partida. 
* Inciar partida: Opción asociada a la ejecución del jeugo. 
* Salir del juego: Se cierra la aplicación con un saludo: "Hasta pronto". 

La funcion "menu" imprime estas opciones y permite escoger cual de ellas se desea ejecutar, a continuación se muestra la impresion por pantalla del menú de la aplicación y el diagrama de flujo que explica la ejecución de esta función.

![](https://github.com/aigora/twQ103-trivial/blob/master/Imagenes/menu.png)

    *Reglas del juego: esta imagen se corresponde con las reglas del juego disponibles para cada jugador que pueden consultar antes de iniciar una partida nueva.

![]( https://github.com/aigora/twQ103-trivial/blob/master/Imagenes/Reglas_del_juego1.0.png) 






A continuación se explica como el  programa ejecuta el juego y las acciones asociadas a dicha ejecución. 




Esta imagen corresponde con la configuración de la partida, donde te pregunta cuántos jugadores serán, que nombres tienen la elección de ficha para el juego y quién empezará en primer lugar.

![]( https://github.com/aigora/twQ103-trivial/blob/master/Imagenes/Configuracion_del_juego.png )

Aquí se muestra el tablero del juego siendo cada casilla las 4 categorías del juego (C-Ciencia, T-Televisión y Cine, G-Geografía y D-Deportes, Q- Quesito, así como '-'-Pierde turno y '+'- Tirar de nuevo).

![]( https://github.com/aigora/twQ103-trivial/blob/master/Imagenes/Tablero.png )


En esta imagen se ve cómo se van mostrando las preguntas a responder por cada jugador. Si es correcta, se muestra un mensaje y se vuelve a repetir el turno de dicho jugador, si no, pasa el turno al siguiente jugador.  

![]( https://github.com/aigora/twQ103-trivial/blob/master/Imagenes/Ronda_Preguntas.png )

 