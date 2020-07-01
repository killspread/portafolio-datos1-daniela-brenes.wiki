## Continuación Árboles B  
  
### Delete  
Es análoga a la inserción, pero un poco más complejo.   
  
**Caso 1:** hay una llave k que está en un nodo x el cual es una hoja y tiene más de (m/2) llaves.

**Caso 2:** la llave k pertenece a un nodo x que no es una hoja.   
--> 2a: Si el nodo predecesor tiene más llaves de las permitidas, se elimina k y se sustituye con la llave predecesora del nodo que tenía más de la cuenta.  
--> 2b: es muy parecido al 2a, pero se escoge la llave sucesora.  
--> 2c: ammbos nodos predecesor y sucesor tienen el mínmimo de repetidos.  
  
**Caso 3:**  
--> 3a: se quiere eliminar un nodo, y su predecesor, sucesor y raíz tienen el mínimo de nodos.  
--> 3b: el nodo sucesor tiene más del mínimo.  
  
## Árbol B+  
La data se almacena solo en nodos hoja. Las páginas internas solo se usan para guardar las llaves (dar estructura).  
  
## Árbol B* 
--> Cada nodo excepto la raíz tiene a lo sumo m hijos.  
--> Cada nodo excepto la raíz y las hojas, tienen al menos (2m-1)/3 hijos.  
--> La raíz tiene al menos 2 y a lo sumo 2((2m-2)/3)+1 hijos.  
  
Las inserciones se hacen sin hacer tanto split de nodos, prefiere hacer rotaciones internas.  
  
------------------------------------------------------------------------------------------------------  
Se realizó la Actividad #3 en grupos de 3 estudiantes.