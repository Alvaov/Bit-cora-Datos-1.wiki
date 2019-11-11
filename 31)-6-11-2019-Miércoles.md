# Bitácora 

Se explican los últimos contenidos del curso (algoritmo de Warshall, Árboles de expansión mínima, Prim y Kruskal). Se realiza la Actividad 4.

# Apuntes de clase

## Algoritmo de Warshall

Define una secuencia de matrices NxN de rutas P (cierre transitivo) en un grafo G representado por su matriz de  adyacencia. Se van agregando vértices con cada iteración. Indica si existe comunicación o no entre dos nodos. Se limita a calcular si existe una ruta o no, no calcula la mejor ruta, aplica únicamente para grafos dirigidos.

    P0[i,j]: Se pone un 1 si hay un arco entre Vi y Vj, 0 si no.
    P1[i,j]: 1 si hay comunicacion de Vi a Vj que pase por V1, 0 si no hay arco.


## Árboles de expansión mínima

Cualquier arco v-w de un grafo no dirigido es lo mismo que el arco w-v (precisamente por ser no dirigido). Una tarea común es determinar si para cualquier par de vértices, existe una ruta que los conecte.

En un grafo pueden existir varios árboles de expansión mínima. Es un subconjunto del grafo que está conectado y no tiene ciclos. Se busca el que tenga la menor suma de sus aristas.

Deben cumplirse tres condiciones:

* Si el grafo tiene n vértices, el árbol tendrá n - 1 aristas. 
* Existe una única ruta entre cualquier par de vértices en el árbol. 
* Si se agrega una arista en el árbol, se debe causar un ciclo. 

El algoritmo acepta un grafo no dirigido y devuelve un árbol de expansión mínima. 

Esto solo es posible para aquellos casos donde el grafo sea conectado.


## Algoritmo de Prim

Se va armando el árbol en etapas. Se elige una raíz y se van agregando aristas conforme se va seleccionando formación. 

En cada iteración se agregan los vértices con menor costo de entre las opciones disponibles.

## Kruskal

Ordena las aristas de menor a mayor y las va agregando de menor a mayor y solo agrega la línea si no hace un ciclo.

Genera varios arboles de expansión mínima.

Para agregar una arista de entre un nodo u a v, u y v tiene que pertenecer a arboles distintitos.