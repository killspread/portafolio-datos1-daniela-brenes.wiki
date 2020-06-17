Al inicio de la clase se resolvieron algunas dudas del proyecto 1, que se entrega hoy en la noche.  

## Estructuras de datos jerárquicas  
# Árboles  
Combina las ventajas de los arreglos ordenados y las listas enlazadas. Permite búsquedas rápidas e inserciones y eliminaciones rápidas.  
Los árboles están conformados por nodos unidos por aristas. Los nodos se representan como círculos y las aristas como líneas. Los nodos están conformados por un dato (un objeto) y una referencia. Los árboles tienen teoría matemática detrás de ellos, y son la especialización de un grafo.  
Los árboles son pequeños en su parte alta y grandes en la parte baja (al revés que los de la vida real). Hay muchos tipos de árboles:  
-> Árboles binario  
-> Heap Trees  
-> AVL  
-> Splay  
-> B, B+, B*  
-> Árboles de expresión  
-> Árboles n-arios  

Los árboles se dividen en niveles, y los nodos que están arriba son los padres. Nodos en el mismo nivel no tienen por qué tener relación. Las líneas punteadas dermacan una ruta, y solo existe una ruta para llegar a un nodo. Pueden haber subárboles.  

Tienen aplicaciones: para implementar archivos de sistema, organizar datos que ocupan estar organizados. En bases de datos, la info se almacena en árboles B. Se utilizan en algoritmos de compresión.  

**Recorrer el árbol** de nodo en nodo resulta en una secuencia de nodas, o sea, una rata.  
**Raíz**: es el nodo en la parte más alta del árbol. Solo hay una raíz por árbol.  
Cualquier nodo (excepto la raíz) tiene exactamente una **arista** que va hacia arriba a otro nodo. El nodo de arriba se llama **nodo padre**.  
Cualquier nodo puede tener aristas hacia abajo. Los nodos debajo son los **nodos hijos**.  
Un nodo que no tiene hijos se llama una **hoja**.  
Nodos con el mismo padre son **hermanos**.  
El largo de un ruta es la cantidad de aristas en ella. El largo de una ruta de un nodo a sí mismo es 0.  
La **profundidad** de un nodo es el largo de la ruta única de la raíz hasta él.  
La raíz está a una profundidad de cero.  
La **altura** de un nodo es el largo de la ruta más larga desde el nodo a una hoja.  
Un nodo es **visitado** si un programa recorre el árbol y llega al nodo para hacer una operación en él.  
**Traverse a tree:** visitar todos los nodos en un orden específico.  

## Árbol binario  
-> Un nodo en el que cada nodo tiene máximo dos hijos.  
-> Los dos hijos se llaman hijo izquierda e hijo derecha.  
-> Si la key del hijo izquierdo es menor que la key del padre, y la key del hijo derecho es mayor o igual, se le llama un **árbol binario de búsqueda**.  

Dependiendo del orden de inserción, el árbol puede volverse inbalanceado.  
Los árboles se pueden implementar con arreglos o con estructuras dinámicas enlazadas. 