<p align="center">
<img src="https://res.cloudinary.com/dek4evg4t/image/upload/v1552778011/CE2103/Scrabble/scrabbleCE2103_cropped.png" width="250"/>
</p>

***


### I. Lista de features e historias de usuario identificados de la especificación.

```
Historias de Usuario:

- Jugador
1. Como usuario quiero arrastrar y colocar las fichas sobre el tablero desde mi mano.
2. Como usuario quiero jugar contra otro oponente que no sea el computador.
3. Como usuario quiero especificar mi nombre de jugador.
4. Como usuario quiero tener la posibilidad de consultar a un experto mediante mensaje sms.
5. Como usuario quiero indicar el momento en el que terminé mi turno.
6. Como usuario quiero tener dos oportunidades por jugada.
7. Como usuario quiero ver las puntuaciones de mis contrincantes así como las palabras que han utilizado.
8. Como usuario quiero ver cuando el experto valida una palabra a alguno de los contrincantes.
9. Como usuario quiero ser notificado cuando se cumple con la cantidad máxima de jugadores por partida.
10. Como usuario quiero ser notificado cuando un jugador gana el juego.
11. Como usuario quiero utilizar una interfaz gráfica intuitiva y atractiva, con un diseño simple.
12. Como usuario quiero que el procedimiento para iniciar un juego sea sencillo.

- Servidor
13. Como usuario, quiero que solo interactúan dos jugadores por partida.
14. Como usuario, quiero que valide las palabras propuestas contra un diccionario de palabras.
15. Como usuario, quiero que maneje los puntos e indique al jugador cada vez que inserta una palabra correcta.
16. Como usuario, quiero  que maneje los turnos de cada jugador.
17. Como usuario, quiero que se maneje la cuadrícula de juego como una matriz y manejar las palabras como listas enlazadas.
18. Como usuario, quiero que se lleve el rastro de palabras en la cuadrícula y validar cruces entre palabras.
19. Como usuario quiero que se notifique cuando se cumple con la cantidad máxima de jugadores por partida.

- Cliente
20. Como cliente deseo recibir las actualizaciones de juego de los otros jugadores desde el server.
21. Como usuario deseo conectarme al servidor para solicitar las fichas de juego.
22. Como usuario quiero mostrarle las fichas y cuadrícula al jugador.
23. Como usuario quiero enviarle al server el estado actual de la cuadrícula y las fichas de cada jugador
24. Como usuario quiero guardar la dirección IP del servidor, puerto del servidor y teléfono del experto mediante un archivo de configuración.
25. Como usuario deseo que el cliente funcione como una aplicación de escritorio.
26. Como usuario deseo mostrarle a los jugadores un código que les permita conectarse con el servidor.
27. Como usuario deseo que se muestre una pantalla al jugador que le permita crear un nuevo juego en el servidor.

```

### II. Distribución de historias de usuario por criticalidad y secuencia.
#### iii. Historias de usuario por Criticalidad.
```
- Alta: 

Jugador: 
1. Como usuario quiero arrastrar y colocar las fichas sobre el tablero desde mi mano.
11. Como usuario quiero utilizar una interfaz gráfica intuitiva y atractiva, con un diseño simple.

Servidor:
13. Como usuario, quiero que solo interactúan dos jugadores por partida.
14. Como usuario, quiero que valide las palabras propuestas contra un diccionario de palabras.
17. Como usuario, quiero que se maneje la cuadrícula de juego como una matriz y manejar las palabras como listas enlazadas.
18. Como usuario, quiero que se lleve el rastro de palabras en la cuadrícula y validar cruces entre palabras.

Cliente: 
20. Como cliente deseo recibir las actualizaciones de juego de los otros jugadores desde el server.
21. Como usuario deseo conectarme al servidor para solicitar las fichas de juego.
22. Como usuario quiero mostrarle las fichas y cuadrícula al Jugador.
23. Como usuario quiero enviarle al server el estado actual de la cuadrícula y las fichas de cada jugador
26. Como usuario deseo mostrarle a los jugadores un código que les permita conectarse con el servidor.

- Media:

Jugador: 
2. Como usuario quiero jugar contra otro oponente que no sea el computador.
3. Como usuario quiero especificar mi nombre de jugador.
5. Como usuario quiero indicar el momento en el que terminé mi turno.
7. Como usuario quiero ver las puntuaciones de mis contrincantes así como las palabras que han utilizado.
9. Como usuario quiero ser notificado cuando un jugador gana el juego.

Servidor:
15. Como usuario, quiero que maneje los puntos e indique al jugador cada vez que inserta una palabra correcta.
19. Como usuario quiero que se notifique cuando se cumple con la cantidad máxima de jugadores por partida.
16. Como usuario, quiero que maneje los turnos de cada jugador.

Cliente: 
24. Como usuario quiero guardar la dirección IP del servidor, puerto del servidor y teléfono del experto mediante un archivo de Configuración.
27. Como usuario deseo que se muestre una pantalla al jugador
que le permita crear un nuevo juego en el servidor.

- Baja:

Jugador: 
4. Como usuario quiero tener la posibilidad de consultar a un experto mediante mensaje sms.
6. Como usuario quiero tener dos oportunidades por jugada.
8. Como usuario quiero ver cuando el experto valida una palabra a alguno de los contrincantes.
9. Como usuario quiero ser notificado cuando se cumple con la cantidad máxima de jugadores por partida.
12. Como usuario quiero que el procedimiento para iniciar un juego sea sencillo.

Cliente:
25. Como usuario deseo que el cliente funcione como una aplicación de escritorio.

```

![](https://github.com/CE2103/Proyecto1_Scrabble/blob/master/Tablas%20de%20historias%20de%20usuario/Estudio%20de%20criticalidad.png)


#### II. Análisis de secuencia de uso
```
i. Muy a Menudo:

Jugador: 
1. Como usuario quiero arrastrar y colocar las fichas sobre el tablero desde mi mano.
4. Como usuario quiero tener la posibilidad de consultar a un experto mediante mensaje sms.
5. Como usuario quiero indicar el momento en el que terminé mi turno.
6. Como usuario quiero tener dos oportunidades por jugada.
7. Como usuario quiero ver las puntuaciones de mis contrincantes así como las palabras que han utilizado.
11. Como usuario quiero utilizar una interfaz gráfica intuitiva y atractiva, con un diseño simple.

Servidor:
13. Como usuario, quiero que solo interactúan dos jugadores por partida.
14. Como usuario, quiero que valide las palabras propuestas contra un diccionario de palabras.
15. Como usuario, quiero que maneje los puntos e indique al jugador cada vez que inserta una palabra correcta.
16. Como usuario, quiero  que maneje los turnos de cada jugador.
17. Como usuario, quiero que se maneje la cuadrícula de juego como una matriz y manejar las palabras como listas enlazadas.
18. Como usuario, quiero que se lleve el rastro de palabras en la cuadrícula y validar cruces entre palabras.


Cliente:
20. Como cliente deseo recibir las actualizaciones de juego de los otros jugadores desde el server.
23. Como usuario quiero enviarle al server el estado actual de la cuadrícula y las fichas de cada jugador.


ii. A Menudo:

Jugador:
8. Como usuario quiero ver cuando el experto valida una palabra a alguno de los contrincantes.
9. Como usuario quiero ser notificado cuando se cumple con la cantidad máxima de jugadores por partida.

Servidor:
19. Como usuario quiero que se notifique cuando se cumple con la cantidad máxima de jugadores por partida.


iii. Rara Vez:

Jugador:  
2. Como usuario quiero jugar contra otro oponente que no sea el computador.
3. Como usuario quiero especificar mi nombre de jugador.
9. Como usuario quiero ser notificado cuando se cumple con la cantidad máxima de jugadores por partida.
10.Como usuario quiero ser notificado cuando un jugador gana el juego.
12. Como usuario quiero que el procedimiento para iniciar un juego sea sencillo.

Cliente:
21.Como usuario deseo conectarme al servidor para solicitar las fichas de juego.
22. Como usuario quiero mostrarle las fichas y cuadrícula al jugador.
24.Como usuario quiero guardar la dirección IP del servidor, puerto del servidor y teléfono del experto mediante un archivo de configuración.
25. Como usuario deseo que el cliente funcione como una aplicación de escritorio.
26. Como usuario deseo mostrarle a los jugadores un código que les permita conectarse con el servidor.
27. Como usuario deseo que se muestre una pantalla al jugador que le permita crear un nuevo juego en el servidor.


```

![](https://github.com/CE2103/Proyecto1_Scrabble/blob/master/Tablas%20de%20historias%20de%20usuario/Secuencia%20de%20uso.png)


### III. Minimal system spam

![](https://github.com/CE2103/Proyecto1_Scrabble/blob/master/Tablas%20de%20historias%20de%20usuario/Minimal%20system%20span.png)


### IV. Plan de iteraciones en forma de desarrollo incremental. 



### V. Descomposición de cada user story en tareas. 
```
i. Servidor:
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

ii. Cliente:
* Solicitar y recibir estado de juego de los jugadores al server.
* Solicitar y recibir fichas al servidor.
* Mostrar gráficamente una cuadrícula de juego y las fichas en pantalla.
* Enviar estado de juego de los jugadores e información de la cuadrícula.
* Mostrar gráficamente un formulario para que se ingrese dirección IP del servidor, puerto del servidor y teléfono del experto.
* Guardar la información en un archivo de configuración - propertie file -.
* Desplegar gráficamente el código generado por el server.
* Solicitar código de log al server.
* Mostrar en pantalla las instrucciones para crear un nuevo juego.

iii. Jugador:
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

### VI. Asignación de tareas a cada miembro del equipo. 
Para más información, diríjase a: [Asignación de Tareas](https://github.com/CE2103/Proyecto1_Scrabble/projects/1)