## Estos son los algoritmos desarrollados en el proyecto

1. Para crear el circuito se utiliza una lista doblemente enlazada mediante la cual se insertan dos tipos de nodos:

-El primero es una señal la cual se establece con una señal de 1 ó 0 dependiendo del usuario y el nombre de la ciudad, estas no tienen ningún nodo previo establecido.

-El segundo es una compuerta la cual se establece con el tipo de compuerta que indica el usuario, se establecen sus nodos 
previos necesarios y a partir de ellos se obtienen los datos necesarios para calcular el dato de la compuerta insertada.
La lista se va construyendo a medida que se insertan los nodos ya sean señales o compuertas y se establece como "node next" el nodo que sea insertado a pesar de que no este relacionados esto para poder obtener los datos de cada compuerta de manera sencilla, secuencial y ordenada de los datos de cada compuerta para construir la tabla de verdad del circuito.

2. Para el dibujado de compuertas y que tipo poseen se crea un vector para almacenar las compuertas dibujadas, otro para las lineas de conexion

-El vector de compuertas almacena nombre, posicion y un nodo asociado perteneciente a la lista enlazada de la parte logica de las compuertas. En el primer panel se tienen compuertas predefinidas que funcionan para definir el tipo de la compuerta que se quiere obtener.

-El vector de las lineas almacena los puntos para crear la linea, en su creacion al indicar el pirmer punto de conexion(salida) se guarda el nodo que tiene la compuerta sobre la que es creado en una variable temporal y en el segundo punto de conexion(entrada) se establece el nodo temporal como su previo