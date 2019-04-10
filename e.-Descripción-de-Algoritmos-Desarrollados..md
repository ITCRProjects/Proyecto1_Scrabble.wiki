**Formación de Palabras:**

Este algoritmo es activado una vez el usuario presiona el botón "Scrabble". Para este algoritmo se utilizo un método que toma la ultima ficha insertada por el jugador, y por medio de  iteraciones recorre las celdas adyacentes, toma la ficha que se encuentra ahí, adquiere la letra y la va introduciendo en una lista que sera la que se enviara al servidor para que este la coteja con el diccionario. La condición que se debe cumplir para que este algoritmo se ejecute es que la palabra contenga 4 o mas letras. 

<p align="center">
<img src="https://res.cloudinary.com/dek4evg4t/image/upload/v1554523960/CE2103/Scrabble/newproject_1_original.png" width="550"/>
</p>

** Manipulación de fichas e inserción de estas en las celdas**
Para llevar a cabo esta función se utilizan como fichas objetos de tipo "QLabel" que se manipulan con el mouse por medio de las funciones predeterminadas del mouse (mousePress, mouseRelease , mouseMove) el cual se obtienen las coordenadas de este y se hace una comparación con las coordenadas de de las fichas, si efectivamente coinciden estas coordenadas se procede a mover la ficha según el movimiento del mouse, una vez liberado el clic del mouse se toman las nuevas coordenadas de la ficha y se hace una búsqueda en la matriz de las celdas, si encuentra una celda en estas coordenadas hace una verificación determinando si la celda ya esta ocupada por otra ficha, si lo esta devuelve la ficha a su posición inicial utilizando las coordenadas iniciales de la ficha, sino coloca la ficha en la celda encontrada.  