# Bitácora

Se inicia el tema de grafos, conceptos, terminología y algunos algoritmos relacionados.

# Apuntes de clase

## Grafos

* Son estructuras de datos generales 
* Se utilizan en sociología, Ing. eléctrica, industrial, química y otras áreas.

Grafo G
* Agrupa física o conceptualmente entidades. 
* Este compuesto de:
	* Vértices, nodos o puntos, que representan a cada una de las entidades. 
	* Aristas, arcos o líneas, que representan las conexiones entrenodos. 

Notacion para grafo : G = {V,A}
	              V= {1,4,5,7,8}  Nodes

A={(1,4),(4,1),(…),(…)} 

### Existen de dos tipos:

         * Dirigidos:La relación es bidireccional 
         * No dirigidos:La relación es unidireccional 

Sin embargo no es posible que exista una combinación entre estos tipos de grafos

### Conceptos:

* Adyacencia:

Se dice que un nodo es adyacente con otro cuando hay comunicación directa con otro nodo.

* Peso de arista

Requiere que el grafo posea peso. Si se le asigna un peso, todas las aristas necesitan peso.

El peso representa un costo asociado para trasladarse de un vértice a otro.

* Grado de un vértice

Pueden ser: 

* No Dirigidos:
Para grafos no dirigidos es la cantidad de aristas relacionadas con un nodo.

* Dirigido: 
Hay un grado de input y un grado de output 
      * Input: Son la cantidad de aristas que llegan hacia ese vértice.

      * Output: Son la cantidad de aristas que salen desde ese vértice.

* Rutas

Es un conjunto de vértices que crean la ruta de un V0 a un Vn. Donde V0 y Vn pueden ser el mismo vertice.
 
* Ruta simple 

Si todos los vértices en la ruta entre V0 y Vn son diferentes (no necesariamente V0 y Vn son distintos), se considera que es una ruta simple. 

* Ciclo 

Es una ruta simple donde v0 y vn son iguales. 

* Recorrer un grafo

Significa Visitar (sigue la misma idea que el concepto de "visitar" para árboles), todos los al menos una vez desde un nodo especifico.

* DAG (grafo directo Acíclico)

Un grafo donde no se forma ni un solo ciclo. 

* Grafos Conectados

Siempre existe una ruta (directa o indirecta) ente cualquier par de nodos del grafo. 

* Grafos fuertemente conectados 

Es conectado y dirigido. No tiene por qué ser rutas directas.

Un grafo puede implementarse mediante: 

* Matrices de adyacencia (arreglo bidimensional): Es mejor para grafos densos (con muchos arcos)

* Listas de adyacencia (Listas Enlazadas): Es mejor para grafos no tan densos 

### Matriz de adyacencia 
G = {V,A}

A= {(Vi,vj)}  se puede ir de vi a vj

Aij puede ser 0 o 1. 

0 si no hay relación, 1 en caso contrario y sí exista relación.

Son relaciones/comunicaciones directas. 

Si el peso= 0, entonces no hay arista.

Si se hace con pesos, entonces el 0 aplica igual, pero si hay relación se pone el valor del peso.

### Lista de Adyacencia

Cada elemento de la lista representa un nodo y tiene otra lista que representa las relaciones. 



## Métodos 
 
* Breadth-first

Utiliza una cola con los vertices marcados 

FIFO

Algoritmo: 
1. Toma un nodo inicial
1. Marca el escogido como visitado
1. Agrega a la cola los nodos a los que puedo ir desde el último visitado
1. Marca el primero como visitado (cola)
1. Repita hasta que no pueda agregar más a la cola

* Depth-First

Utiliza una pila/stack

LIFO

Algorirmo: 
1. Toma un nodo inicial
1. Marca el escogido como visitado
1. Agrega a la pila los nodos a los que puedo ir desde el último visitado 
1. Marca el ultimo como visitado (stack)
1. Repita hasta que la pila esta vacía

* Shortest-path: Dijkstra

Buscar la ruta más corta:  menor cantidad de aristas con la menor suma de pesos de un nodo especifico hacia todos los demás nodos del grafo.

Es un algoritmo ávido borá, esto quiere decir que toma la mejor decisión en el momento con la información que tiene.
