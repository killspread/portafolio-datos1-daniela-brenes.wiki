Se realizó una actividad en parejas para analizar la operación delete en árboles binarios.  
  
## Árboles AVL  
Árbol perfectamente balanceado: todos sus nodos hoja en el mismo nivel.  
Cada nodo de un árbol AVL tiene un factor de balance (la altura del subárbol derecho menos la altura del subárbol izquierdo). Si da 0, está perfectamente balanceado.  
  
**-> Operación insert**:  
Hay que validar si el árbol sigue balanceado después de cada inserción, y si se violó la condición de balanceo, hay que restaurar el árbol por medio de rotaciones. Solo los nodos en la ruta desde la inserción a la raíz se pudieron haber desbalanceado.  
Se procede de misma manera que en los árboles binarios, con la diferencia de verificar el desbalanceo.  
  
Se aplicó el quiz #6.