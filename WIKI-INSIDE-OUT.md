Bienvenidos a la wiki de inside-out!

En este juego se encontrarán una serie de laberintos predeterminados de diferentes dificultades. El jugador intentará encontrar el camino correcto para llegar al destino propuesto con el menor numero de movimientos posibles, y para ello tendrá que ir sorteando caminos sin salida. 
Además se dará la posibilidad de crear laberintos propios y personalizarlos de una manera sencilla.

Para la ejecución del programa se han utilizado una serie de funciones:

El código comienza con `void inicio()`, función dónde se localiza el menú principal del programa. Allí se encuentran los distintos laberintos y la opción de diseñar un laberinto propio.

![](https://github.com/aigora/twE100_2122-inside-out/blob/master/fotos/Captura%20de%20pantalla%202022-05-26%20a%20las%2017.00.23.png)

**CREACIÓN DEL LABERINTO**

En el caso de elegir la opción de crear el laberinto se utilizará la función `void llama_funciones(char matriz[F][C], char matrizaux[F][C])`que llamará a las funciones principales que son necesarias para elaborar el laberinto.

`void crear_laberinto'(char matriz[F][C], char matrizaux[F][C])`

Función que crea una plantilla en blanco, indica con `&` la entrada del laberinto y rellena automáticamente con 0 lo demás.
El usuario elabora su juego mediante coordenadas. Introduce el numero de fila y columna (en ese orden) donde quiere comenzar y luego indica lo que quiere colocar (punto, tamaño de fila o columna). A medida que se crea el juego se imprime por pantalla las filas y columnas introducidas por medio de la función `void imprime_matriz(char matriz[F][C])`. 

![](https://github.com/aigora/twE100_2122-inside-out/blob/master/fotos/Captura%20de%20pantalla%202022-05-26%20a%20las%2017.05.04.png)

El usuario tiene la opción de deshacer el último bloque creado en caso de equivocarse, pulsando 120. Una vez acabado el diseño se pulsará el número 111 y se mostrará el laberinto con la función `void imprime_matriz(char matriz[F][C])`

![](https://github.com/aigora/twE100_2122-inside-out/blob/master/fotos/Captura%20de%20pantalla%202022-05-26%20a%20las%2016.30.33.png)

A continuación, por medio de la función `void copia_en_fichero(char matriz[F][C])`el programa nos preguntará donde queremos guardar el laberinto creado. Hay 6 ficheros disponibles para guardarlo, en los cuatro primeros ya vienen almacenados por defecto laberintos que hemos creado nosotros, mientras que los ficheros laberinto 5.txt y laberinto 6.txt se dejan vacíos para que el usuario pueda experimentar creando sus laberintos sin tener que eliminar los laberintos predeterminados. El programa está hecho de forma que es fácil de ampliar el número de ficheros disponibles para así aumentar el número de laberintos que ofrece el juego. 


`void movimiento (int matriz[100][100], int fil, int col)`

Función que permite el movimiento dentro del laberinto mediante las teclas las teclas w,a,s y d.
Es importante destacar que debido a la incompatibilidad de sistemas entre los miembro del grupo, se han tenido que buscar diferentes alternativas para el movimiento. Una de las librerías mas sencillas (conio.h) para realizar esta parte no ha sido posible utilizarla debido a que solo funciona en dispositivos con sistema operativo windows, por ello se ha utilizado …

**RESOLUCIÓN DE LABERINTO**

Para las opciones de los laberintos diseñados previamente, en cada caso, el código abrirá el fichero del laberinto correspondiente, mediante la función `void lectura_de_fichero(int n)` e imprimirá el laberinto en pantalla. Luego, dentro de la misma función, se ejecutará la función encargada del movimiento `void movimiento (int matriz[100][100], int fil, int col)`. 

Hemos creado dos versiones del juego, una que funciona solo para mac, y otra que funciona tanto para windows como para mac. Lo que diferencia a estas dos versiones es el contenido de está función encargada del movimiento, además de que la versión que funciona únicamente en mac cuenta con una función adicional `char leertecla()`. En la práctica esto se traduce en que para moverse dentro del laberinto el usuario tendrá que pulsar la tecla enter después de introducir la dirección correspondiente por medio de las letras w, s, a y d (w=arriba, s=abajo, a=izquierda, d=derecha) en la versión para windows y mac, mientras que en la versión que funciona únicamente para mac la función `char leertecla()` permitirá al programa aceptar los inputs para la dirección del movimiento sin necesidad de tener que pulsar la tecla enter, lo que hace que el juego sea mucho más dinámico.











