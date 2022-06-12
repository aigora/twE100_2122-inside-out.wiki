¡¡Muy importante!! Este programa está hecho en un Mac, por lo que puede ser que los colores no funcionen en el terminal de windows, en cuyo caso para que acepte los códigos de colores ANSI en windows, se tiene que ejecutar como administrador el siguiente comando: 
**reg add HKEY_CURRENT_USER\Console /v VirtualTerminalLevel /t REG_DWORD /d 0x00000001 /f**


¡Bienvenidos a la wiki de inside out!
Este juego cuenta con tres funcionalidades distintas que están relacionadas entre sí y que se explicaran a continuación:
1. Creación del laberinto.
2. Resolución del laberinto.
3. Estadísticas de juego.

# **CREACIÓN DEL LABERINTO**
El programa ofrece al usuario la posibilidad de crear su propio laberinto (desde el menú pulsando la letra g).

<img width="343" alt="Captura de Pantalla 2022-06-12 a las 19 04 09" src="https://user-images.githubusercontent.com/101390716/173244574-c429287d-8945-4f43-9bbb-189ada9ce9ea.png">

Funciona creando una especie de tablero con coordenadas donde el usuario puede ir dibujando el laberinto usando las herramientas que ofrece el   programa. Por ejemplo:
El usuario introducirá una coordenada (una fila y una columna), después el programa le preguntará al jugador si quiere dibujar un punto , una columna, o una fila, en caso de elegir una de estas dos últimas el programa solicitará la longitud de dicha fila o columna, si se introduce una distancia más grande que la del laberinto el programa dibujará la máxima posible. A continuación, tiene 3 opciones: 
* Borrar lo que ha dibujado previamente (pulsando 120).
* Seguir dibujando.
* Terminar (pulsando 111).
En caso de terminar, el programa le pedirá al jugador que le indique dónde está el final del laberinto (primero fila, después columna), que está representado por el símbolo $. Luego el programa solicitará que se indique de qué color se desea que sea el laberinto. Por último, se le pedirá al usuario que indique en que fichero desea que se guarde el laberinto creado

El usuario tiene libertad plena para crear el laberinto, sin embargo el inicio del laberinto debe encontrarse necesariamente en la fila 1, columna 2 (donde se encuentra el símbolo &).

<img width="741" alt="Captura de Pantalla 2022-06-12 a las 19 14 07" src="https://user-images.githubusercontent.com/101390716/173245027-b35af2a7-9c2e-48fe-b59e-3e93f769130c.png">

El tamaño del laberinto se modifica en la librería liblab.h modificando los defines antes de ejecutar el programa.

<img width="751" alt="Captura de Pantalla 2022-06-12 a las 22 23 13" src="https://user-images.githubusercontent.com/101390716/173252211-1fb3884e-0595-4e2b-9a6f-ca4a3f6471c5.png">


En el repositorio se encuentran los ficheros donde se guardan los laberintos, los cuatro primeros ya tienen un laberinto creado mientras que los dos últimos (Laberinto 5.txt y Laberinto 6.txt) se han dejado vacíos para el que el usuario pueda experimentar creando su propio laberinto sin tener que cargarse los laberintos predeterminados.

### Laberinto 1.txt

<img width="325" alt="Captura de Pantalla 2022-06-12 a las 19 35 48" src="https://user-images.githubusercontent.com/101390716/173245853-9858ebdc-b1d1-4710-b7da-df320e34bea5.png">

### Laberinto 2.txt

<img width="643" alt="Captura de Pantalla 2022-06-12 a las 19 36 18" src="https://user-images.githubusercontent.com/101390716/173245874-e73697ac-8279-4bcf-add4-0306478edfc8.png">

### Laberinto 3.txt

<img width="431" alt="Captura de Pantalla 2022-06-12 a las 19 36 53" src="https://user-images.githubusercontent.com/101390716/173245892-d2272464-f1e9-4e70-8b74-34864748983f.png">

### Laberinto 4.txt

<img width="302" alt="Captura de Pantalla 2022-06-12 a las 19 37 32" src="https://user-images.githubusercontent.com/101390716/173245909-4aa81390-95a9-4fce-8938-23fb72cc9745.png">

El programa está hecho de tal forma que es fácil aumentar el número espacios para guardar laberintos.

Los laberintos predeterminados se han hecho con la herramienta de crear laberintos que ofrece el programa ya que es la manera más rápida de hacerlo.
# **RESOLUCIÓN DEL LABERINTO**
Desde el menú se podrá elegir que laberinto resolver (como se ha mencionado previamente, los laberintos 1-4 ya están creados mientras que los laberintos 5 y 6 se dejan vacíos para que el usuario los pueda crear).
El programa leerá el fichero seleccionado y comenzará el juego. El jugador, representado por el símbolo &, puede moverse en cuatro direcciones (w=arriba, s=abajo, a=izquierda, d=derecha) y deberá llegar a la salida, que viene indicada por el símbolo $, con el menor número de movimientos posibles. Abajo a la izquierda hay un contador que le indica al jugador el número de movimientos que lleva. El símbolo & he decidido que no desaparezca del inicio para que se vea fácilmente cuál es.

<img width="304" alt="Captura de Pantalla 2022-06-12 a las 19 54 43" src="https://user-images.githubusercontent.com/101390716/173246555-38e86bc3-0f51-4562-b74f-e62ea349c02e.png">

El juego termina cuando el jugador consigue llegar a la salida.
# ESTADÍSTICAS DE JUEGO
En la parte de historial de juego, que se accede desde el menú pulsando la letra h, el jugador podrá ver el número de movimientos que ha necesitado para resolver cada laberinto en el último intento y cuál ha sido su record de movimientos para cada laberinto (el historial de juego viene dado por la estructura estadisticas). Si se desea eliminar el historial de juego se podrá hacer pulsando la letra f. 
El historial está vacío por defecto y se va rellenando en el fichero Estadistica.csv a medida que el jugador va completando los laberintos.


# LIBRERÍAS DEL PROGRAMA
El programa utiliza tres librerías: <stdio.h>, <stdlib.h>, y una librería propia, <liblab.h>.

La librería liblab.h tiene tres funciones:
1. void copiamatriz(int fil, int col, char* m1, char* m2)
2. void imprime_matriz(char matriz[F][C])
3. char leertecla() 

La función leertecla ha sido adaptada para que el programa sirva tanto para windows como para mac usando variables de entorno para que el programa identifique el sistema operativo que se está usando, de esta forma se puede compilar en windows o mac sin problema.









