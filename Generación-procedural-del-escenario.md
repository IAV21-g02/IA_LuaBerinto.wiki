Nuestro primer paso a la hora de implementar nuestro proyecto fue desarrollar un entorno jugable en el que pudiésemos trabajar con nuestra IA y realizar las pruebas necesarias sin problemas.  Para ello nos pusimos a investigar sobre algoritmos utilizados para la generación automática de laberintos de entre los que destacamos los siguientes:

## Algoritmo de **Aldous-Broder**

El algoritmo de **Aldous-Broder** es el primero que se nos vino a la mente puesto que fue uno de los tratados en clase (denominado también como **Primero en prof. con vuelta atrás**). 

El funcionamiento del algoritmo se basa en el siguiente principio

(TO DO: RELLENAR)

## Algoritmo de **Prim** 

El algoritmo de Prim fue nuestras segunda aproximación a los algoritmos empleados para la generación de laberintos. Es un algoritmo empleado en teoría de grafos para encontrar el árbol de recubrimiento mínimo en un **grafo conexo no dirigido**, lo que en nuestro caso se traduce en generar un camino en nuestro laberinto que pase por todas las casillas. Esto es idóneo puesto que así no contaremos con zonas del laberinto que no se puedan acceder (como si ocurre en determinados escenarios empleando el algoritmo de Aldous-Broder). Por ello, decidimos usarlo para nuestro proyecto, puesto que solo tiene un coste en el caso peor del orden de **O(NxM)**, siendo N y M el número de **filas y columnas** en las que podemos dividir nuestro laberinto respectivamente. El procedimiento que emplea Prim para la generación de nuestro escenario es el siguiente:

- Antes de comenzar a iterar sobre las casillas vecinas:

        - Marcamos como visitada la celda inicial, es decir, desde la cual comienza nuestra IA a navegar y se marca como visitada.
        - Se agregan a una lista los vecinos de esa celda que no han sido visitados.

- Iteramos sobre la lista de casillas vecinas hasta recorrerlas todas haciendo lo siguiente:

        - Se selecciona aleatoriamente una de las casillas vecinas y se marca como visitada.
        - Se "quita el muro" que separa la casilla actual de la casilla vecina que hemos elegido visitar.
        - Añadimos a la lista previamente mencionada las casillas vecinas que no han sido visitadas.
        - Repetir.

## Algoritmo de **división recursiva**

(TO DO: RELLENAR)

## Características de los laberintos generados

- Los pasillos siempre cuentan con un ancho específico, correspondiente a las dimensiones del prefab de la casilla que se emplee.

- Están completamente cerrados y cuentan siempre con una casilla de comienzo y otra de salida.

- Por la forma en la que está creado el laberinto solo puede haber intersecciones en las que confluyan 3 caminos (es decir, intersecciones con forma de T). Sin embargo, el algoritmo resolutor funcionaría correctamente si hubiese intersecciones de 4 caminos.

- No puede haber laberintos con un número inferior a **dos casillas**, es decir, debe de haber un mínimo de 2 filas por 1 columna o de 1 fila por 2 columnas. Esto es necesario para contar con una casilla específica para la entrada y otra distinta para la salida. 

- Todas las casillas son alcanzables por el jugador, no se crean zonas cerradas.

## Disposición de entidades por el escenario basado en la **Secuencia de Halton**

Uno de los objetivos principales de nuestra IA consiste en recoger un número determinado de objetos por el escenario y devolvérselos a determinados NPCs. Para ello, decidimos usar la secuencia de **Halton** para distribuir de manera pseudoaleatoria estos objetos por las diferentes casillas que conforman nuestro laberinto.

La secuencia de **Halton** requiere de dos números que sean **coprimos** entre si (es decir, qué el máximo común divisor entre ambos sea 1) para distribuir de forma más o menos equitativa un número determinado de objetos en un área especifica. Al tratarse de un algoritmo **determinista**, si se ultilizan las mismas bases de números coprimos y el mismo número de elementos, las posiciones en las que se instanciarán dichos objetos seran las mismas.

![imagen](https://github.com/IAV21-g02/IA_LuaBerinto/blob/main/wiki/Halton.png)

Para evitar que nuestros objetos se creasen dentro de paredes o muros tuvimos que realizar ligeras adaptaciones a la secuencia. Estas consistían en aproximar la posición obtenida a través de Halton al centro de la casilla más próxima a la posición obtenida.

![imagen](https://github.com/IAV21-g02/IA_LuaBerinto/blob/main/wiki/ajustarHalton.png)

Este mismo principio que empleamos para distribuir equitativamente los objetos interactuables del escenario también lo empleamos para la distribución de los NPCs por el mismo.

Las únicas restricciones con las que contamos a la hora de la generación de elementos son que el número empleado no debe superar nunca el número de casillas en las que se divide nuestro laberinto puesto que en este caso contaríamos con objetos que se solaparían entre si. A nivel lógico nuestra IA funcionaría correctamente, sin embargo el resultado visual no sería el más apropiado.


## Pruebas realizadas 

### Generación procedural de laberintos distintos:

La principal prueba que realizamos para cerciorarnos del correcto funcionamiento de nuestro algoritmo generador de laberintos fue comprobar que en cada ejecución hubiese diferencias significativas en la distribución de los muros. Como se puede apreciar en las siguientes 2 imágenes, correspondientes a ejecuciones distintas se generan 2 laberintos distintos pese a tener tanto el mismo número de filas como de columnas. Dichos laberintos tienen unas dimensiones de 15x15 casillas.

![image](https://github.com/IAV21-g02/IA_LuaBerinto/blob/main/wiki/Laberinto15X15_v1.png)

![image](https://github.com/IAV21-g02/IA_LuaBerinto/blob/main/wiki/Laberinto15x15_v3.png)

También comprobamos mediante otras ejecuciones y modificando el número de filas y de columnas que la generación de laberintos no estaba restringida por las dimensiones con las que lo configurásemos.

En esta primera imagen podemos apreciar un laberinto de dimensiones 4x9

![image](https://github.com/IAV21-g02/IA_LuaBerinto/blob/main/wiki/Laberinto4x9.png)

Mientras que en esta podemos apreciar uno de 15x7 casillas

![image](https://github.com/IAV21-g02/IA_LuaBerinto/blob/main/wiki/Laberinto15x7.png)

