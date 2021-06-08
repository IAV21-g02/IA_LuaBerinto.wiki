# <a name = "escenario"></a> Generación procedural del escenario

## 1.- Investigación de algoritmos para la generación del laberinto

Nuestro primer paso a la hora de implementar nuestro proyecto fue desarrollar un entorno jugable en el que pudiesemos trabajar con nuestra IA y realizar las pruebas necesarias sin problemas.  Para ello nos pusimos a investigar sobre algoritmos utilizados para la generación automática de laberintos de entre los que destacamos los siguientes:

### 1.1.- Algoritmo de **Aldous-Broder**

El algoritmo de **Aldous-Broder** es el primero que se nos vino a la mente puesto que fue uno de los tratados en clase (denominado también como **Primero en prof. con vuelta atrás**). 

El funcionamiento del algoritmo se basa en el siguiente principio

### 1.2.- Algoritmo de **Prim** 

El algoritmo de Prim fue nuestras segunda aproximación a los algoritmos empleados para la generación de grafos. El procedimiento que sigue este algoritmo para la generación de laberintos es la siguiente:

- Antes de comenzar a iterar sobre las casillas:

        - Se selecciona al azar una celda de la matriz de laberintos y se marca como visitada.
        - Se agregan a una lista los vecinos de esa celda que no han sido visitados.

### 1.3.-Algoritmo de **división recursiva**