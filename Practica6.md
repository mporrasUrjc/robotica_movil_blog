# Práctica 6: Localización de un robot usando el algoritmo de MonteCarlo adaptativo

# Índice

1. [Objetivos de la práctica](#1-objetivos-de-la-práctica)
2. [Desarrollo de la práctica](#2-desarrollo-de-la-práctica)
   - [2.1 Algoritmo de navegación](#21-algoritmo-de-navegación)
   - [2.2 Inicialización de la población](#22-inicialización-de-la-población)
   - [2.3 Análisis del láser](#23-análisis-del-láser)
   - [2.4 Modelo de movimiento](#24-modelo-de-movimiento)
   - [2.5 Modelo probabilístico](#25-modelo-probabilístico)
   - [2.6 Actualizar pesos](#26-actualizar-pesos)
   - [2.7 Adaptar tamaño de la población](#27-adaptar-tamaño-de-la-población)
   - [2.8 Generación de poblaciones sucesivas](#28-generación-de-poblaciones-sucesivas)
   - [2.9 Estimar la pose del robot](#29-estimar-la-pose-del-robot)
   - [2.10 Funcionamiento conjunto](#210-funcionamiento-conjunto)
3. [Vídeo de ejecución](#3-vídeo-de-ejecución)


## 1. Objetivos de la práctica

El objetivo de esta práctica es programar un robot para que se autolocalice de manera fiable en un entorno cuyo mapa conoce. El algoritmo que hay que implementar es un `AMCL` (Adaptative MonteCarlo Localization) y hay que tener en cuenta varios puntos para hacerlo:

  - Poblacion dinámica de partículas con los campos: `Posición`  `Orientación`  `Peso`
  - Modelo de movimiento basado en la odometría del robot
  - Modelo de observación láser
  - Generar las poblaciones sucesivas con el algoritmo de la ruleta
  - Modificar el tamaño de la poblacion en función de la calidad de la localización

Estos puntos van a ser tratados a continuación para poder desglosar correctamente el algoritmo.

## 2. Desarrollo de la práctica

### 2.1 Algoritmo de navegación

Aparte del algoritmo de autolocalización, también había que implementar un algoritmo de navegación que nos permita demostrar el funcionamiento correcto del `AMCL`. He usado como base el algoritmo de la práctica 1, pero lo he modificado un poco para intentar mejorar su funcionamiento. 

Al principio, al reutilizar el algoritmo tal cual, ví que el robot se chocaba con los obstáculos y, tras revisar el código, me dí cuenta de que la parada la detectaba en un tick y transicionaba al estado `BUMP` de la `FSM`, pero no ejecutaba la parada real (poner las velocidades a cero) hasta el siguiente tick, ya dentro del estado `BUMP`. Dado el elevado coste computacional del algoritmo de `AMCL`, el siguiente tick puede tardar en ejecutarse más de lo debido y provocar el choque indeseado. Por eso he eliminado el estado `BUMP` y he introducido la parada en el mismo tick que la detección del obstáculo. 

Otro de los cambios que he hecho, también provocado por los delays en los ticks, es cambiar el tiempo de giro aleatorio basado en ticks a basarlo en un tiempo de giro aleatorio. Con estos cambios el robot ya no se choca con los obstáculos y el giro funciona de la manera deseada.

### 2.2 Inicialización de la población

La generación de la población inicial de particulas se realiza con elecciones aleatorias sucesivas entre una lista de celdas libres del mapa, así como una orientación aleatoria de la particula y un peso uniforme. El tamaño incial de la población es de 500 partículas, este número cambiará en función la calidad de la localización.

### 2.3 Análisis del láser

En esta parte del algoritmo podemos distinguir dos partes:

   - *Interpretación de los datos del láser:* Seleccionar y filtrar las lecturas válidas y consideradas independientes del láser. Considerar una lectura independiente si encontramos una diferencia con el resto de medidas de al menos 5 grados y 0.25 metros.
   - *Ray Casting:* Calcular los rayos virtuales en función de la oritencación de cada partícula. Para probar el correcto funcionamiento de este algoritmo, he realizado pruebas usando al robot y a poniendo partículas en los puntos donde aterrizan los rayos virtuales y estos han sido los resultados:

<img width="1143" height="540" alt="Ray_Casting_Tryout1" src="https://github.com/user-attachments/assets/d0ac7a21-44cb-45b4-89f4-4293047436e5" />


<img width="1143" height="668" alt="Ray_Casting_Tryout2" src="https://github.com/user-attachments/assets/f1ee4c02-80f3-4174-b95a-8d989d8aeeaa" />


### 2.4 Modelo de movimiento

Comparando las lecturas de la odometría se sacan los componentes de movimiento del robot descompuestos en:
   - Primera rotación: Cuánto ha girado el robot para encaminarse en la dirección de la traslación.
   - Traslación: Distancia recorrida en línea recta.
   - Segunda rotación: Último giro realizado por el robot hasta alcanzar la posición final.

Sacar las tres componentes del movimiento nos permite introducir ruido al movimiento de las particulas de manera indivual, consiguiendo así que, ante el mismo movimiento, las partículas tengan variaciones entre ellas.


### 2.5 Modelo probabilístico

Compara la distancia real de un rayo medido por el robot y la predicha por una particula y le asigna una probabilidad en función de la distribución gaussiana:


<img width="168" height="75" alt="image" src="https://github.com/user-attachments/assets/450960ca-28c0-4a87-b757-83db2a3bf686" />

Siendo `e` el error calculado entre las distancias y `σ` la desviación típica que consideramos a la hora de puntuar las partículas.

### 2.6 Actualizar pesos

Para cada partícula,se recorren los rayos seleccionados como independientes del láser y se calcula la distancia predicha por medio del ray casting y se le asigna una probabilidad en funcion de la compatibilidad de la medición real con la distancia predicha.

El peso se actualiza de manera logarítica por comidad a la hora de hacer los cálculos y evitar problemas al multiplicar entre sí probabilidades muy pequeñas. Tras acumular los pesos de manera logarítmica se recuperan con la exponencial y se normalizan.

### 2.7 Adaptar tamaño de la población

Para adaptar el tamaño de la población he optado por calcular la dispersion de las particulas y, en función de la dispersión, asumir la calidad de la la localización. Si la población no está bien localizada, se aumenta su tamaño en un 5% (hasta un límite de 1000 partículas) y si está bien localizada se reduce en un 5% (hasta un límite de 100 partículas).

Si la dispersión se encuentra entre los umbrales definidos, el tamaño de la población no cambia.

### 2.8 Generación de poblaciones sucesivas

Basándome en el algoritmo de la ruleta calculo la distribución acumulada de los pesos, genero un número aleatorio y recorro la distribución para asignar las nuevas partículas. Al remuestrear, asigno a todas las partículas un peso uniforme en función del número de partículas de la nueva población.

### 2.9 Estimar la pose del robot

Para estimar la pose del robot uso una suma ponderada de los componentes de la población de partículas. De este modo, cada partícula aporta a la estimación en función de su peso.

### 2.10 Funcionamiento conjunto 

Con todas las piezas anteriores, mi `AMCL` funciona en este órden tras haber inicializado la población de partículas:

   1. Obtener la odometría
   2. Calcular los componentes del movimiento en función de la última lectura de la odometría
   3. Aplicar modelo de movimiento a las partículas solo si ha habido un mínimo de movimiento
   4. Procesar los datos del LIDAR si ha habido mediciones nuevas
   5. Actualizar los pesos de la población
   6. Estimar la pose del robot
   7. Medir degeneración de la población
   8. Adaptar el número de partículas
   9. Remuestrear si se detecta una degeneración significativa o un cambio en la calidad de la localización

## 3. Vídeo de ejecución

El primer vídeo es de una ejecución normal y el segundo de una prueba movimiendo al robot a la mitad de una ejecución y viendo si es capaz de reubicarse solo:

   [1. Vídeo ejecución normal](https://drive.google.com/file/d/1Cp4JKK9xYHkO1fFWnxP___FBBQc4Jx2h/view?usp=sharing)
   
   
   [2. vídeo secuestro](https://drive.google.com/file/d/1HbhBkHblxK9MtjECNTcIGeLQe8YULlfL/view?usp=sharing)



