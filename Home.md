## 1) Descripción del proyecto
Versión mejorada del juego 2048, donde el jugador puede seleccionar la base numérica en la que desea ver los números del juego. Además de tener un agregado de una tabla de posiciones con los 10 mejores puntuaciones locales.

## 2) Planificación y administración del proyecto

### 2.1) Historias de usuario y features de usuario:

Historia:

a) Yo como usuario deseo seleccionar el nickname que voy a utilizar 

Features:

a.1) Escribir nickname

Historia:

b) Yo como jugador quiero seleccionar la base numérica

Features:

b.1) Seleccionar decimal
b.2) Seleccionar octal
b.3) Seleccionar hexadecimal
b.4) Seleccionar binario

Historia:

Yo como usuario deseo mover el tablero de juego

Features:

c.1) Mover todos los números lo más a la derecha posible.
c.2) Mover todos los números lo más a la izquierda posible.
c.3) Mover todos los números lo más hacia abajo posible.
c.4) Mover todos los números lo más hacia arriba posible.

Historia:

d) Yo como usuario deseo saber si perdí o gané

Features:

d.1) Mostrar mensaje "has ganado", leaderboard más puntuación

d.2) Mostrar mensaje "has perdido", leaderboard más puntuación

### 2.2) Distribución de historias de usuario por criticalidad

Las historias se ordenara de desde la que posee el valor más alto hasta la del valor mínimo

a)Mover tablero

b)Seleccionar nickname

c)Seleccionar base

d) Saber si perdió o ganó

### 2.3) Descomposición de story por tareas

2.3.1) Primera Iteracion Semana 1

Creación de la impresión del tablero y  generador de números aleatorios. Creación del movimiento y suma de números. Se encargó Mathew Rojas

2.3.2) Segunda Iteracion. Semana 2
Creación del leaderboard, tiempo de juego, menús de selección (:


## 3) Algoritmos

### 3.1) Detectar el teclado

Para la detección de las teclas se utiliza pygame. Después de que el juego confirme que puedes utilizar tu nickname (explicado en el punto 3.), pygame se va iniciar.
Se crea una venta muy pequeña que será sólo utilizada para la detección del teclado.
La primer detección que se hace, es si se presionó alguna tecla, luego revisa si la tecla presionada sirve para mover, es decir, si presionó alguna flecha o alguna tecla del WASD.

### 3.2) Encontrar números diferentes de "0"

Cuando el juego sabe hacia que dirección deseas mover, va revisar todos las posiciones de la matriz, y almacena todos los números diferentes de "0" en un array. 

### 3.3) Mover los números
Si la tecla presionada fue para mover la matriz en forma vertical (flecha izquierda, a, flecha derecha, d), el juego empezará a mover, empezando con el número más cercano a la esquina superior derecha/izquierda (izquierda si mueve a la izquierda y derecha si mueve a la derecha) y terminando en el número más cercano a la esquina inferior izquierda/derecha (izquierda si mueve a la derecha, derecha si mueve a la izquierda). Cada número se moverá cuántas veces pueda mientras cumpla con las siguientes 3 reglas

a) Si el numero que se encuentra a su lado, en la dirección que desea moverse, es igual a 0.

b) Si el número que se va mover y el numero que se encuentra a su lado, en la dirección que desea moverse, son iguales.

c) Si la posición que se desea mover no se encuentra en ninguno de estos valores [-1,y] [4,y] [x,-1] [x,4].

### 3.4 Sumar números

Si la pinto "3.3.c)" se cumple, el programa agregará en el número a la par o vecino en la dirección seleccionada, la suma de ambos números, y en la posición del número que se desea mover un 0.

### 3.5)El jugador gana si alguno de sus números llega a 2048

A la hora de hacer la suma de números, el juego revisa si esta suma es igual a 2048, si esto se cumple el jugador ha ganado y se le presentará la tabla de posiciones.

### 3.6)Pierdes a la hora de no poder ejecutar movimientos, o al haber superado los 5:00 min de juego.

Para el juego analizar que el jugador haya perdido, analiza cada número de la matriz y busca que cumpla estas condiciones:

a) Que sea diferente de 0.

b) Que sus vecinos en las cuatro direcciones, sean diferentes a si mismo.

Además de esto el juego posee un contador en milisegundos, el cual se define en 3000 milisegundos, lo cual se traduce a 5 min. Este contador va ir disminuyendo en 1 milisegundos al final del while principal, el cual posee un time-sleep de 1 milisegundo. Al el contador llega a ser igual o menor que 0, el jugador pierde (esto es verificado a la hora de presionar una tecla y al inicio del while) y se le muestra la tabla de posiciones.

### 3.7) Almacenar puntuación

Cada vez que dos número son sumados "3.4", el juego toma esa suma, y la suma a una variable que fue definida en 0 al inicio del programa.

### 3.8) Agregar puntuación a la tabla de posiciones

A la hora de ganar o perder el juego revisa el archivo "scores.txt" y lo lee línea por línea. Cada una de estas líneas son almacenadas en un array principal. El juego cada un de los strings del array con un string.split("= "), creando un nuevo array que tenga almacenado, en la posición [0] el nombre del jugador y en la posición [1] su puntuación. Teniendo esto el juego revisa si la puntuación del jugador actual es mayor a la de alguna de las almacenadas recientemente si es así efectúa alguna de las siguientes acciones.

a) Si es sólo es mayor a la última posiciones, se almacena en la ultima posición.

b) Si encuentra que es mayor a cualquier otra posición (es decir que aún no haya llegado a la última), primero en el array principal, empieza a mover desde la penúltima posición, todos los números una posición más, hasta llegar al de la posición a la que es mayor, esa posición la iguala al nombre y a la puntuación del jugador actual. Es decir, si la nueva puntuación es mayor a la puntuación en la posición del array [7], empieza a mover desde la posición [8]
 (recordando que el array empieza en 0, y que la tabla de pociones sólo almacena 10 puntuaciones), todas las puntuaciones una posición a la derecha, quedando la de la posición [8] en la posición [9], la de la posición [7] en la [8] y la nueva puntuación en la posición [7].

Si la puntuación es menor a la menor del array principal, no es agregada a ningún lado.

### 3.9) Mostrar tabla de puntuaciones

El programa va abrir el archivo "scores.txt" y lo va leer linea por linea, cada una de estas lineas serán almacenadas en un array, que más tarde será recorrido y mostrado al usuario con un header que dice "---leaderboard---".

### 3.10) Escoger un nickname

Como primera instancia al correr el juego, se le va mostrar al usuario la tabla de posiciones y se le va solicitar que digite un nickname, para que el nickname sea aceptado se deben cumplir dos condiciones

a) Que no este presente en la tabla de posiciones

b) Que posea exactamente 3 caracteres (esto con la idea de parecer un leaderboard indie)

Si estas condiciones no se cumplen se volverá a imprimir el leaderboard y se le volverá a solicitar al usuario que digite un nickname.

### 3.11) Escoger una la base númerica

Luego de que el juego acepte el nickname digitado por el usuario, el juego le enseñara un menú con las cuatro opciones de bases númericas.

1.Decimal 
2.Octal
3.Hexadecimal
4.Binario

El usuario debe digitar alguno de los números con los que esta listadas las opciones, después de esto el juego almacenara en una variable la base seleccionada

### 3.12) Mostrar juego

El juego lo primero que hace es recorrer la matriz y imprimirla linea por linea de arriba a abajo, luego imprime el nickname del usuario con su puntuación actual.

La matriz en un inicio es definida, con un cero en cada una de sus posiciones y se imprime al inicio del juego y cada vez que se efectúa un movimiento.

### 3.13) Generación de "2" aleatorios

A la hora de realizar la primera impresión o algún movimiento el juego va generar un "2" en una posición aleatoria.
Para lograr esto el juego define las variables "x" y "y" en un numero aleatorio del 0 al tres, luego verifica que en la matriz la posición [x][y], sea sea igual a 0, si esto se cumple a esa posición le da un valor de 0, si eso no se cumpĺe el programa verifica si existe algún "0" en la matriz, si es así, repite el paso.

### 3.14) Cambiar números a base escogida

Cada vez que el juego desea imprimir la matriz, este verifica la variable de la base seleccionada por el usuario, si la base es decimal lo imprime de manera normal ya que el juego siempre se está ejecutando en esta base, si de lo contrario, la base seleccionada no es decimal, el juego va transcribir de cada fila,  numero por numero, la matriz, utilizando el método de dividir el numero por la base y tomar los residuos, y imprime fila por fila los nuevos números transcritos.