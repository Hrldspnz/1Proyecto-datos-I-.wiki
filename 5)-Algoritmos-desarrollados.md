## Estos son los algoritmos desarrollados en el proyecto

1. Para crear el circuito se utiliza una lista doblemente enlazada mediante la cual se insertan dos tipos de nodos:
-El primero es una señal la cual se establece con una señal de 1 ó 0 dependiendo del usuario y el nombre de la ciudad, estas no tienen ningún nodo previo establecido.
-El segundo es una compuerta la cual se establece con el tipo de compuerta que indica el usuario, se establecen sus nodos previos necesarios y a partir de ellos se obtienen los datos necesarios para calcular el dato de la compuerta insertada .
La lista se va construyendo a medida que se insertan los nodos ya sean señales o compuertas y se establece como "node next" el nodo que sea insertado a pesar de que no este relacionados esto para poder obtener los datos de cada compuerta de manera sencilla, secuencial y ordenada de los datos de cada compuerta para construir la tabla de verdad del circuito.