# Práctica 5: Robot que se construye un mapa (de rejilla y probabilístico) en un almacen industrial

## Índice


## 1. Objetivos de la práctica

Basándote en el laser y la odometría del robot, hay que construir un mapa probabilístico, en forma de rejilla, de la nave industrial en la que se encuentra. Hay que programar tanto el algoritmo de navegación por el entorno como la construcción del gridmap.

## 2. Desarrollo de la práctica

### 2.1 Algoritmo de navegación

A la hora de la navegación, me he decantado por la `navegación por fronteras`, ya que permite identificar y dirigir la navegación a zonas inexploradas en vez de simplemente deambular por el entorno hasta terminar de dibujar el mapa. El primer problema con el que me he encontrado con esta navegación es la cantidad de datos que hay que procesar en cada iteración si se trabaja con el tamaño crudo del mapa (970 x 1500). 

Para solucionar este problema, mientras que la construcción del mapa trabaja sobre el tamaño original que requiere la API de la práctica, el algoritmo de navegación usa un mapa de bloques, de resolución 10 veces menor (97 x 150). Esto que reduce la cantidad de celdas a analizar al buscar fronteras de 1.455.000 a 14.550 bloques.

