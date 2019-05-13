Para poder ejecutar el programa primero debe tener instalado DrRacket.

![Logo](https://github.com/Jonathana1196/ChessHorse/blob/master/src/DrRacket.jpg)

Luego deberá ejecutar el programa PDC.rkt.

![PDC](https://github.com/Jonathana1196/ChessHorse/blob/master/src/PDC.png)

Además debe asegurarse de seleccionar el lenguaje racket.

![Lang](https://github.com/Jonathana1196/ChessHorse/blob/master/src/LangRacket.png)

Una vez que el programa se ha cargado diríjase hasta la parte final del mismo, donde encontrará una sección llamada test que contiene una  llamada a las primeras tres funciones principales como ejemplo.

![Test](https://github.com/Jonathana1196/ChessHorse/blob/master/src/Test.png)

Para poder ejecutar el programa deberá hacerlo utilizando una función a la vez, por lo que deberá comentar las restantes, para hacerlo deberá colocar un “;” antes de cada función como se indica a continuación:

![TestComentado](https://github.com/Jonathana1196/ChessHorse/blob/master/src/TestComentado.png)

Una vez se han comentado las funciones que no se desean ejecutar, deberá dirigirse a la esquina superior izquierda de la ventana principal y dar “click” al botón de run y entonces el programa comenzará a ejecutarse.

![Run](https://github.com/Jonathana1196/ChessHorse/blob/master/src/Run.png)

Si desea realizar unas pruebas personalizadas se deberá hacer de la siguiente manera:

* PDC-Sol: para ejecutar esa función debe tener la estructura como se muestra a continuación y deberá pasarle dos parámetros. El primero de ellos es el tamaño de la matriz, así si desea una que sea de tamaño 5x5 solo deberá colocar un 5 en la posición de “n”.  El segundo es una lista que contiene la posición para indicar dónde comenzará a buscar una solución, deberá sustituir “a” y “b” por la posición deseada, estas representan las coordenadas (i, j) de la matriz. Además “a” y “b” deben ser menores o iguales que “n”. 

![PDC-Sol](https://github.com/Jonathana1196/ChessHorse/blob/master/src/PDC-Sol.png)

* PDC-Todas: para ejecutar esa función debe tener la estructura como se muestra a continuación y deberá pasarle dos parámetros. El primero de ellos es el tamaño de la matriz, así si desea una que sea de tamaño 5x5 solo deberá colocar un 5 en la posición de “n”.  El segundo es una lista que contiene dos elementos para indicar la posición inicial donde comenzará a buscar todas las soluciones,  deberá sustituir “a” y “b” por la posición deseada, estas representan las coordenadas (i, j) de la matriz. Además “a” y “b” deben ser menores o iguales que “n”.

![PDC-Todas](https://github.com/Jonathana1196/ChessHorse/blob/master/src/PDC-Todas.png)

* PDC-Test: para ejecutar esa función debe tener la estructura como se muestra a continuación y deberá pasarle dos parámetros. El primero de ellos es el tamaño de la matriz, así si desea una que sea de tamaño 5x5 solo deberá colocar un 5 en la posición de “n”.  El segundo es una matriz solución.

![PDC-Test](https://github.com/Jonathana1196/ChessHorse/blob/master/src/PDC-Test.png)

Si se escogió una matriz de 5x5 deberá contener 5 listas que serán las filas de la matriz y en cada una de ellas deberá albergar 5 elementos que es el número de movimiento que realiza el caballo para llegar ahí. Por ejemplo:

![Matriz](https://github.com/Jonathana1196/ChessHorse/blob/master/src/MatrizPDCTest.png)

* PDC-Pintar: Abre una interfaz con una animación de los movimientos correspondientes a una de las soluciones al problema, representado en una matriz de colores donde el verde es la posición actual del caballo y el azul es el rastro de sus movimientos anteriores.

![Infinity](https://github.com/Jonathana1196/ChessHorse/blob/master/src/Infinity.png)

Cuando termina de pintar el recorrido se mostrará así.

![Endgame](https://github.com/Jonathana1196/ChessHorse/blob/master/src/Endgame.png)