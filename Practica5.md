# Práctica 5: Robot que se construye un mapa (de rejilla y probabilístico) en un almacen industrial


## Índice

1. [Objetivos de la práctica](#1-objetivos-de-la-práctica)
2. [Desarrollo de la práctica](#2-desarrollo-de-la-práctica)

   - [2.1. Algoritmo de navegación](#21-algoritmo-de-navegación)

   - [2.2. Procesamiento del láser](#22-procesamiento-del-láser)

   - [2.3. Actualizaciones del mapa](#23-actualizaciones-del-mapa)

3. [Vídeos demostración](#3-vídeos-demostración)

## 1. Objetivos de la práctica

Basándote en el láser y la odometría del robot, hay que construir un mapa probabilístico, en forma de rejilla, de la nave industrial en la que se encuentra. Hay que programar tanto el algoritmo de navegación por el entorno como la construcción del gridmap.

## 2. Desarrollo de la práctica

### 2.1 Algoritmo de navegación

A la hora de la navegación, me he decantado por la `navegación por fronteras`, ya que permite identificar y dirigir la navegación a zonas inexploradas en vez de simplemente deambular por el entorno hasta terminar de dibujar el mapa. El primer problema con el que me he encontrado con esta navegación es la cantidad de datos que hay que procesar en cada iteración si se trabaja con el tamaño crudo del mapa (970 x 1500). 

Para solucionar este problema, mientras que la construcción del mapa trabaja sobre el tamaño original que requiere la API de la práctica, el algoritmo de navegación usa un mapa de bloques, de resolución 10 veces menor (97 x 150). Esto que reduce la cantidad de celdas a analizar al buscar fronteras de 1.455.000 a 14.550 bloques.

Los bloques se marcan como ocupados si más de 10 de sus celdas están ocupadas y como libre si hay más celdas libres que desconocidas. Luego, para detectar las fronteras, se buscan los bloques libres que tengan bloques desconocidos adyacentes. De las fronteras, se selecciona la más cercana al robot. 

### 2.2 Procesamiento del láser

Para procesar correctamente las mediciones del láser, añado una variable de comprobación `hit`, que es verdadera siempre y cuando se cumplan las siguientes condiciones:

  - La medida es finita
  - La medida es menor que el rango máximo del láser

Con esas condiciones, sabemos si uno de los rayos han dado con un obstáculo y se guardarían tanto sus coordenadas como la variable `hit`. En caso de que hit sea falso, lo uso para asegurar que en ese rayo no se ha detectado ningún obstáculo, que también es fundamental para el resto del algoritmo.

En relación a esto último, se necesita un algoritmo que recorra todas las celdas atravesadas por el rayo para posteriormente marcarlas como libres u ocupadas. Para esto he usado el ***Algoritmo Bresenham***, que permite recorrer las celdas de una cuadrícula entre dos puntos sin necesidad de realizar calculos complicados.

### 2.3 Actualizaciones del mapa

Tal como se ha visto en clase, las maneras más sencillas de implementar un gridmap probabilístico son usar logaritmos e implementar un mecanismo para evitar que la inercia probabilística sea excesiva. Por esto, el mapa que uso para actulizar las predicciones es uno de tipo log-odds, capado entre -5 y 5 y solo se convierten a probabilidades a la hora de dibujar.

Para actualizar el mapa, se usa como centro la posición del robot que proporciona la odometría y se recorren con Bresenham las celdas desde el robot hasta cada punto que haya procesado el láser. Todas esas celdas, menos la última, se marcan como libres. Solamente la última, la que depende de la variable `hit`, es la que se marcaría como ocupada si se diera el caso. Para actualizar esta última celda, he usado una actualización en área (3x3), porque tenía problemas a la hora de distinguir los obstáculos sin ella. 

## 3. Vídeos demostración

Para las demostraciones de esta práctica he grabado 3 vídeos: 

  ***1. Small laser Mapping Warehouse:*** [Ver vídeo](https://drive.google.com/file/d/105yUZIURycoe0zLIaWHN6n14Ccn0Xt66/view?usp=drive_link)
  
  ***2. Small laser Mapping Warehouse High Noise:*** [Ver vídeo](https://drive.google.com/file/d/1KYEVnFRAVJH2HFbSTXUX6ITzm0W8BMbo/view?usp=sharing)
  
  ***3. Small laser Mapping Warehouse (Mapa de bloques):*** [Ver vídeo](https://drive.google.com/file/d/1_6MaYxou0oCutwMT7mgjWyuLpu5lr4PR/view?usp=sharing)

El primero sirve para ver una ejecución normal, sin mucho ruido en la odometría, el segundo para ver la deformación que sufre el mapa creado si el ruido de la odometría es alto y el tercero es una ejecución parcial, simplemente como referencia, de cómo se construye el mapa de bloques. 

Esta es una foto del mapa terminado con ruido bajo:

<img width="877" height="382" alt="Mapa1" src="https://github.com/user-attachments/assets/99b21441-380a-4891-90e7-30a75f30ac75" />


