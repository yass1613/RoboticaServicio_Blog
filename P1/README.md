# Práctica 1 · Aspiradora autolocalizada con BSA

El objetivo es limpiar la mayor superficie posible de la casa de Unibotics. La aspiradora conoce su posición y orientación en Gazebo, así que puedo planificar el recorrido antes de arrancar e ir corrigiéndolo con las lecturas del robot.

## 1. Registro del mapa

El mapa mide 1012 × 1012 píxeles y Gazebo trabaja en metros. Para pasar de un sistema al otro uso una calibración aproximada basada en los datos de referencia de un compañero. He mantenido la imagen original y he incorporado el desplazamiento a la conversión.

$$
u = 585 - 102{,}5x, \qquad v = 420 + 102{,}5y
$$

Por ejemplo, la posición inicial de Gazebo $(-1, 1{,}5)$ corresponde aproximadamente al píxel $(688,574)$. Para enviar al robot a un punto del mapa aplico la transformación inversa.

Centro la cuadrícula en la posición inicial y separo los centros 30 píxeles, unos 29 cm. Como el robot mide aproximadamente 35 cm de diámetro, dos pasadas contiguas se solapan unos 6 cm. Calculo la distancia a los obstáculos y compruebo también que el camino entre centros esté libre. Dejo más margen en las zonas amplias y lo reduzco en los pasos estrechos que hacen falta para conectar habitaciones.

## 2. Planificación con BSA

He implementado el **Backtracking Spiral Algorithm** sobre una cuadrícula con cuatro vecinos por casilla. La aspiradora empieza hacia la izquierda del mapa y sigue recto mientras pueda. Cuando encuentra una pared o una casilla ya incluida en la espiral, prueba las demás direcciones con giros de 90° en sentido horario.

Las casillas que ya forman parte del recorrido actúan como **obstáculos virtuales** durante la espiral. A la vez guardo como **puntos de retorno** los vecinos libres que quedan pendientes. Cuando la ruta pasa por uno de ellos, lo quito de la lista.

Al quedarse sin vecinos nuevos, la aspiradora llega a un **punto crítico**. Una búsqueda en anchura (BFS) encuentra el punto de retorno accesible que requiere menos pasos. Durante ese desplazamiento sí puede cruzar zonas ya recorridas. Desde el punto de retorno comienza otra espiral.

Para distinguir el recorrido previsto de la limpieza realizada, planifico sobre una copia de las casillas pendientes. El mapa de ejecución se actualiza al alcanzar los centros.

## 3. Pilotaje reactivo basado en posición

Agrupo los centros consecutivos de cada recta para evitar que la aspiradora frene en cada casilla. En cada ciclo calculo la distancia al objetivo y la diferencia entre el ángulo deseado y la orientación actual. Normalizo ese error entre $-\pi$ y $\pi$ para girar por el lado más corto.

Un controlador PD corrige el rumbo. La velocidad de avance disminuye al acercarse al objetivo o a una pared y puede alcanzar 0,4 m/s en las rectas. Si el láser detecta un bloqueo persistente o el robot deja de progresar, intenta regresar al último centro alcanzado y recalcula la ruta. Si el paso es necesario para acceder a las zonas pendientes, lo vuelve a intentar una vez a velocidad reducida.

## Vídeo de la práctica

https://youtu.be/EFN7SZrote4

En el mapa, el naranja indica las casillas pendientes y el verde las visitadas. El azul muestra los próximos pasos de la espiral y el amarillo señala el camino de retorno. El porcentaje de limpieza lo mide el evaluador de Unibotics. Contar casillas visitadas sirve para seguir la planificación, pero deja fuera parte del suelo cercano a las paredes y los muebles.
