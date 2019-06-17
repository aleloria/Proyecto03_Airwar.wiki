
En este sección se explican los algoritmos y métodos mas relevantes para lograr la funcionalidad del juego.

* randomPathGenerator

Genera un número aleatorio de rango 0-n (n=cantidad de vertices del grafo) que representa un vertice dentro del array de la lista de adjacencia utilizada en la implementación del gráfo por cada indice existente dentro del array. Seguidamente crea conexiones para cada vertice del array con el vertice reresentado en el número aleatorio utilizando el método addEdge. Crea 2n conecciones, asegurandose de que el grafo quede completamente conectado

* addEdge

Crea una conección de un vertice dado A a un vertice dado B y viceversa, esto se hace mediante la creación de un nodo nuevo en la lista simple contenida en los indices de los vertices que se desean conectar. En dichos nodos se almacena una referencia a el vertice al cual se hace la conexión y el peso de la conexión (para generación del peso vease el siguiente algoritmo).

* generateWeight

Toma el array con las posiciones (x,y) de cada vertice en la interfaz gráfica y sus posiciones según cuadrante (cuadrantes posibles son: 1,2,3. El cuadrante 2 es el unico que contiene geografía marina en el mapa de juego), toma el vertice inicial y el vertice final, el cual es generado aleatoreamente en el método generatePath.
Seguidamente, calcula la distancia entre ambos vertices utilizando el teorema de pitágoras generalizado para distancia entre dos puntos dado por:
![](https://www.mathopenref.com/images/coord/dist.gif)
Con: D = distancia entre los puntos, dx = diferencia entre coordenadas x de cada punto, dy = diferencia entre coordenadas y de cada punto.

Si alguno de los puntos se encuentra en el cuadrante 1, entonces duplica el valor del peso calculado mediante el teorema matemático mencionado.



* Dijkstra

Retorna un array que contiene la ruta más corta entre un vertice inicial A y un vertice final B en un grafo dado. Utiliza el algoritmo Dijkstra para generar la información de la ruta más corta entre el nodo inicial dado y todos los nodos existentes dentro del grafo, seguidamente, mediante una función auxiliar, toma los datos relevantes unicamente a los nodos A y B especificados por el usuario.
