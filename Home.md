## 1) Descripción del proyecto
Versión mejorada del juego 2048, donde el jugador puede seleccionar la base numérica en la que desea ver los números del juego. Además de tener un agregado de una tabla de posiciones con los 10 mejores puntuaciones locales.

## 3) Algoritmos

### 3.1) Detectar el teclado

Para la detección de las teclas se utiliza pygame. Despued de que el juego confirme que puedes utilizar tu nickname (explicado en el punto 3.), pygame se va iniciar.
Se crea una venta muy pequeña que será sólo utilizada para la detección del teclado.
La primer detección que se hace, es si se presionó alguna tecla, luego revisa si la tecla presionada sirve para mover, es decir, si presionó alguna flecha o alguna tecla del WASD.

### 3.2) Encontrar números diferentes de "0"
Cuando el juego sabe hacia que dirección deseas mover, va revisar todos las posiciones de la matriz, y almacena todos los números diferentes de "0" en un array. 

### 3.3) Mover los numeros
Si la tecla presionada fue para mover la matriz en forma vertical (flecha izquierda, a, flecha derecha, d), el juego empezará a mover, empezando con el número más cercano a la esquina superior derecha/izquierda (izquierda si mueve a la izquierda y derecha si mueve a la derecha) y terminando en el número más cercano a la esquina inferior izquierda/derecha (izquierda si mueve a la derecha, derecha si mueve a la izquierda). Cada número se moverá cuántas veces pueda mientras cumpla con las siguientes 3 reglas
a) Si el numero que se encuentra a su lado, en la dirección que desea moverse, es igual a 0

b) Si el número que se va mover y el numero que se encuentra a su lado, en la dirección que desea moverse, son iguales.

c) Si la posición que se desea mover no se encuentra en ninguno de estos valores [-1,y] [4,y] [x,-1] [x,4].

### 3.4 Sumar números
Si la pinto 3.3.c) se cumple, el programa agregará en el número a la par o vecino en la dirección seleccionada, la suma de ambos números, y en la posición del número que se desea mover un 0.

### 3.5)El jugador gana si alguno de sus números llega a 2048
A la hora de hacer la suma de números, el juego revisa si esta suma es igual a 2048, si esto se cumple el jugador ha ganado y se le presentará la tabla de posiciones
### 3.6)Pierdes a la hora de no poder ejecutar movimientos, o al haber superado los 5:00 min de juego.