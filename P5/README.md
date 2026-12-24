# PRÁCTICA 5 · Localización de un robot mediante AMCL

## Introducción

En esta práctica de Robótica de Servicio he programado una aspiradora para que consiga **localizarse dentro de una casa sin conocer su posición ni su orientación iniciales**. Tengo el mapa de la casa y puedo consultar el láser y la odometría del robot.

La principal dificultad que me he encontrado es que hay zonas de la casa que se parecen mucho. Por ejemplo, si el robot tiene una pared delante y otra a su izquierda, podría estar en varias esquinas del mapa. Al avanzar o girar, puede aparecer una puerta en una de esas esquinas que permita descartar las demás.

Para resolverlo he partido del filtro de partículas que hice en Robótica Móvil. En esta práctica he incorporado una versión adaptativa de Monte Carlo (**AMCL**), de forma que el número de partículas cambia según la confianza que tengo en la estimación. También he añadido un mecanismo para volver a buscar por toda la casa si el robot se pierde.

## Objetivos

- Estimar la posición y la orientación del robot utilizando el mapa, el láser y los incrementos de odometría.
- Conseguir que se desplace de forma autónoma evitando obstáculos.
- Implementar el algoritmo de la ruleta y adaptar el número de partículas durante el recorrido.
- Detectar cuándo la estimación deja de encajar con el entorno y reiniciar la población.

## Resultado y vídeo

En la siguiente prueba se puede ver cómo las partículas se van agrupando alrededor del robot y cómo lo siguen durante el recorrido. En la consola muestro el error de posición, el de orientación y el número de partículas que va a utilizar el filtro.

**🎥 Vídeo del funcionamiento completo**

<!-- Sustituye la línea siguiente por el enlace que genera GitHub al arrastrar el vídeo al editor. -->

[Ver el vídeo de la práctica](https://youtube.com/shorts/p7eF097Rt1M)

Hay tres momentos en los que se aprecia especialmente bien el funcionamiento del filtro.

- **00:32** · Ya se distingue un grupo alrededor del robot. La estimación tiene un error de 16 cm y la población ha bajado a 400 partículas.
- **01:20** · Al avanzar por la parte inferior del mapa, el error baja a 5 cm y 1°. En ese momento se utilizan 250 partículas.
- **01:52–02:08** · El robot gira en el extremo izquierdo del pasillo y vuelve en sentido contrario. La población vuelve a subir a 600 partículas y la estimación sigue cerca del robot.

## ¿Cómo funciona mi algoritmo?

### 1. Registro del mapa y generación de partículas

Lo primero que hago es cargar el mapa de la casa y separar los píxeles blancos, que representan el suelo libre, de las paredes y los obstáculos. El mapa está en píxeles, mientras que el robot se mueve en metros. Para pasar de un sistema de coordenadas al otro utilizo las funciones `WebGUI.mapToPose()` y `WebGUI.poseToMap()`.

Cada partícula representa un sitio en el que podría estar el robot. Guardo cuatro valores por partícula, **[x, y, ángulo, peso]**. Los dos primeros indican dónde se encuentra, el ángulo indica hacia dónde mira y el peso representa cuánto apoyo tiene esa hipótesis frente a las demás.

Al principio genero 600 partículas repartidas aleatoriamente por el suelo libre, con orientaciones aleatorias y el mismo peso. Para aprovechar la primera lectura del láser, con el robot todavía parado, pruebo otras 3000 posiciones. Así comparo **3600 hipótesis iniciales** y, después de aplicar la ruleta, me quedo con 600 para empezar el recorrido.

### 2. Movimiento del robot y de las partículas

He dividido el movimiento en tramos de hasta 1,8 segundos. Si el robot tiene espacio delante, avanza a 0,18 m/s. Cuando detecta un obstáculo a 55 cm o menos, se detiene y compara las distancias de la izquierda y la derecha para elegir hacia dónde girar. Si al terminar el giro sigue teniendo la pared delante, mantiene el sentido del giro para evitar que se quede alternando entre izquierda y derecha.

Para mover las partículas utilizo la diferencia entre dos lecturas consecutivas de `HAL.getOdom()`. Calculo cuánto ha avanzado el robot, cuánto se ha desplazado lateralmente y cuánto ha girado. Después aplico ese movimiento desde la orientación de cada partícula.

Por ejemplo, si el robot avanza 30 cm, una partícula que mira hacia el norte avanzará 30 cm hacia el norte y otra que mira hacia el este avanzará hacia el este. Esto permite comprobar qué hipótesis siguen siendo posibles después del movimiento.

También añado un pequeño ruido gaussiano independiente al avance y al giro de cada partícula. Si alguna termina dentro de una pared, le asigno peso cero.

### 3. Modelo de observación y cálculo de pesos

Al terminar cada tramo, paro el robot y espero 0,3 segundos antes de comparar el láser real con el simulado. Para cada partícula me pregunto **a qué distancia vería las paredes el robot si estuviese en esa posición y con esa orientación.**

De las 180 lecturas del láser utilizo 36, una cada 5°. Desde cada partícula proyecto esos rayos sobre el mapa en pasos de 2 cm hasta encontrar un obstáculo o alcanzar el límite de comparación, que es de 6 m como máximo. Para reducir el tiempo de cálculo utilizo NumPy y dejo de recorrer cada rayo en cuanto llega a una pared.

Después comparo las distancias simuladas con las reales. Este sería un ejemplo simplificado con solo tres rayos.

| Lectura | Derecha | Frente | Izquierda | Error medio |
|---|---:|---:|---:|---:|
| Láser real | 1,00 m | 2,00 m | 0,50 m | — |
| Partícula A | 1,10 m | 1,90 m | 0,50 m | 0,07 m |
| Partícula B | 1,80 m | 1,40 m | 0,90 m | 0,60 m |

En este caso la partícula A encaja mejor con lo que está viendo el robot. Si ambas tenían el mismo peso, A tendrá más posibilidades de salir elegida en la ruleta.

Para calcular el error medio limito la diferencia de cada rayo a 1 m. Esto me ayuda, por ejemplo, cuando un rayo simulado choca con el marco de una puerta y el real pasa por el hueco. Una pequeña diferencia de orientación puede hacer que ese rayo mida varios metros más.

Por último, multiplico el peso anterior de cada partícula por un factor que disminuye de forma exponencial al aumentar el error. Después normalizo todos los pesos para que sumen 1.

### 4. Algoritmo de la ruleta y remuestreo

Para decidir qué partículas pasan a la siguiente generación, acumulo sus pesos y genero números aleatorios entre 0 y 1. Cuanto mayor sea el peso de una partícula, mayor será el intervalo que ocupa en la ruleta.

| Partícula | Peso | Intervalo de la ruleta |
|---|---:|---|
| A | 50 % | De 0 a menos de 0,50 |
| B | 30 % | De 0,50 a menos de 0,80 |
| C | 20 % | De 0,80 a menos de 1 |

Si obtengo 0,12, 0,73 y 0,41, selecciono A, B y A. La partícula A aparece dos veces y la C desaparece de esta generación. A las copias les añado una pequeña variación de posición y orientación para que puedan explorar los alrededores.

Para decidir cuándo aplicar la ruleta calculo el **número efectivo de partículas**. Con los pesos normalizados se obtiene mediante la siguiente expresión.

$$
N_{ef} = \frac{1}{\sum_{i=1}^{N} w_i^2}
$$

Si las 600 partículas pesan lo mismo, el resultado es 600. Si solo 10 se reparten todo el peso por igual, el resultado es 10. En mi caso remuestreo cuando este valor baja de la mitad de la población o cuando necesito cambiar su tamaño.

Además, en cada remuestreo reservo 50 partículas aleatorias si la población es de 600, y 12 si es de 400 o 250. Por eso en el vídeo siguen apareciendo algunos puntos repartidos por la casa aunque el robot ya esté localizado.

### 5. Estimación de la posición

Uno de los problemas de calcular la media de todas las partículas es que, si tengo dos grupos en habitaciones distintas, la media podría caer en la pared que hay entre ellas.

Para evitarlo, agrupo las partículas que se encuentran a un máximo de 45 cm de la partícula de referencia y tienen una diferencia de orientación de hasta 35°. Sumo sus pesos y comparo el grupo con más apoyo con la mejor alternativa que esté separada de él.

Para aceptar una estimación, el grupo principal tiene que reunir al menos el 45 % del peso y superar a la alternativa en 15 puntos porcentuales como mínimo. Si no se cumplen las dos condiciones, muestro **«Pose ambigua»** y dejo la última estimación en pantalla.

Cuando tengo un grupo claro, calculo la media ponderada de sus posiciones. Para la orientación utilizo los senos y cosenos de los ángulos, ya que la media entre 179° y −179° debería estar cerca de 180°.

### 6. Adaptación del número de partículas

En las primeras pruebas reducía la población en cuanto veía muchas partículas juntas. El problema era que podían estar todas juntas en la habitación equivocada. Por eso ahora también compruebo si el láser encaja con la estimación y si esta evoluciona de forma coherente con la odometría.

Considero buena una actualización cuando el grupo principal reúne al menos el 60 % del peso y el error del láser de la estimación es inferior a 24 cm. Si la nueva posición se desvía más de 35 cm o 25° de lo previsto por la odometría, vuelvo a empezar la cuenta de buenas actualizaciones.

| Condición | Población |
|---|---:|
| Al empezar o mientras hay incertidumbre | 600 |
| Al menos 3 actualizaciones buenas seguidas y un apoyo mínimo del 60 % | 400 |
| Al menos 6 actualizaciones buenas seguidas y un apoyo mínimo del 80 % | 250 |

Aplico primero la condición de 250 partículas. Esta es la regla de adaptación que he utilizado en mi implementación. Así puedo dedicar más cálculos a buscar la posición cuando tengo dudas y reducirlos cuando el seguimiento es estable.

### 7. ¿Qué ocurre si el robot se pierde?

Guardo los errores de las últimas cuatro actualizaciones del láser. Cuando tengo una posición estimada, simulo el láser desde esa posición para comprobar si realmente coincide con las medidas. Si todavía hay varias hipótesis y no puedo elegir una, utilizo el menor error de las partículas válidas.

Si la media de esos cuatro errores supera los **38 cm**, reinicio la población, borro el historial y vuelvo a buscar por toda la casa. También reinicio si todas las partículas se quedan sin peso.

La diferencia se ve en la consola. Cuando aparece «Pose ambigua» todavía hay varias posiciones posibles. Cuando aparece «Robot perdido» se vuelve a generar toda la población.

## Problemas encontrados y soluciones

### Las partículas convergían en una posición equivocada

Este fue el problema que más me costó detectar. En una de las primeras pruebas, el grupo principal reunía el 100 % del peso y la consola marcaba un error de láser de solo 6 cm. Sin embargo, al comparar la estimación con la posición real, el robot estaba **a 1,07 m de distancia y con 88° de error de orientación**.

En esa versión calculaba el error del láser a partir de la partícula que mejor coincidía con la lectura. Esa partícula podía estar lejos del grupo que utilizaba para dibujar la posición. Además, con 11 rayos y un alcance de 3 m, había zonas de la casa que daban lecturas muy parecidas.

Para solucionarlo aumenté el número de rayos de 11 a 36, amplié el alcance de comparación hasta 6 m y empecé a comprobar el láser desde la propia posición estimada. También pasé de un mínimo de 100 partículas a 250 y añadí la comprobación de varias actualizaciones consecutivas antes de reducir la población.

### El robot cambiaba de sentido durante los giros

Al acercarse a una esquina, pequeñas variaciones en las distancias laterales podían hacer que el robot eligiese un lado en un tramo y el contrario en el siguiente. Para evitarlo guardo el sentido del giro hasta que vuelve a tener espacio para avanzar.

## Comprobación de los resultados

Para comprobar el funcionamiento utilizo `HAL.getPose3d()` únicamente al imprimir los errores en la consola. El filtro calcula la posición con el mapa, el láser y la odometría. La posición real tampoco interviene en la decisión de reiniciar la población.

Estas son algunas lecturas de la ejecución del vídeo. Cada fila corresponde a una actualización concreta.

| Momento | Error de posición | Error de orientación | Partículas |
|---|---:|---:|---:|
| 00:32 | 16 cm | 0° | 400 |
| 00:48 | 12 cm | 1° | 600 |
| 01:04 | 10 cm | 1° | 250 |
| 01:20 | 5 cm | 1° | 250 |
| 01:36 | 10 cm | 0° | 250 |
| 02:30 | 17 cm | 0° | 250 |

## Conclusión

Lo que más me ha ayudado en esta práctica ha sido distinguir entre el apoyo de un grupo y el acierto de la estimación. Al principio veía todas las partículas juntas y pensaba que el robot ya estaba localizado. Al comparar los errores me di cuenta de que podía estar siguiendo una hipótesis equivocada durante bastante tiempo.

En la ejecución final, el robot consigue recorrer el pasillo, girar al llegar al extremo y volver manteniendo la estimación cerca de la posición real. Me queda por comprobar cómo se recuperaría si lo cambiase manualmente de habitación una vez localizado, ya que en este recorrido no se llega a ver un reinicio completo de la población.
