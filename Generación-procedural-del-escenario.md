# <a name = "escenario"></a> Generación procedural del escenario

Nuestro primer paso a la hora de implementar nuestro proyecto fue desarrollar un entorno jugable en el que pudiésemos trabajar con nuestra IA y realizar las pruebas necesarias sin problemas.  Para ello nos pusimos a investigar sobre algoritmos utilizados para la generación automática de laberintos de entre los que destacamos los siguientes:

## Algoritmo de **Aldous-Broder**

El algoritmo de **Aldous-Broder** es el primero que se nos vino a la mente puesto que fue uno de los tratados en clase (denominado también como **Primero en prof. con vuelta atrás**). 

El funcionamiento del algoritmo se basa en el siguiente principio

## Algoritmo de **Prim** 

El algoritmo de Prim fue nuestras segunda aproximación a los algoritmos empleados para la generación de laberintos. Es un algoritmo empleado en teoría de grafos para encontrar el árbol de recubrimiento mínimo en un grafo conexo no dirigido, lo que en nuestro caso se traduce en generar un camino en nuestro laberinto que pase por todas las casillas. Esto es idóneo puesto que así no contaremos con zonas del laberinto que no se puedan acceder (como si ocurre en determinados escenarios empleando el algoritmo de Aldoys-Broder). Por ello, decidimos usarlo para nuestro proyecto, puesto que solo tiene un coste en el caso peor del orden de O(NxM), siendo N y M el número de filas y columnas en las que podemos dividir nuestro laberinto respectivamente. El procedimiento que emplea Prim para la generación de nuestro escenario es el siguiente:

- Antes de comenzar a iterar sobre las casillas vecinas:

        - Marcamos como visitada la celda inicial, es decir, desde la cual comienza nuestra IA a navegar y se marca como visitada.
        - Se agregan a una lista los vecinos de esa celda que no han sido visitados.

- Iteramos sobre la lista de casillas vecinas hasta recorrerlas todas haciendo lo siguiente:

        - Se selecciona aleatoriamente una de las casillas vecinas y se marca como visitada.
        - Se "quita el muro" que separa la casilla actual de la casilla vecina que hemos elegido visitar
        - Repetir.

## Algoritmo de **división recursiva**

## Disposición de los objetos interactuables por el escenario

Uno de los objetivos que nos propusimos para nuestra IA consiste en recoger un número determinado de objetos por el escenario y devolvérselos a determinados NPCs, decidimos usar el algoritmo de **Halton** para distribuir de manera pseudoaleatoria estos objetos por las diferentes casillas que conforman nuestro laberinto.

(EXPLICAR EN QUE CONSISTE HALTON)

Dicha implementación de Halton con diferentes párametros puede emplearse también para colocar a los distintos NPCs.

## Pruebas realizadas 

### Generación procedural de laberintos distintos:


