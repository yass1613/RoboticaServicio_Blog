# Práctica 1 · Aspiradora autolocalizada

## Introducción

En esta primera práctica de Robótica de Servicios he programado una aspiradora en Unibotics para que recorra **la mayor superficie posible de una casa**. A diferencia de la aspiradora básica que hice en Robótica Móvil, esta vez conozco el mapa, la posición y la orientación del robot. Con esa información puedo planificar el recorrido y recordar qué zonas me quedan por limpiar.

Uno de los retos ha sido decidir cuándo merece la pena volver a pasar por una zona ya limpia. Por ejemplo, para llegar a otra habitación a veces tengo que atravesar el mismo pasillo varias veces.

## Resultado y vídeo

En esta prueba he alcanzado un **59,60 % de cobertura en 13 minutos**, según el evaluador de Unibotics.

[▶ Ver el recorrido de la aspiradora](https://youtu.be/Y7dQkiYWXiM)

| Minuto | Cobertura | ¿Qué se ve en el vídeo? |
|---|---:|---|
| 05:00 | 26,62 % | La aspiradora ya ha cruzado el pasillo central y baja hasta la parte inferior de la casa. |
| 10:00 | 47,50 % | Tras recorrer la zona superior izquierda, vuelve al pasillo para entrar en otra habitación. |
| 13:00 | 59,60 % | Ha barrido la habitación de la izquierda y está rodeando la mesa de la derecha. |

## ¿Cómo funciona?

### Del mapa a las casillas

Gazebo me da la posición en metros, mientras que en la imagen trabajo con píxeles. Para relacionar ambos sistemas he utilizado una escala aproximada de **102,5 píxeles por metro** y he tenido en cuenta que, cuando aumenta la coordenada X del robot, su posición en la imagen se desplaza hacia la izquierda.

He dividido el mapa en casillas de **30 × 30 píxeles**, unos 29 cm de lado. Como el diámetro de la aspiradora ronda los 35 cm, dos pasadas paralelas por casillas contiguas se solapan unos 6 cm. Así queda algo de margen si el robot se desvía ligeramente.

Para saber por dónde cabe, calculo la distancia de cada píxel al obstáculo más cercano. También compruebo el espacio entre los centros de dos casillas antes de conectarlas. Esto es importante en las esquinas, donde ambos centros pueden estar libres y aun así el robot puede rozar la pared al pasar.

### Elección del recorrido

Doy prioridad a los **barridos de cuatro o más casillas pendientes**. Para elegir entre varios, tengo en cuenta cuántas casillas nuevas puedo limpiar y cuántos pasos necesito para llegar al comienzo de cada barrido.

Uso una **búsqueda en anchura (BFS)** para calcular esos desplazamientos. Como solo permito movimientos horizontales y verticales y todas las casillas tienen el mismo tamaño, cada paso cuesta lo mismo. Así puedo encontrar el camino con menos pasos hasta el comienzo del barrido, incluso si tengo que cruzar zonas ya limpias.

### Movimiento y control

Al principio la aspiradora frenaba en cada casilla, incluso en los pasillos. Para evitarlo, agrupo las casillas que están en línea recta y apunto al final del tramo. Mientras avanza, sigo registrando los centros por los que pasa.

Para mantener el rumbo utilizo un **controlador PD**. La parte proporcional corrige el ángulo que le falta por girar y la derivativa tiene en cuenta cómo cambia ese error para suavizar el giro. En las rectas puede alcanzar los 0,4 m/s y reduce la velocidad al acercarse al objetivo o a un obstáculo.

## Problemas encontrados y conclusiones

En una de las primeras pruebas estuvo más de tres minutos intentando limpiar la misma fila. Cada vez que detectaba la pared, buscaba otra entrada unos centímetros más allá. Al bloquear esos pasos de forma permanente, acabé dejando al robot sin salida en otra prueba.

Por eso, cuando encuentra un bloqueo, ahora intenta volver al último centro alcanzado y recalcula la ruta. Si un paso descartado es necesario para llegar a una zona pendiente, le da una segunda oportunidad a menor velocidad.

En el minuto 13:19 se aprecia bien la diferencia entre **visitar casillas y cubrir superficie**. El robot había visitado 294 de las 369 casillas accesibles, casi un 80 %, mientras que el evaluador marcaba un 59,60 %. La cuadrícula deja fuera franjas junto a paredes y muebles. Como siguiente mejora, probaría a ajustar el margen en esas zonas y compararía la cobertura a los 13 minutos para ver si compensa acercarse más.
