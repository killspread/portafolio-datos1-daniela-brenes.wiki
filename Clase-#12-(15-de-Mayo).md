Como las clases anteriores, se empezó con un Kahoot sobre los temas de la clase anterior.

## Continuación de Listas  
Vimos el código para un método deleteFirst que elimina el elemento del inicio de lista, y retorna ese elemento eliminado. Luego vimos el método displayList que imprime a la consola cada elemento de la lista, y el método find que recibe un valor, y recorre la lista hasta encontrar un Nodo cuyo data sea igual al valor ingresado, y lo retorna. También vimos una variación del método delete, al que se le ingresa un valor, y se recorre la lista hasta encontrar al Nodo cuyo data es igual a dicho valor, y se elimina y retorna.  

También se vio que para incrementar la eficiencia del programa, se puede agregar una referencia al último elemento de la lista.  

### Lista Doblemente Finalizada
Esta lista contiene un atributo last, que apunta al último elemento. Vimos los mismos métodos anteriores pero con esta nueva implementación.

### Lista Doblemente Enlazada  
Este tipo de lista permite ser recorrida en dos sentidos (atrás y adelante), ya que cada Nodo va a tener ahora dos ferencias, next y prev (apuntan al nodo siguiente y anterior respectivamente). Vimos varios métodos, como insertFirst, insert en cualquier posición y demás, con la diferencia de que su código es un poco más extenso por el hecho de tener que manejar más punteros.

### Listas Circulares  
Estas listas dejan de ser exclusivamente lineales, ya que el último nodo va a apuntar al primer nodo, permitiendo recorrer toda la lista desde cualquier nodo. Vimos sus respectivos métodos de insert, delete y demás.