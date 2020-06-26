Se realizó el quiz #7 al inicio de la clase.  

Después del quiz, se le preguntó a algunos estudiantes sobre el árbol AVL, Splay y Heap.  

Luego, en las parejas previamente establecidas para el quiz #6, se dieron 10 minutos para investigar sobre los árboles n-arios y los árboles B.  
  
## Árboles n-arios  
Se le define un número n, que es el máximo número de hijos que un nodo puede tener.  

No es tan fácil accesar al hijo de un nodo, ya que no se sabe cuántos hijos tiene (n). La estrategia es que el nodo padre le de acceso al nodo que está más a la izquierda, y establecer una relación entre los demás hijos (hermanos) para recorrerlos como una lista. Se le llama a este método _first child/next sibling_.  
  
## Árboles B  
Los árboles anteriores se han podido almacenar en la memoria principal (RAM), pero cuando ya la estructura crece requiere guardarse en el disco.  
  
En un árbol B de orden _m_, es decir, _m-ario_:  
--> Todas las hojas están en el mismo nivel (se asegura que está perfectamente balanceado).  
--> Nodos ahora son **páginas**.  
--> Todas las páginas internas, excepto la raíz, tienen un máximo de _m_ branches (no vacías), y un mínimo de _m_/2.  
--> Las llaves en cada página interna son: 1 - la cantidad de branches. Las llaves dividen a las ramas de la misma manera que un árbol de búsqueda.  
--> La raíz tiene un máximo de m branches.  
--> El propósito del árbol es reducir la profundidad del árbol, igual que el AVL, pero este sí está perfectamente balanceado. Esto para reducir la cantidad de accesos al disco duro.  
  
La idea es que las hojas estén llenas a la mayor cantidad posible, para que no se convierte el árbol en un árbol binario simple. Esto significa que todas las páginas tengan al menos _m_/2 branches, hasta _m_. Menos de _m_/2 no se permite.  
  
¿Cómo se escoge el orden (_m_)?  
Según el disco duro.  
  
--> Un árbol B creciendo hacia arriba (como un árbol normal).  
  
### Insertion  
--> Se busca la key por insertar en el árbol. Va a haber una ruta de búsqueda determinada por las llaves en las páginas.  
--> Si la llave no está en el árbol, la ruta de búsqueda termina en una hoja.  
--> Si la hoja no está llena, se hace la inserción.  
--> Si la hoja está llena, se hace un split.