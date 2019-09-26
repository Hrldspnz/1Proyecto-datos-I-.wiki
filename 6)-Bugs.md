## Estos son los bugs encontrados:

1. Se encuentra un problema a la hora de insertar un nodo en la lista al final de esta, se resuelve por medio de un iterador. 

2. Aparece un error de puntero cuando intenta obtiene el dato del nodo anterior, se descubre que hay un error en la asignación del nodo anterior y se corrige en el iterador.

3. Al insertar una nueva señal si no hay nada en la lista aparece un error, se corrige con un if que indica que hacer en cada caso.

4. Al crear la interfaz se presentan errores entre los paneles creados, se soluciona con la herramienta de edición de paneles de netBeans.

5. Las compuertas al ser arrastradas dejan un rastro de estela y este no se borra, se soluciona con el método padre para dibujar.

6. Problemas con la linea que conecta las compuertas, no se arrastra con ellas, solucionado moviendo el rectángulo que verifica la contención de la linea 

7. Error al intentar setear mas de una conexión a una compuerta NOT, se soluciona con un if que solo permita una conexión, ademas se impide conectar una salida a la entrada de una señal ya que esta no posee entradas

8. Error al calcular el dato final del circuito, solucionado por medio de una funcion recursiva
 