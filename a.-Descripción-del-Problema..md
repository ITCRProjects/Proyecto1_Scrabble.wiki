<p align="center">
<img src="https://res.cloudinary.com/dek4evg4t/image/upload/v1552778011/CE2103/Scrabble/scrabbleCE2103_cropped.png" width="250"/>
</p>

***

Scrabble es un juego  en el cual cada jugador intenta ganar más puntos mediante la construcción de
palabras sobre un tablero de 15x15 casillas, en general se juega minimo a 2 jugadores. Las palabras pueden formarse horizontal o verticalmente y se pueden cruzar siempre y cuando aparezcan en el diccionario estándar.

Cada jugador recibe un número específico de fichas (o letras​) extraídas aleatoriamente. Las letras se encuentran numeradas con su respectivo valor, obteniéndose por cada palabra formada una puntuación que depende tanto del valor de las letras empleadas como de la posición de dichas letras dentro del tablero.

En total hay 100 fichas, 98 marcadas con letras y dos en blanco Según su frecuencia de aparición, las letras tienen más o menos puntos, siempre las de mayor frecuencia valen menos.
La cantidad de fichas por letra y puntaje es:

```
● 2 fichas en blanco (0 puntos)
● 1 punto​: ​A​ ×12, ​E​ ×12, ​O​ ×9, ​I​ ×6, ​S​ ×6, ​N​ ×5, ​L​ ×4, ​R​ ×5, ​U​ ×5, ​T​ ×4
● 2 puntos​: ​D​ ×5, ​G​ ×2
● 3 puntos​: ​C​ ×4, ​B​ ×2, ​M​ ×2, ​P​ ×2
● 4 puntos​: ​H​ ×2, ​F​ ×1, ​V​ ×1, ​Y​ ×1
● 5 puntos​: ​CH​ ×1, ​Q​ ×1
● 8 puntos​: ​J​ ×1, ​LL​ ×1, ​Ñ​ ×1, ​RR​ ×1, ​X​ ×1
● 10 puntos​: ​Z​ ×1,

```
Scrabble es un juego cliente-servidor. El servidor lleva el control de la puntuación de los jugadores y del estado actual del tablero. El servidor tiene un diccionario de palabras para validar que las palabras propuestas por los jugadores sean correctas.

Detalles Tecnicos respecto a Cliente-Servidor:

```

a. Cliente:

   1. El cliente es una aplicación de escritorio.
   2. Muestra una ventana inicial en la que el jugador puede crear un nuevo juego en el servidor o 
      unirse a un juego existente.
   3. Cuando se crea un nuevo juego, se genera un código de 6 dígitos que se puede compartir con 
      otras personas para que se unan. 
   4. Si un jugador trata de unirse a un juego con el máximo de personas, se muestra un error. 
   5. Al unirse a un juego, se debe especificar también el nombre del jugador.
   6. La aplicación cliente tiene un archivo de configuración en el que se especifica el IP, puerto 
      del servidor y teléfono del experto en palabras. 
   7. Una vez que se ha unido al juego, el cliente se conecta al servidor para obtener las fichas 
      asignadas. El cliente muestra las fichas y la cuadrícula al usuario. El usuario puede 
      entonces arrastrar fichas hacia la cuadrícula y presionar el botón scrabble! para jugar su 
      turno.

b. Servidor:

   1. Cuando se presiona el botón de Scrabble para jugar el turno, el servidor valida la palabra 
      propuesta contra un diccionario de palabras válidas.
   2. Si la palabra es válida, se le conceden los puntos al jugador. Si la palabra no es correcta, 
      el servidor se lo indica al jugador y le da dos opciones: intentar otra vez o consultar al 
      experto. Si se consulta al experto, el servidor envía un SMS al experto para que valide la 
      palabra. El experto puede responder al SMS aceptando o rechazando la palabra. SI es aceptada, 
      la palabra se agrega al diccionario y se le da el puntaje al jugador.
   3. Cada jugada válida de un jugador, actualiza la cuadrícula en el server, el cual envía la 
      nueva palabra al resto de jugadores para que la muestren en pantalla.

c. Importante:

   1. Toda la comunicación con el servidor es por socket y en formato JSON.
   2. EL cliente maneja un properties file cuando realiza la configuración en el que se especifica 
      el IP, puerto del servidor y teléfono del experto en palabras.
   3. La cuadrícula es una matriz. Las palabras en el cliente se maneja como listas enlazadas.
   4. El servidor lleva rastro de palabras en la cuadrícula y valida cruces entre palabras.

```