Se hizo el quiz #9 del curso.  
  
## Algoritmo de Floyd  
Se usa para obtener la ruta más corta de cualquier nodo a cualquier otro nodo. Habría que recorrer Dijkstra varias veces. Por eso se usa el algoritmo de Floyd que utiliza programación dinámica para averiguar esta ruta.  
  
Este algoritmo representa al grafo como una matriz Do con pesos. Si un arco no existe, el valor es infinito. La diagonal de la matriz debe ser igual a 0.  
 
Luego se genera otra matriz Qo. La diagonal también es cero. Si hay infinitos en Do, se colocan en Qo ceros en la misma posición. Y en los casos (i,j) donde sí hay comunicación, se pone el número de la fila en ese momento.  
  
Luego, se van generando matrices D1, D2, D3, ... al igual que Q1, Q2, Q3... 
Para calcular los valores en cada posición de la matriz *k* de las *n* iteraciones se usa la fórmula:  
  
Dk[i,j] = minimum ( Dk-1[i,j] , Dk-1[i,k] + Dk-1[k,j] )  
  
Para rellenar las matrices Qk:  
  
            Qk-1[i,j]  si  Dk-1[i,j]  <=  Dk-1[i,k] + Dk-1[k,j]
Qk[i,j] = 
            Qk-1[k,j]  si  Dk-1[i,j]  <=  
