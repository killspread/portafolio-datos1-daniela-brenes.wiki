Hicimos un repaso de Select Sort y Bubble Sort.

## Insertion Sort  
Su rendimiento es mejor si una parte de la estructura ya está ordenada. Agarra el primer elemento de la parte no ordenada, y luego recorre la parte ordenada hasta encontrar una posición en la que el elemento anterior sea menor al elemento que se quiere posicionar, y que el de la derecha sea mayor.

## Shell Sort  
Está basado en el Insertion Sort, y es bueno para arreglos de tamaños medios (miles de elementos). Divide la lista social en sublistas, y las ordena usando Selection Sort. Utiliza un "gap", que dicta de cuántos en cuántos elementos comparar. Si el gap es 4, se compara de 4 en 4 elementos. No hay un estándar para cuál gap escoger. Después de comparar y hacer swap a los elementos de 4 en 4, se hace otra iteración con el gap (h) a la mitad, o sea, 2. Y así sucesivamente, hasta llegar a un h = 1. Para el curso, se va a usar de gap inicial, la mitad del total de elementos.

## Merge Sort  
La lista se divide en dos, y a cada una se le aplica Merge Sort, y al tenerlas acomodadas, esas dos listas se comparan para por fin tener toda la lista organizada. Las sublistas a su vez se dividen aún más, hasta tener N sublistas de solo un elemento y se ordenan a ir comparando los valores menores de cada sublista.