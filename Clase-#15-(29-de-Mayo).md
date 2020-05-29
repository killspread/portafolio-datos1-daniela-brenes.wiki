Se hizo el cuarto quiz del curso.  

## Algoritmos de Ordenamiento  

¿Cómo podemos describir la eficiencia al comparar algoritmos de ordenamiento?  
Se escoge la operación del algoritmo que compara los dos valores, y se compara cuántas veces se hace la llamada con relación a la cantidad de elementos de la lista.  
  
### Selection Sort  
Si se mantiene una segunda lista de los elementos, implica usar más memoria. Por lo que Selection Sort compara valor por valor. Lo que hace es agarrar a un valor, y compararlos con los siguientes para ver si es menor. Si resulta que sigue siendo menor, se queda en su lugar. Pero si es mayor, va a hacer un swap con el otro valor comparado, para ordenar la estructura de menor a mayor. SelectionSort no es muy eficiente, pero sí es fácil de implementar.

### Bubble Sort  
A diferencia de SelectSort, para un ordenamiento ascendente, BubbleSort compara un elemento con su elemento adyacente, y de acuerdo a si es mayor o menor, hace swap o no entre esos dos adyacentes. Y así se continúa con la lista, comparado solo los elementos adyacentes. Este ordenamiento lo que causa es que la parte ordenada de la lista queda al final.