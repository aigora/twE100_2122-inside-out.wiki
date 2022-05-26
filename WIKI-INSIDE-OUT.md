Bienvenidos a la wiki de inside-out!

En este juego se encontrarán una serie de laberintos predeterminados de diferentes dificultades. El jugador intentará encontrar el camino correcto para llegar al destino propuesto con el menor numero de movimientos posibles, y para ello tendrá que ir sorteando caminos sin salida. 
Además se dará la posibilidad de crear laberintos propios y personalizarlos de una manera sencilla.

Para la ejecución del programa se han utilizado una serie de funciones esenciales:

El código comienza con `void inicio()`, función dónde se localiza el menú principal del programa. Allí se encuentran los distintos laberintos y la opción de diseñar un laberinto propio.

foto del menu

Para las opciones de los laberintos diseñados previamente, en cada caso, el código abrirá el fichero del laberinto correspondiente. Para ello se ha utilizado la función `void lectura_de_fichero(int n)`. En el caso de elegir la opción de crear el laberinto se utilizará la función `void llama_funciones(char matriz[F][C], char matrizaux[F][C])`que llamará a las funciones principales que son necesarias para elaborar el laberinto.

