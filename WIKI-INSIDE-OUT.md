Bienvenidos a la wiki de inside-out!

En este juego se encontrarán una serie de laberintos predeterminados de diferentes dificultades. El jugador intentará encontrar el camino correcto para llegar al destino propuesto con el menor numero de movimientos posibles, y para ello tendrá que ir sorteando caminos sin salida. 
Además se dará la posibilidad de crear laberintos propios y personalizarlos de una manera sencilla.

Para la ejecución del programa se han utilizado una serie de funciones:

El código comienza con `void inicio()`, función dónde se localiza el menú principal del programa. Allí se encuentran los distintos laberintos y la opción de diseñar un laberinto propio.

![](https://github.com/aigora/twE100_2122-inside-out/blob/master/fotos/Captura%20de%20pantalla%202022-05-26%20a%20las%2017.00.23.png)

Para las opciones de los laberintos diseñados previamente, en cada caso, el código abrirá el fichero del laberinto correspondiente, mediante la función `void lectura_de_fichero(int n)`. En el caso de elegir la opción de crear el laberinto se utilizará la función `void llama_funciones(char matriz[F][C], char matrizaux[F][C])`que llamará a las funciones principales que son necesarias para elaborar el laberinto.

`void crear_laberinto'(char matriz[F][C], char matrizaux[F][C])`

Función que crea una plantilla en blanco, indica con `&` la entrada del laberinto y rellena automáticamente con 0 lo demás.
El usuario elabora su juego mediante coordenadas. Introduce el numero de fila y columna (en ese orden) donde quiere comenzar y luego indica lo que quiere colocar (punto, tamaño de fila o columna). A medida que se crea el juego se imprime por pantalla los las filas y columnas introducidas por medio de la función `void imprime_matriz(char matriz[F][C])`. 

![](https://github.com/aigora/twE100_2122-inside-out/blob/master/fotos/Captura%20de%20pantalla%202022-05-26%20a%20las%2017.05.04.png)

Se podrá dará la opción de deshacer el último bloque creado, pero no más de una vez. Una vez acabado el diseño del se pulsará el número 111 y se mostrará el laberinto obtenido con la función `void imprime_matriz(char matriz[F][C])`

![](https://github.com/aigora/twE100_2122-inside-out/blob/master/fotos/Captura%20de%20pantalla%202022-05-26%20a%20las%2016.30.33.png)


`void copia_en_fichero(char matriz[F][C])`


`void movimiento (int matriz[100][100], int fil, int col)`

Función que permite el movimiento dentro del laberinto mediante las teclas las teclas w,a,s y d.
Es importante destacar que debido a la incompatibilidad de sistemas entre los miembro del grupo, se han tenido que buscar diferentes alternativas para el movimiento. Una de las librerías mas sencillas (conio.h) para realizar esta parte no ha sido posible utilizarla debido a que solo funciona en dispositivos con sistema operativo windows, por ello se ha utilizado …
















