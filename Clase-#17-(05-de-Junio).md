Se realizó el Quiz #5.

## QuickSort  
Uno de los algoritmos de ordenamiento más populares. Se calcula un pivot, y se colocan dos apuntadores en el índice mayor y el menor de la lista. El QuickSort compara ambos apuntadores, para ver si el mayor tiene un valor mayor que el pivot, y si el menor tiene un valor menor que el pivot, y si esto no se da, se les hace un swap. Los apuntadores se mueven a través de la lista, comparándolos con el pivot.  
Su rendimiento es similar al del MergeSort.  

## Radix Sort  
Tiene un enfoque diferente al resto de los algoritmos de ordenamiento.  
_Radix_ significa la base de un sistema decimal.  
Del arreglo principal se crean otros dos arreglos.  
El primero, uno de 9, se utiliza para contar cuántos elementos del array principal tiene en sus unidades un 0, un 1... hasta 9.  Después, se van sumando los valores en el array, acumulando los anteriores a él.  
  
Una vez hecho esto, se agarra un valor del array principal, nos fijamos en su dígito _x_ de las unidades. Vamos a la posición _x_ del primer subarray, y a su elemento se le resta uno. Esta es la posición en la que vamos a colocar el elemento del array principal en el segundo subarray. Y así continuamente. **Si se ocupa acceder a un elemento del primer subarray otra vez, se le resta uno otra vez (se acumulan las restas)**. Después de esta iteración, los elementos quedan acomodados en el segundo subarray en orden de sus unidades.  
  
Este proceso se sigue haciendo con las decenas, centenas y así sucesivamente, utilizando como array principal, al segundo subarray anterior ordenado por unidades (u otro).