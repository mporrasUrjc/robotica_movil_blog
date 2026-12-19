# Práctica 6: Localización de un robot usando el algoritmo de MonteCarlo adaptativo

# Índice

1. [Objetivos de la práctica](#1-objetivos-de-la-práctica)
2. [Desarrollo de la práctica](#2-desarrollo-de-la-práctica)
   - [2.1. Planteamiento general](#21-planteamiento-general)
   - [2.2. Planificación de la ruta](#22-planificación-de-la-ruta)
   - [2.3. Navegación](#23-navegación)
3. [Vídeo de ejecución](#3-vídeo-ejecución)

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

Al principio, al reutilizar el algoritmo tal cual, ví que el robot se chocaba con los obstáculos y, tras revisar el código, me dí cuenta de que la parada la detectaba en un tick y transicionaba al estado `BUMP` de la `FSM`, pero no ejecutaba la parada real (poner las velocidades a cero) hasta el siguiente tick, ya dentro del estado `BUMP`. Dado el elevado coste computacional del `AMCL`, 
