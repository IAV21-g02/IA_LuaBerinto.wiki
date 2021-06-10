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

    (rellenar)

# Implementación

    (rellenar)
