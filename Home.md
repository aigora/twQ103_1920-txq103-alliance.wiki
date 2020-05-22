SALUDOS JUGADORES

![](https://media.discordapp.net/attachments/676494729311158317/713450170741817434/recuento_puntos.PNG)

En esta sección explicaremos el principal algoritmo que usa el programa así como los diferentes comandos usados.
Empezaremos de forma sencilla en que se basa el programa. Se trata de un PVP (player vs player) en el que los jugadores tendrán tres opciones para reaccionar ante la situación planteada en cada ronda. 

Empieza el jugador 1 con 3 opciones disponibles, y luego le sigue el jugador 2 que tendrá disponibles las otras dos opciones restantes.  El juego está preparado para que en cada ronda empiece quien terminó en la anterior, de tal forma que haya un balance en las opciones disponibles.

Las decisiones se deben de tomar de forma meditada ya que cada una tiene una puntuación del 1 al 3, de esta forma quien haya pensado la decisión correctamente recibirá mayor o menor puntuación. Una vez acabadas las 8 rondas se mostrarán las puntuaciones finales y el ganador, o en su defecto, si la partida ha resultado en empate.


Para comenzar a jugar tendréis que presionar "1" o si quereis salir solamente pulsar cualquier otra tecla.
Después tenéis que elegir vuestros nombres (apodos) para saber a quien le toca en cada ronda.

Tres librerias -->#include <stdio.h>  #include <stdlib.h>  #include <string.h> y un define de TURNOS 8
2 estructuras usadas (jugadores, juego) 
3 funciones usadas-(2 funcion void y 1 funcion int)
Fichero usado --> Enunciados.txt



Prototipos de las funciones utilizadas:
void get_input(int *input); 
void printear_jugador(struct juego juego);
void printear_opciones(char *opciones_texto[], int opcion_elegida);
int calcular_puntos(struct jugador jugador);
void printear_bienvenida();

Recursos alternativos no dados en clase
*Operador ternario 
*Punteros


