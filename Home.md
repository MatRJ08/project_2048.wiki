## 1) Descripción del proyecto
Versión mejorada del juego 2048, donde el jugador puede seleccionar la base numérica en la que desea ver los números del juego. Además de tener un agregado de una tabla de posiciones con los 10 mejores puntuaciones locales.

## 3) Algoritmos

### 3.1) Detectar el teclado

Para la detección de las teclas se utiliza pygame. Despued de que el juego confirme que puedes utilizar tu nickname (explicado en el punto 3.), pygame se va iniciar.
Se crea una venta muy pequeña que será sólo utilizada para la detección del teclado.
La primer detección que se hace, es si se presionó alguna tecla, luego revisa si la tecla presionada sirve para mover, es decir, si presionó alguna flecha o alguna tecla del WASD.

### 3.2) Mover los números
Cuando el juego sabe hacia que dirección deseas mover, it's going to check all the positions of the 2 dimensions array, and store in another array all the numbers that aren't "0". After that, it proceeds to move the numbers. If you want move to the right of to the left 

### 3.?)You win if some of your numbers/blocks reach 2048
The game detects when 

### 3.?)You louse when you cant move or when you overpass the 5:00 of game-play 