## Árbol de expansión mínima  
En un subconjunto del grafo que contiene todos los vértices cuyas aristas tienen la suma de los pesos mínimos.  
Un árbol es un subconjunto del grafo que está conectado y no tiene ciclos.  
--> Si tiene n vértices, tiene n-1 aristas.  
--> Existe una ruta única entre cualesquiera dos vértices.  
--> Si se agrega un vértice, esto resulta en un ciclo.  
  
El árbol de expansión se encuentra con el algoritmo de Prim o el algoritmo de Kruskal.  
  
### Algoritmo de Prim  
El árbol crece en etapas sucesivas. En cada etapa, un nodo se escoge como la raíz, y se agrega una arista y el vértice asociado al árbol.  
En cualquier punto, tenemos un grupo de vértices que ya se han incluido en el árbol.  

### Algoritmo de Kruskal  
Selecciona aristas en orden del peso más pequeños y acepta un vértice si no causa un ciclo. Mantiene un bosque (colección de árboles). Inicialmente todos son árboles de un solo nodo. Añadir una arista fusiona dos árboles en uno. 