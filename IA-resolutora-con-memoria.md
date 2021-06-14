En este apartado trataremos las distintas estrategias investigadas y finalmente implementadas para nuestra **IA resolutora de laberintos con memoria**.

# Algoritmos investigados

Tras haber definido finalmente un algoritmo capaz de construir laberintos que contasen con las especificaciones que deseábamos, el siguiente paso consistía en investigar distintas formas de recorrerlo y llegar a la casilla de salida. 

## Algoritmo de la **mano derecha**

El algoritmo de la **mano derecha** es sin lugar a dudas el algoritmo resolutor de laberintos más conocido, incluso fuera del ámbito de la programación.

Su implementación es relativamente sencilla. Consiste en recorrer colocando al inicio del trayecto la mano derecha (o la izquierda, es indiferente mientras no se cambie en medio de ejecución) sobre una de las paredes y recorriésemos el laberinto tomando las bifurcaciones o los caminos que hiciesen que nunca despegásemos dicha mano de la pared.

Sin embargo, pese a ser sencillo, en pocas ocasiones el más eficiente o idóneo para resolver laberintos. Es también relevante que en determinadas distribuciones de laberintos no es capaz de encontrar la salida. En la siguiente imagen mostramos un ejemplo de laberinto irresoluble mediante el algoritmo de la mano derecha.

![image](https://github.com/IAV21-g02/IA_LuaBerinto/blob/main/wiki/LaberintoIrresolubleManoDcha.png)

Por los motivos expuestos previamente decidimos continuar con nuestra investigación en busca de algoritmos más eficientes y robustos que fuesen asequibles de implementar, sin descartarlo en el caso de que nuestra búsqueda no fuese satisfactoria.

## Algoritmo de **Tremaux**

Nuestra primera aproximación al algoritmo de **Tremaux** ocurrió antes incluso de saber que se trataba de un algoritmo ya definido y no sólo sacado de nuestra mente. Pensando en como podíamos mejorar el algoritmo de la **mano derecha**, se nos ocurrió guardarnos en una **pila** las **bifurcaciones** que nos encontrásemos explorando el laberinto y cuando las hubiésemos recorrido y comprobado que no hemos llegado a la salida, retroceder hasta la bifurcación anterior y repetir.

Poco tiempo después, mientras seguíamos investigando, encontramos específicamente el proceso a seguir para resolver laberintos:

- No trates de seguir el mismo camino **dos veces**.
- Si llegas a una **bifurcación** que no has visitado nunca puedes **ir por cualquiera** de los caminos que confluyen en dicha casilla.
- Si llegas a un **callejón sin salida** o a un **cruce** que ya habías **visitado** retrocedes camino hasta la intersección anterior.

Puesto que la implementación de este algoritmo era relativamente sencilla si representábamos nuestro laberinto en forma de grafo decidimos apostar por esta implementación. Además encontramos otra ventaja a la hora de realizar esta implementación: podíamos combinarla con el algoritmo de **Dijkstra**, también de la teoría de grafos, para obtener el camino más corto a los objetos una vez nos encontremos con el NPC que los necesita.

# Implementación
Principales Scripts

## Script Grafo:
Este script se encarga principalmente de la creación y funcionalidad del Grafo del juego que representa el laberinto:
- El grafo estará representado por un **diccionario**, que guardará un objeto de la clase **Node** con su correspondiente **Índex**(Conjunto de coordenadas que indican su posición en la matriz que contiene todo el conjunto de casillas).
- En este mismo script encontramos la implementación de esa clase **Node**, cada nodo guarda su posición(INDEX), si ya ha sido visitado o no por el jugador,y una lista de los nodos adyacentes(successors) a los que se puede acceder desde él (y que se completa al crear el grafo).
- Por último, en este mismo script se puede encontrar la clase **dijkstra**, que recibe un grafo, la posición inicial y a posición final, aplica el algoritmo sobre el grafo.

## Script LaberintoManager:
Es la clase principal, implementada por un **singleton**, ya que será única para todo el juego.
Contiene todos los métodos de gestión de las casillas, conteniendo la matriz principal que guarda dichas casillas y el grafo que representa el laberinto.

Entre otras cosas es la clase encargada de crear el laberinto al principio del juego aplicando el algoritmo de **Prim**, de crear los objetos  y los NPCs en sus posiciones utilizando la secuencia de **Halton** y de crear las misiones iniciales para cada NPC que luego el jugador tendrá que realizar.

## Script Jugador:
Se trata de la clase que contiene la funcionalidad principal del jugador. 

En esta implementamos los métodos tanto para el movimiento del jugador, como para su sistema de memoria, y para la resolución de misiones entre otros. Para más información de como funciona el sistema de movimiento consultar el apartado [navegación](#nav) tratado en este mismo documento.

## Script Casilla:
Se encarga de la gestión de los muros de la casilla, cada casilla contiene cuatro muros en las cuatro posibles direcciones.
En la creación del laberinto, estos muros pueden ser desactivados o no, permitiendo o bloqueando el acceso a las distintas casillas vecinas y creando así los distintos pasillos que conforman el laberinto.
También se encarga del sistema del encendido de luces.

## Script CasillaTrigger:
se encarga de gestionar la colisión del jugador con las casillas. Cuando el jugador llega a una casilla esta se marca como visitada, y se actualiza la información del jugador, como la casilla actual en la que encuentra o la dirección en la que este tiene que moverse.

## Script Muro:
Gestiona los muros de cada casilla. 

Cada muro contiene su orientación respecto a la casilla a la que pertenece, si esta activo o no, y los métodos para activarlo y desactivarlo.

## Script ObjetivoBehaviour:
Contiene la posición del objeto(el **Index** de la casilla en la que se encuentra)y la información de si ha sido recogido por el jugador o no.

## Script NPC
Contiene la información sobre la posición en la que se encuentra en la matriz del laberinto, (el **Index** de la casilla en la que se encuentra), sobre su misión correspondiente y sobre el objeto que necesita recibir para completar su misión.

# <a name="nav"></a>Navegación
Una de los apartados más importantes de nuestra IA es como se mueve el jugador a través de los pasillos del laberinto. En nuestro caso tenemos dos tipos de navegación distinta según si el jugador esta explorando nuevas zonas del laberinto o si esta cumpliendo alguna misión.

## Algoritmo de **Tremaux**
Este es el algoritmo que finalmente decidimos utilizar para la exploración del laberinto, nos asegura recorrer el laberinto completo, sin dejarnos ninguna parte por visitar.

Lo implementamos de la siguiente forma:
- Avanzamos casilla a casilla, siempre por las que aun no han sido visitadas guardando las casillas por las que hemos pasado en una pila. Cuando llegamos a una intersección, la guardamos en otra pila distinta (que denominamos **Cruces**) y elegimos uno de los caminos al azar.

- Si llegamos a un punto sin retorno, o a una intersección ya visitada, recorreremos el camino de casillas ya visitadas en orden inverso(es decir volveremos por donde hemos venido) hasta la anterior intersección, y tomaremos el camino que aun no haya sido visitado.

- Si llegamos a una intersección y todos sus posibles caminos ya han sido visitados, entonces damos media vuelta hasta la anterior intersección marcada en la pila.

- Repetimos este proceso hasta recorrer el laberinto entero.

## Algoritmo de **Dijkstra**
(TO DO repasar)
Por otro lado, cuando el jugador esta cumpliendo una misión y quiere ir a un objetivo concreto, calculamos el camino más corto aplicando **dijkstra** sobre el grafo, partiendo de la casilla en la que se encuentra el jugador.

Empezamos con un **vector de distancias**, con todos sus elementos inicializados a **INF**, y con un vector que nos guarda para cada nodo, el nodo anterior por el que se llega a él.

Comenzamos metiendo la casilla inicial en la cola de prioridad y marcando su distancia como 0,
Mientras que sigan quedando casillas por comprobar en la cola lo que hacemos es: sacamos la primera casilla de la cola, recorremos sus adyacentes y para cada uno de sus adyacentes relajamos las aristas.

**Relajar** consiste en comprobar si la distancia guardada para ese nodo adyacente es mayor que la distancia del nodo que estamos procesando + 1. En caso que esa condición se cumpla, quiere decir que el camino desde ese nodo al adyacente es mejor que el camino que había guardado anteriormente para dicho adyacente. Por tanto, nodo anterior pasa a ser el nodo procesado, y la distancia al mismo pasa a ser la del nodo que estamos procesando + 1.

En este caso al algoritmo le hemos añadido una pequeña **modificación** para adaptarlo al conocimiento que el jugador tiene del mapa: el algoritmo buscará el **camino más corto**, pero no por todo el grafo. Solo tendrá en cuenta las **casillas conocidas** por el jugador, ya que no puede encontrar el trayecto más corto por zonas que aun no ha explorado.

Por último, contamos con un método que dado el nodo al que queremos ir, nos devuelve una lista de los índices de las casillas por las cuales tenemos que pasar para llegar desde nuestra casilla origen a la de destino.
Estos caminos devueltos por el algoritmo se mostrarán pintados en cian, a medida que el jugador va siguiendo el camino las casillas vuelven a su color normal.
El último camino recorrido se pintara de amarillo, y será el que marque el camino a la casilla final.


# Misiones
En nuestra práctica, el objetivo final no es que el jugador recorra todo el laberinto sino que encuentre a todos los NPCs y complete todas las misiones que le encomiendes. En nuestro caso todas las misiones consistirán en lo mismo: cada NPC le pedirá al jugador un objeto concreto(no vale cualquiera) que se encontrará situado en algún lugar del laberinto ,el jugador deberá encontrarlo, recogerlo, y devolvérselo al NPC. Una vez que termine todas las misiones se dirigirá a la casilla final. Para la fácil resolución de las misiones nuestro jugador contará con:

### Un sistema de memoria:
Nuestro personaje tiene una memoria estupenda, que le ayudará a completar sus misiones, según avanza por el laberinto, nuestro jugador se puede encontrar los objetos o los NPCs.

Cuando se encuentra con un objeto, nuestro jugador lo almacena en su  "memoria". Dicha memoria está implementada en forma de una lista de objetos conocidos junto a la posición en la que se encuentra el objeto.

Cuando se encuentra con un NPC el jugador lo guarda en su memoria, incluyendo también su posición(la casilla en la que se encuentra), y la misión correspondiente a dicho NPC.

En ese momento comprueba si puede realizar una misión, es decir, si para cualquiera de las misiones que tiene pendientes conoce el objeto correspondiente.

Si conoce el objeto y puede realizar la misión, calculara con **dijkstra** el camino a seguir hasta el objeto, del cual recuerda la posición, y después volverá al NPC correspondiente para entregárselo. En este caso también hemos tenido en cuenta la memoria del jugador, ya que el jugador solo podrá ir a buscar un objeto por los caminos del laberinto que ya conoce.

En caso de no poder realizar todavía ninguna misión continua explorando el laberinto.

### Sistema de percepción:

Para que nuestro jugador pueda cumplir sus misiones hemos añadido un pequeño y sencillo sistema de percepción, que consiste en que cuando colisiona con una objeto es capaz de reconocer cual es.

# Representación del escenario
## Iluminación
En esta práctica, queríamos representar de alguna forma el avance del jugador por el laberinto, y distinguir de alguna forma la parte del laberinto que el jugador ya conoce de la que no.
Aunque en un momento pensamos en utilizar colores para distinguir las casillas ya visitadas de las que no, finalmente decidimos jugar con la iluminación.
En un primer momento todo el laberinto se verá completamente a oscuras, o mejor dicho, no se verá nada excepto la primera casilla(en la que empieza el jugador.

El jugador lleva con el una luz que ilumina la casilla en la que esta, pero además, según va avanzando se van encendiendo las luces de cada casilla, de forma que la parte que va conociendo el jugador queda iluminada mientras que la parte desconocida sigue completamente a oscuras.

Para introducir información adicional, algunas casillas tienen luces de colores que representan:

- **Azul**-> los objetos.

- **Verde** -> los NPCs.

- **Amarillo** ->la casilla de salida del laberinto.

## Cámara
En esta practica hemos jugado también con la cámara, empezamos por defecto con una cámara con vista cenital, para poder ver desde arriba el avance del jugador, y como se ilumina poco a poco el laberinto a medida que va descubriendo

Por otro lado, pulsando la tecla espacio, cambiamos a una cámara en tercera persona que sigue al jugador en su recorrido, de forma que solo puedes ver lo que ve el jugador, para sentirte atrapado como él.

## UI
- Para empezar, contamos con una pantalla de carga en la que se pueden **ajustar** los **parámetros** iniciales del juego, tales como el número de **filas** y de **columnas** del laberinto, la **cantidad de misiones**(NPCs) y la **velocidad** del jugador.

- Para facilitar la comprensión de lo que esta pasando en el juego, contamos con una interfaz de usuario que nos muestra cuantos NPCs hemos encontrado, comparado con el número total de NPCs, el número de objetos conocidos comparado con el número total de estos y el estado actual del juego(si el jugador esta explorando o cumpliendo una misión).

- Además al terminar las misiones y el laberinto aparece el tiempo total que ha tardado en recorrerlo.

# Pruebas Realizadas

## Navmesh fallida:
En un primer momento queríamos utilizar una **navmesh** para que el jugador recorriera el laberinto y para que fuera a buscar los objetos y realizar las misiones utilizando esa malla de navegación.
Creamos una Navmesh **dinámica** que se creaba en tiempo de ejecución en casa una de las casillas y que funcionaba bastante bien. Para ello incluimos 

Sin embargo cuando ya la teníamos implementada nos dimos cuenta de que había un problema.
La navmesh cubría todo el laberinto por completo, y no teníamos forma de distinguir que partes había visitado ya el jugador de las que no para que el jugador solo se moviera por las partes ya conocidas.
Intentamos añadir partes a la Navmesh según fuera avanzando casillas, también intentamos cambiar las Layer de la Navmesh pero fu imposible cambiarlas en tiempo de ejecución desde código.

## Resolución del laberinto:
Primero creamos el algoritmo de **Tremaux** y le probamos por separado para comprobar que efectivamente funcionaba y recorría todo el laberinto, sin dejarse ninguna zona por explorar. Fue fácil de comprobar ya que al terminar todas las casillas estaban iluminadas, lo que afirmaba que había pasado por todas ellas.

[![image](https://github.com/IAV21-g02/IA_LuaBerinto/blob/main/wiki/ChanchullosBehaviour.png)](https://youtu.be/zxIBuk2Aoek)

## Funcionamiento de Dijkstra:
Por otro lado, para comprobar que el algoritmo de Dijkstra funcionaba de la forma esperada, le fuimos dando distintas casillas iniciales y finales, y para comprobar que generaba bien el camino, cambiamos de color todas las casillas que formaban parte de la lista devuelta por el algoritmo. De esa forma éramos capaces de comprobar a simple vista si el resultado obtenido era el esperado o no. 

## Pruebas finales:
Por último comprobamos que el sistema funcionara bien y que cumpliera las misiones de forma correcta. Haciendo click en la siguiente imagen puedes acceder al video con las pruebas.

[![image](https://github.com/IAV21-g02/IA_LuaBerinto/blob/main/wiki/ChanchullosBehaviour.png)](https://youtu.be/6Ed5CMk4X20)


## Pruebas de iluminación:
Hicimos algunas pruebas con el sistema de iluminación para que las luces no iluminaras las casillas de al lado y solo iluminaran la casilla en la que están situadas. Además hicimos pruebas con diversos colores para comprobar que se vieran bien, no demasiado oscuros(como nos paso con algunos) ni demasiado chillones.


 