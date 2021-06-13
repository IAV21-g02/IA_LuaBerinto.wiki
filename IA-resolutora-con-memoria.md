En este apartado trataremos las distintas estrategias investigadas y finalmente implementadas para nuestra **IA resolutora de laberintos con memoria**.

# Algoritmos investigados

Tras haber definido finalmente un algoritmo capaz de construir laberintos que contasen con las especificaciones que deseábamos, el siguiente paso consistía en investigar distintas formas de recorrerlo y llegar a la casilla de salida. 

## Algoritmo de la **mano derecha**

El algoritmo de la **mano derecha** es sin lugar a dudas el algoritmo resolutor de laberintos más conocido, incluso fuera del ámbito de la programación.

Su implementación es relativamente sencilla. Consiste en recorrer colocando al inicio del trayecto la mano derecha (o la izquierda, es indiferente mientras no se cambie en medio de ejecución) sobre una de las paredes y recorriésemos el laberinto tomando las bifurcaciones o los caminos que hiciesen que nunca despegásemos dicha mano de la pared.

Sin embargo, pese a ser sencillo, en pocas ocasiones el más eficiente o idóneo para resolver laberintos. Es también relevante que en determinadas distribuciones de laberintos no es capaz de encontrar la salida. En la siguiente imagen mostramos un ejemplo de laberinto irresoluble mediante el algoritmo de la mano derecha.

    (IMAGEN EN PAINT :))

Por los motivos expuestos previamente decidimos continuar con nuestra investigación en busca de algoritmos más eficientes y robustos que fuesen asequibles de implementar, sin descartarlo en el caso de que nuestra búsqueda no fuese satisfactoria.

## Algoritmo de **Tremaux**

Nuestra primera aproximación al algoritmo de **Tremaux** ocurrió antes incluso de saber que se trataba de un algoritmo ya definido y no sólo sacado de nuestra mente. Pensando en como podíamos mejorar el algoritmo de la **mano derecha**, se nos ocurrió guardarnos en una **pila** las **bifurcaciones** que nos encontrásemos explorando el laberinto y cuando las hubiésemos recorrido y comprobado que no hemos llegado a la salida, retroceder hasta la bifurcación anterior y repetir.

Poco tiempo después, mientras seguíamos investigando, encontramos específicamente el proceso a seguir para resolver laberintos:

- No trates de seguir el mismo camino **dos veces**.
- Si llegas a una **bifurcación** que no has visitado nunca puedes **ir por cualquiera** de los caminos que confluyen en dicha casilla.
- Si llegas a un **callejón sin salida** o a un **cruce** que ya habías **visitado** retrocedes camino hasta la intersección anterior.

        (si se pueden meter gifs, meter uno aquí con la explicación estaría rechulon)

Puesto que la implementación de este algoritmo era relativamente sencilla si representábamos nuestro laberinto en forma de grafo decidimos apostar por esta implementación. Además encontramos otra ventaja a la hora de realizar esta implementación: podíamos combinarla con el algoritmo de **Dijkstra**, también de la teoría de grafos, para obtener el camino más corto a los objetos una vez nos encontremos con el NPC que los necesita.

# Implementación

## Script Grafo:
Este script se encarga principalmente de la creación y funcionalidad del Grafo del juego que representa el laberinto.
El grafo estará representado por un diccionario, que guardará un objeto de la clase NODE con su correspondiente Índex(Conjunto de coordenadas que indican su posición en la matriz que contiene todo el conjunto de casillas).
En este mismo script encontramos la implementación de esa clase Node, cada nodo guarda su posición(INDEX), si ya ha sido visitado o no por el jugador,y una lista de los nodos adyacentes(successors) a los que se puede acceder desde él (y que se completa al crear el grafo).
Por último, en este mismo script se puede encontrar la clase dijkstra, que recibe un grafo, la posición inicial y a posición final, aplica el algoritmo sobre el grafo.

## Script LaberintoManager:
Es la clase principal, implementada por un singleton, ya que será única para todo el juego.
Se contiene todos los métodos de gestión de las casillas, conteniendo la matriz principal que guarda dichas casillas y el grafo que representa el laberinto.
Entre otras cosas es la clase encargada de crear el laberinto al principio del juego aplicando el algoritmo de Prim, de crear os objetos  y los NPCs en sus posiciones(elegidas mediante Halton)y de crear las misiones iniciales para cada NPC que luego el jugador tendrá que realizar.

## Script Jugador:
Se trata de la clase que contiene la funcionalidad principal del jugador, en esta implementamos los métodos tanto para el movimiento del jugador, como para su sistema de memoria, y para la resolución de misiones entre otros.

## Script Casilla:
Se encarga de la gestión de los muros de la casilla, cada casilla contiene cuatro muros en las cuatro posibles direcciones.
En la creación del laberinto, estos muros pueden ser desactivados o no, permitiendo o bloqueando el acceso a las distintas casillas vecinas y creando asi los distintos pasillos que conforman el laberinto.
También se encarga del sistema del encendido de luces.

## Script CasillaTrigger
se encarga de gestionar la colisión del jugador con las casillas, cuando el jugador llega a una casilla esta se marca como visitada, y se actualiza la información del jugador, como la casilla actual en la que esta el jugador o la dirección en la que este tiene que moverse.

## Script Muro
gestiona los muros de cada casilla, cada muro contiene su orientación respecto a la casilla a la que pertenece, si esta activo o no, y los métodos para activarlo y desactivarlo.

## Script ObjetivoBehaviour
## Script NPC
