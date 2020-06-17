Al principio de la clase se hizo una actividad de desahogo, para hablar de cosas negativas y positivas que trae el entorno virtual de estudio.  
Se hizo un repaso de árbolas binarios.  
  
### Operación "contains"
-> Retorna true si hay un nodo en árbol que tenga el item _element_ y retorna falso si no hay un nodo así.  
-> Si el árbol está vacío retorna falso, y sino hace una llamada recursiva en un subárbol, a la izquierda o derecha.  
-> Utiliza compareTo, que retorna positiva si es un valor mayor, negativo si es menor o 0 si es igual.  

### Operación "min/max"  
-> Busca el menor o mayor nodo del árbol.  
  
### Operación "insert"  
-> Para insertar, se recorre el árbol igual que la operación contiene. Si se encuentra ese mismo elemento, no se hace nada (no pueden repetirse), o se actualiza algo en el nodo. Sino, se inserta el elemento en la última posición de la ruta recorrida (cuando llega a un nodo hoja, su referencia al right o left es null).  
  
### Operación "delete"  
-> Es la operación más difícil.  
-> Se deben evaluar tres opciones:  
      - si el nodo es un nodo hoja  
      - si el nodo tiene un hijo  
      - si el nodo tiene dos hijos  
Cuando el nodo tiene dos hijos, la estrategia es reemplazar el nodo que voy a eliminar con el nodo de menor valor del subárbol derecho, o con el nodo de mayor valor del árbol izquierdo, y luego recursivamente elimino el nodo.