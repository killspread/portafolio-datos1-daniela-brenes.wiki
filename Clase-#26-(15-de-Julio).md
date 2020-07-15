# Estructuras de datos generales  
  
## Grafos  
Un grafo engrupa entidades físicas o conceptuales. Un grafo contiene:  
- Vértices / Nodos / Puntos  
- Aristas / Arcos / Líneas  
  
Un grafo se denota como: G = {V, A} donde V y A son conjuntos.  
Un grafo puede ser dirigido o no dirigido.  
  
**Dirigido:** líneas con dirección.
**No dirigido:** líneas con dirección.  
  
Una arista puede tener un peso asociado, es decir, el costo de su traslado (recorrerla).  
  
El **grado** de un nodo es la cantidad de aristas conectadas a él, en un grado no dirigido. En cambio, en un grafo dirigido hay un grado de input (aristas hacia él) y un grado de output (aristas que salen de él).  
  
Una ruta P es un conjunto de vértices que conforman el camino hacia un vértice. P = (v0, v1, v2, ... , vN). Si los vértices entre v0 y vN son diferentes, se tiene una **ruta simple**.  
  
Un **ciclo** es una ruta simple que inicia y termina en el mismo sitio.  
  
Un **DAG**, o grafo dirigido acíclico, es un grafo donde no hay ciclos.  
  
Un grafo es **conectado** si existe una ruta entre cualquier par de nodos que lo compongan.  
Un grafo **fuertemente conectado**, es un grafo conectado y dirigido.  
  
Se pueden representar grafos de dos maneras:  
- Un arreglo bidimensional (matriz de adyacencia)  
- Usando representación dinámica (lista de adyacencia)  
  
La elección depende del grafo. Si es muy denso (muchos arcos) es mejor una matriz de adyacencia.  
  
### 