# Autoparking · Aparcamiento autónomo en línea

## Introducción

En esta práctica he programado un coche para que sea capaz de **buscar un hueco y aparcar en línea de forma autónoma**. Para ello he utilizado el escenario *Autopark Lidar Line* de Unibotics y el LiDAR de 360° que lleva el coche en el techo.

Al empezar pensaba que lo que más me iba a costar era detectar el hueco. Sin embargo, una vez que conseguí detectarlo, el problema que más veces se me repitió fue que el coche terminaba perfectamente paralelo a los blancos, pero con medio coche fuera de la plaza.

## Objetivos

- Alinear el coche con la calle y acercarlo a la fila de coches aparcados.
- Detectar un hueco suficientemente grande utilizando el LiDAR.
- Aparcar entre dos coches y probar qué ocurre al quitar cada uno de ellos.
- Evitar que la maniobra dependa de la orientación de la calle en el mapa.

## Desarrollo de la práctica

He dividido el programa en una **máquina de estados**. Esto me ha permitido ir probando cada parte por separado. Por ejemplo, antes de programar la marcha atrás, hacía que el coche se parase justo donde quería empezar a girar. Así podía ver si había detectado mal el hueco o si el fallo venía después, al aparcar.

### 1. Filtrado del LiDAR

Lo primero que hice fue representar la nube de puntos y comprobar qué eje correspondía a cada dirección. En este escenario, la X positiva apunta hacia la derecha del coche, la Y positiva hacia delante y la Z indica la altura respecto al sensor.

Gran parte de los puntos que recibía correspondían al suelo. Después de varias pruebas, me quedé con los puntos que estaban por encima de **−1,4 m** para detectar obstáculos. Los puntos del suelo también me resultaron útiles para saber si el LiDAR estaba viendo una zona que parecía libre.

Otro problema que tuve fue que, justo antes de iniciar la marcha atrás, el coche se paraba porque detectaba más de 400 puntos detrás, aunque en Gazebo se veía que no había nada tan cerca. Para solucionarlo, durante los primeros metros comparo varias lecturas. Si un punto de la zona más cercana al coche se mantiene en la misma posición respecto al sensor mientras avanzo, lo considero parte del propio vehículo y lo descarto de la comprobación trasera.

### 2. Alineación con la calle

Para calcular la orientación de la calle divido el lateral derecho en tramos de medio metro. De cada tramo saco una distancia representativa de los puntos más cercanos y, con todas ellas, ajusto una recta. Después descarto las medidas que se alejan demasiado y vuelvo a calcularla.

La pendiente de esta recta me permite saber cuánto está girado el coche respecto a los que están aparcados. Con este ángulo y la distancia lateral voy corrigiendo el giro hasta que el coche queda prácticamente paralelo a ellos.

En las primeras pruebas recalculaba la recta continuamente. Al pasar por un hueco cambiaban los puntos que utilizaba como referencia y el coche acababa girando hacia el siguiente vehículo. Por eso ahora **guardo la dirección de la calle al principio** y utilizo la brújula para mantenerla.

Del GPS utilizo la diferencia entre posiciones. Así puedo calcular cuánto he avanzado a lo largo de la calle y cuánto me he desplazado hacia la derecha, aunque la calle esté girada en el mapa.

### 3. Búsqueda del hueco

Una vez alineado, el coche avanza despacio mientras comprueba la zona donde quiere aparcar. He elegido una longitud de **7 metros**, por lo que necesito encontrar 14 tramos consecutivos de medio metro libres.

Para depurar esta parte representé cada tramo en la consola con un carácter.

| Símbolo | Qué ha detectado el LiDAR |
|---|---|
| `X` | Tres o más puntos de obstáculo |
| `+` | Uno o dos puntos de obstáculo |
| `.` | Hay lecturas de la zona y ningún punto de obstáculo |
| `?` | No hay lecturas suficientes para saber si está libre |

Solo acepto los tramos marcados con un punto y confirmo el hueco en tres lecturas distintas. De esta forma, si hay un objeto fino dentro de la plaza, aunque devuelva muy pocos puntos, ese tramo no se considera libre. También limito la profundidad de la zona que analizo para que una pared o una farola situada más allá de la plaza no la marque como ocupada.

### 4. Maniobra de aparcamiento

El coche tiene dinámica Ackermann, por lo que necesita desplazarse para cambiar de orientación. Para aparcar voy combinando la velocidad lineal y el giro en varias fases.

1. **Avanzar.** Una vez encontrado el hueco, sigo avanzando y busco la parte trasera del coche delantero para decidir dónde empezar a girar.
2. **Abrir el giro.** Giro hacia la izquierda mientras avanzo para colocar la parte trasera del coche apuntando hacia la plaza.
3. **Entrar marcha atrás.** Retrocedo y calculo el radio de giro a partir del desplazamiento y del cambio de orientación.
4. **Contragirar y ajustar.** Cambio el sentido del giro para ir metiendo el morro. Si me quedo sin espacio detrás, avanzo un poco y vuelvo a retroceder.
5. **Centrar.** Compruebo el ángulo y el desplazamiento lateral. Si están dentro del margen, ajusto la posición longitudinal y detengo el coche.

Lo que más me ayudó a ajustar esta parte fue imprimir por separado el ángulo y lo que faltaba por entrar lateralmente. En una de las pruebas, el coche tenía un error de orientación de solo 0,25° y todavía le faltaban 88 cm para llegar a la posición lateral que había calculado.

## Pruebas y resultados

### Prueba 1. Aparcamiento entre dos coches

En el escenario original se ve cómo el coche pasa por delante del hueco, abre el giro hacia la izquierda y entra marcha atrás. Una vez dentro, realiza varias correcciones y termina acercándose al coche delantero.

En esta prueba llegó al estado `APARCADO` con un error lateral de **18 cm** y un error angular de **0,65°**.

<!-- Sustituye la siguiente línea por el enlace de GitHub al primer vídeo. -->
[Ver vídeo del aparcamiento entre dos coches](videos/aparcamiento-normal.mp4)

### Prueba 2. Quitando el coche de delante

Al quitar el coche delantero me encontré con que el coche empezaba a girar demasiado pronto. En la primera prueba avanzaba solamente 59 cm desde que detectaba el hueco y se quedaba con medio coche fuera.

Para solucionarlo, cuando no encuentro una referencia delantera estable, utilizo el extremo del tramo libre y añado un margen para poder abrir el giro. En la prueba del vídeo avanzó 2,38 m antes de empezar a girar. Con este cambio el error lateral bajó de 88 a **24 cm** y el coche terminó en `APARCADO` con un error angular de **0,39°**.

<!-- Sustituye la siguiente línea por el enlace de GitHub al segundo vídeo. -->
[Ver vídeo sin el coche de delante](videos/sin-coche-delantero.mp4)

### Prueba 3. Quitando el coche de atrás

En esta última prueba dejé únicamente el coche delantero como referencia. El coche detecta el hueco, entra marcha atrás y consigue quedarse prácticamente paralelo al vehículo blanco.

Es el caso que me ha quedado más justo. El error angular fue de **0,76°** y el lateral de **33 cm**. Como había fijado un máximo de 30 cm, el programa se quedó en `PARADO` antes de completar el acercamiento al coche delantero. En el vídeo se aprecia que todavía queda espacio para avanzar.

<!-- Sustituye la siguiente línea por el enlace de GitHub al tercer vídeo. -->
[Ver vídeo sin el coche de atrás](videos/sin-coche-trasero.mp4)

## Conclusiones

La parte que más tiempo me ha llevado ha sido decidir **dónde empezar a girar y cuándo hacer el contragiro**. Al principio intentaba corregir la posición cuando el coche ya estaba dentro del hueco, pero en ese momento apenas tenía espacio para maniobrar. En la prueba sin el coche delantero conseguí mejorar bastante el resultado cambiando el punto desde el que empezaba la maniobra.

Como mejora pendiente, aprovecharía el espacio que queda delante en la tercera prueba para terminar de acercar el coche a la acera y volver a enderezarlo antes de dar por finalizado el aparcamiento.
