<p align="center">
<img src="https://res.cloudinary.com/dek4evg4t/image/upload/v1552778011/CE2103/Scrabble/scrabbleCE2103_cropped.png" width="250"/>
</p>

***

### 1. Lista de features e historias de usuario identificados de la especificación.
#### 1.1. Historias de Usuario.
```
Historias de Usuario:

    Jugador:

Como usuario quiero arrastrar y colocar las fichas sobre el tablero desde mi mano.
Como usuario quiero jugar contra otro oponente que no sea el computador.
Como usuario quiero especificar mi nombre de jugador.
Como usuario quiero tener la posibilidad de consultar a un experto mediante mensaje sms.
Como usuario quiero indicar el momento en el que terminé mi turno.
Como usuario quiero tener dos oportunidades por jugada.
Como usuario quiero ver las puntuaciones de mis contrincantes así como las palabras que han utilizado.
Como usuario quiero ver cuando el experto valida una palabra a alguno de los contrincantes.
Como usuario quiero ser notificado cuando se cumple con la cantidad máxima de jugadores por partida.
Como usuario quiero ser notificado cuando un jugador gana el juego.
Como usuario quiero utilizar una interfaz gráfica intuitiva y atractiva, con un diseño simple.
Como usuario quiero que el procedimiento para iniciar un juego sea sencillo.


     Servidor:

Como usuario, quiero que solo interactúan dos jugadores por partida.
Como usuario, quiero que valide las palabras propuestas contra un diccionario de palabras.
Como usuario, quiero que maneje los puntos e indique al jugador cada vez que inserta una palabra correcta.
Como usuario, quiero  que maneje los turnos de cada jugador.
Como usuario, quiero que se maneje la cuadrícula de juego como una matriz y manejar las palabras como listas enlazadas.
Como usuario, quiero que se lleve el rastro de palabras en la cuadrícula y validar cruces entre palabras.
Como usuario quiero que se notifique cuando se cumple con la cantidad máxima de jugadores por partida

    Cliente:

Como cliente deseo recibir las actualizaciones de juego de los otros jugadores desde el server.
Como usuario deseo conectarme al servidor para solicitar las fichas de juego.
Como usuario quiero mostrarle las fichas y cuadrícula al jugador.
Como usuario quiero enviarle al server el estado actual de la cuadrícula y las fichas de cada jugador
Como usuario quiero guardar la dirección IP del servidor, puerto del servidor y teléfono del experto mediante un archivo de configuración.
Como usuario deseo que el cliente funcione como una aplicación de escritorio.
Como usuario deseo mostrarle a los jugadores un código que les permita conectarse con el servidor.
Como usuario deseo que se muestre una pantalla al jugador que le permita crear un nuevo juego en el servidor.

```

### 2. Distribución de historias de usuario por criticalidad y secuencia.
#### 2.1. Historias de usuario por Criticalidad.
```
2.1.1 Alta: 

Jugador: 
   a. Como usuario quiero arrastrar y colocar las fichas sobre el        
tablero desde mi mano.
   k. Como usuario quiero utilizar una interfaz gráfica intuitiva y 
atractiva, con un diseño simple.

Servidor:
   a. Como usuario, quiero que solo interactúan dos jugadores por 
Partida.
   b. Como usuario, quiero que valide las palabras propuestas contra 
un diccionario de palabras.
   e. Como usuario, quiero que se maneje la cuadrícula de juego 
como una matriz y manejar las palabras como listas enlazadas.
   f. Como usuario, quiero que se lleve el rastro de palabras en la
cuadrícula y validar cruces entre palabras.

Cliente: 
   a. Como cliente deseo recibir las actualizaciones de juego de los 
otros jugadores desde el server.
   b. Como usuario deseo conectarme al servidor para solicitar las
fichas de juego.
   c. Como usuario quiero mostrarle las fichas y cuadrícula al 
Jugador.
   d. Como usuario quiero enviarle al server el estado actual de la 
cuadrícula y las fichas de cada jugador
   g. Como usuario deseo mostrarle a los jugadores un código que 
les permita conectarse con el servidor.

2.1.2 Media:

Jugador: 
    a. Como usuario quiero jugar contra otro oponente que no sea el
Computador.
    b. Como usuario quiero especificar mi nombre de jugador.
    c. Como usuario quiero indicar el momento en el que terminé mi 
Turno.
    e. Como usuario quiero ver las puntuaciones de mis contrincantes 
así como las palabras que han utilizado.
    f. Como usuario quiero ser notificado cuando un jugador gana el 
Juego.

Servidor:
    a. Como usuario, quiero que maneje los puntos e indique al 
jugador cada vez que inserta una palabra correcta.
    b. Como usuario quiero que se notifique cuando se cumple con la 
cantidad máxima de jugadores por partida

Cliente: 
    a. Como usuario quiero guardar la dirección IP del servidor, puerto 
del servidor y teléfono del experto mediante un archivo de 
Configuración.
    b. Como usuario deseo que se muestre una pantalla al jugador
que le permita crear un nuevo juego en el servidor.

2.1.3 Baja:

Jugador: 
    a. Como usuario quiero tener la posibilidad de consultar a un 
experto mediante mensaje sms.
    b. Como usuario quiero tener dos oportunidades por jugada.
    c. Como usuario quiero ver cuando el experto valida una palabra 
a alguno de los contrincantes.
    d. Como usuario quiero ser notificado cuando se cumple con la 
cantidad máxima de jugadores por partida.
    e. Como usuario quiero que el procedimiento para iniciar un juego 
sea sencillo.

Servidor:
    a. Como usuario, quiero  que maneje los turnos de cada jugador.

Cliente:
    a. Como usuario deseo que el cliente funcione como una 
aplicación de escritorio.

```
#### 2.2. Historias de usuario por Secuencia.
```
2.2.1 Muy a Menudo:
2.2.2 A Menudo:
2.2.3 Rara Vez:
```

### 3. Plan de iteraciones en forma de desarrollo incremental. 



### 4. Descomposición de cada user story en tareas. 
```
4.1 Servidor:
* Creación de Diccionario de Palabras
* Validación de Palabras con el Diccionario
* Validación de cruces entre palabras
* Manejo de Puntos 
* Manejo de Turnos
* Manejo de Cuadrícula 
* Envío de Puntaje y Turnos a CLIentes
* Actualización de cuadrícula en Clientes
* Manejo de Datos y Comunicación mediante JSON
* Generar Código cuando se crea un nuevo juego
* Notificar cuando se gana una partida

4.2 Cliente:
* Solicitar y recibir estado de juego de los jugadores al server.
* Solicitar y recibir fichas al servidor.
* Mostrar gráficamente una cuadrícula de juego y las fichas en pantalla.
* Enviar estado de juego de los jugadores e información de la cuadrícula.
* Mostrar gráficamente un formulario para que se ingrese dirección IP del servidor, puerto del servidor y teléfono del experto.
* Guardar la información en un archivo de configuración - propertie file -.
* Desplegar gráficamente el código generado por el server.
* Solicitar código de log al server.
* Mostrar en pantalla las instrucciones para crear un nuevo juego.

4.3 Jugador:
* Desplegar fichas en pantalla.
* Accionar fichas con el mouse.
* Permitir arrastrar fichas con el mouse.
* Colocar fichas sobre tablero al soltar el mouse.
* Desplegar tablero en la pantalla.
* Permitir modalidad multijugador. SERVER
* Implementar control de turnos. SEVER
* Bloquear pantalla de jugador que no está en su turno. SERVER
* Desplegar espacio para que el jugador ingrese su nombre.
* Guardar input(nombre) del jugador.
* Guardar número de teléfono del experto.
* Desplegar visualmente opción de consulta.
* Recibir y desplegar respuesta del experto en pantalla.
* Realizar la comparación cruzada entre la palabra y la información del diccionario.
* Desplegar gráficamente una opción para que el usuario termine su turno.
* Desbloquear la pantalla del usuario activo.
* Recibir notificación cuando la palabra no ha sido aceptada. 
* Realizar revisión cruzada de la palabra que ingresó el jugador contra las palabras del diccionario.
* Indicar las oportunidades que tiene el jugador.
* Visualizar en pantalla las puntuaciones de los demás jugadores.
* Enviar las puntuaciones de los demás jugadores al servidor.
```

### 5. Asignación de tareas a cada miembro del equipo. 
Para más información, diríjase a: [Asignación de Tareas](https://github.com/CE2103/Proyecto1_Scrabble/projects/1)