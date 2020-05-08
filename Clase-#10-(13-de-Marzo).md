## Clases Virtualizadas
Se firmó una lista al inicio de la clase haciendo constar que si se llega a virtualizar el curso, tenemos los recursos necesarios para esto, como internet, etc-

## Arreglos  
Los arreglos tienen limitaciones:  
--> Cambiar el tamaño del array es muy demandante en rendimiento, ya que habría que crear un nuevo arreglo y transferirle los datos del arreglo anterior.  
--> Los datos en el arreglo están justo uno al lado del otro secuencialmente en la memoria. Por lo que insertar elementos en el arreglo implica correr los demás de posición.

## Matrices  
Una matriz puede verse como un arreglo bidimensional, o como un arreglo de arreglos. Se declara como:  
**int [][] nums = new int [5][4]**

## Listas enlazadas  
Son estructuras de datos lineales en donde cada elemento (nodo) es un objeto separado y no necesariamente están secuencialmente en la memoria. También son estructuras de datos dinámicas: el número de nodos no es fijo, la lista puede crecer o disminuir según la demanda, y cualquier programa que necesite lidiar con una cantidad indefinida de objetos va a necesitar una lista enlazada.  
  
Un nodo contiene un campo de dato que es la referencia al otro nodo. Así se logra que los nodos no estén secuencialmente en memoria pero sí relacionados. Entonces, cada nodo está compuesto del dato y una referencia o dirección de memoria a otro nodo en la lista. El último nodo apunta a null en la referencia al otro nodo.  
  
También se vio a grandes rasgos cómo crear nuevos nodos, insertarlos y eliminarlos de una lista.  

## Clase de Repaso (Viernes 08 de Mayo)  
Se inició la clase con un Kahoot, se repasó el tema de Patrones de Diseño: según categorías de propósito (Creacional, Estructural y de Comportamiento) y sus respectivos ejemplos. También se repasó el tema de Patrones de Diseño, con énfasis en Model-View-Controller.