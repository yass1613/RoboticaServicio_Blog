# Práctica: Amazon Warehouse

En esta práctica programo un robot logístico que mueve solo las 6 estanterías del almacén Warehouse 1 de Unibotics. El robot se mete debajo de una estantería, la levanta, la lleva a otra zona, la deja y va a por la siguiente.

Para calcular los caminos uso la biblioteca **OMPL**, y para seguirlos un pilotaje reactivo que solo usa la posición del robot, sin láser. La práctica tiene tres partes:

| Parte | Robot | Cómo se planifica |
|---|---|---|
| A | Cuadrado | El robot es un punto y los obstáculos están engordados |
| B | Cuadrado | Obstáculos sin engordar y geometría real, distinta a la ida y a la vuelta |
| C | Ackermann | Geometría real y radio mínimo de giro |

## Índice

- [Vídeos](#vídeos)
- [El mapa](#el-mapa)
- [Máquina de estados](#máquina-de-estados)
- [Parte A: robot puntual](#parte-a-robot-puntual)
- [Parte B: geometría real](#parte-b-geometría-real)
- [Parte C: robot Ackermann](#parte-c-robot-ackermann)
- [Dificultades](#dificultades)
- [Conclusiones](#conclusiones)

## Vídeos

<!-- Cambia cada línea por el enlace a tu vídeo -->

- Parte A: https://youtu.be/cUI6E5LcYGo
- Parte B: https://youtu.be/vB8lzAJUNuo
- Parte C: https://youtu.be/vtpUeCZsOJc

## El mapa

### De metros a píxeles

La posición del robot viene en metros, pero el mapa es una imagen, así que hay que convertir de uno a otro. Cada píxel son 0,05 m. En la imagen, el eje X del mundo apunta hacia arriba y el eje Y hacia la izquierda, por eso las dos coordenadas van restando:

```python
def pixel(p):
    return (int(math.floor((Y_MAX - p[1]) / RESOLUCION)),
            int(math.floor((X_MAX - p[0]) / RESOLUCION)))
```

### Las estanterías

En el mapa, de cada estantería solo se ven las cuatro patas, que son manchas pequeñas. Las busco con `connectedComponentsWithStats` de OpenCV alrededor de las coordenadas del enunciado y las borro. Así me queda un mapa solo con lo que no se mueve: paredes, cajas y demás.

Después, cada vez que necesito el mapa, dibujo encima las estanterías como rectángulos en la posición que tengan en ese momento:

```python
def construir_mapa(sin=None):
    mapa = fijo.copy()
    for i, (x, y) in enumerate(estanterias):
        if i != sin:
            cv2.rectangle(mapa, pixel((x + LARGO_EST/2, y + ANCHO_EST/2)),
                          pixel((x - LARGO_EST/2, y - ANCHO_EST/2)), 1, -1)
    return mapa
```

Con esto, actualizar el mapa es muy fácil:

- Cuando el robot **levanta** una estantería, llamo a la función con `sin=indice` y esa estantería deja de ser un obstáculo.
- Cuando la **deja**, guardo su nueva posición y a partir de ahí vuelve a aparecer en el mapa, pero en el sitio nuevo.

Por eso no hace falta borrar a mano las estanterías del simulador.

### Dónde las dejo

He elegido seis plazas fijas en la parte de abajo del almacén, una al lado de otra. Están ordenadas igual que las estanterías, así los caminos no se cruzan y dejar una no tapa el paso a las siguientes.

## Máquina de estados

Las tres partes siguen el mismo ciclo, que se repite para cada estantería:

1. **Planificar la ida** hasta un punto delante de la estantería.
2. **Seguir el camino.**
3. **Ponerse recto y entrar** debajo de la estantería.
4. **Levantar** la plataforma y quitar la estantería del mapa.
5. **Salir marcha atrás** con la estantería encima.
6. **Planificar la vuelta** hasta un punto delante de la plaza libre.
7. **Seguir el camino** y entrar recto en la plaza.
8. **Bajar** la plataforma y apuntar la nueva posición en el mapa.
9. **Salir** y pasar a la siguiente.

El planificador solo se encarga de los trayectos largos. Entrar y salir de las estanterías lo hago siempre en línea recta, porque el hueco entre las patas es estrecho y el robot tiene que ir centrado.

## Parte A: robot puntual

La idea es tratar el robot como si fuera un punto. Para que no choque, los obstáculos se engordan con el radio del robot. Si el centro cae en un píxel libre del mapa engordado, el robot cabe:

```python
def engordar(mapa, radio):
    r = math.ceil((radio + MARGEN) / RESOLUCION)
    disco = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (2*r+1, 2*r+1))
    return cv2.dilate(mapa, disco, borderType=cv2.BORDER_CONSTANT, borderValue=1)
```

El radio es la mitad de la diagonal, para que valga con cualquier orientación:

- **Ida:** unos 0,41 m, porque va el robot solo.
- **Vuelta:** unos 1,09 m, porque la estantería es mucho más grande que el robot.

A los dos les sumo 7,5 cm de margen.

En OMPL uso `RealVectorStateSpace(2)`, ya que solo hacen falta X e Y. El planificador es **RRT\***, que sigue mejorando el camino durante el tiempo que le des e intenta que sea lo más corto posible. Si no encuentra ninguno, pruebo con RRTConnect, que suele encontrar una solución antes, aunque no sea la mejor.

Para seguir el camino, el robot va apuntando a cada punto. Cuanto peor orientado está, más despacio avanza, y si el error es grande gira parado.

**El problema** de esta parte es que un círculo de más de un metro de radio se parece poco a una estantería, que mide 2,02 x 0,84 m. Se pierden sitios por los que en realidad sí cabe. Por eso, en la entrada a la plaza, donde el robot va recto y no gira, compruebo solo el rectángulo que ocupa la estantería.

<!-- Añade aquí una captura del panel con los obstáculos engordados -->

## Parte B: geometría real

Aquí los obstáculos ya no se engordan. Lo que hago es representar el robot como un conjunto de puntos que cubren su rectángulo, y uso dos huellas:

| Trayecto | Huella | Holgura por lado |
|---|---|---|
| Ida | Robot, 0,55 x 0,60 m | 12 cm |
| Vuelta | Estantería, 2,02 x 0,84 m | 5 cm |

Para saber si una posición es válida, giro la huella, la coloco en el mapa y miro si algún punto cae en un píxel ocupado:

```python
def cabe(mapa, huella, x, y, yaw):
    c, s = math.cos(yaw), math.sin(yaw)
    px = x + c*huella[0] - s*huella[1]
    py = y + s*huella[0] + c*huella[1]
    v = np.floor((X_MAX - px) / RESOLUCION).astype(int)
    u = np.floor((Y_MAX - py) / RESOLUCION).astype(int)
    if u.min() < 0 or v.min() < 0 or u.max() >= ancho or v.max() >= alto:
        return False
    return not mapa[v, u].any()
```

Ahora la orientación importa: puede que la estantería quepa a lo largo por un sitio, pero no atravesada.

### Por qué Reeds-Shepp

Lo primero que se le ocurre a uno es usar `SE2StateSpace`, que ya tiene X, Y y orientación. El problema es que une dos posiciones moviendo las tres cosas a la vez, y eso puede dar un desplazamiento de lado. Aunque el robot se llame holonómico, con `setV` y `setW` solo puede avanzar y girar.

Por eso uso `ReedsSheppStateSpace`, que une las posiciones solo con rectas y arcos, hacia delante o marcha atrás. Así, el camino que comprueba OMPL es uno que el robot puede seguir de verdad.

### Seguimiento del camino

Como ahora hay curvas, no basta con ir de punto en punto. Uso **persecución pura** (*pure pursuit*): el robot mira un punto del camino que está 55 cm por delante y calcula el arco para llegar hasta él. La curvatura de ese arco es:

```
curvatura = 2 * lateral / distancia²
```

`lateral` es lo que se desvía ese punto hacia un lado visto desde el robot. La velocidad de giro es la velocidad de avance por la curvatura.

Otra cosa que cambia es que la estantería se entrega **marcha atrás**. Después de sacarla, el robot ya está de espaldas a la zona de entrega, así que no tiene que dar la vuelta con ella encima.

<!-- Añade aquí una captura del panel con la silueta de la estantería -->

## Parte C: robot Ackermann

Este robot gira como un coche, así que **no puede girar parado**. La planificación es la misma que en la parte B, pero cambian varias cosas.

**El radio de giro.** El mínimo sale de la distancia entre ejes y del ángulo máximo de las ruedas:

```
0,488 / sin(0,64) = 0,82 m
```

Yo planifico con 1,10 m para que al robot le quede margen para corregir.

**El punto de referencia.** El camino se calcula para el eje trasero, no para el centro, porque es el punto que sigue los arcos de Reeds-Shepp. El eje está 24 cm por detrás del centro, y eso hay que tenerlo en cuenta al colocar la huella.

**`setW` no hace lo mismo.** En el robot cuadrado gira el robot. En el Ackermann, lo que decide el ángulo de las ruedas es la relación entre `W` y `V`, y si el robot no avanza, no gira.

**Las ruedas tardan en orientarse**, alrededor de un segundo. Si no se tiene en cuenta, el robot empieza tarde las curvas y se sale del camino. Para arreglarlo estimo cómo están las ruedas y pido un poco más de giro del necesario:

```python
deseado = math.atan(BATALLA * curvatura)
pedido = limitar(ruedas + 2.5*(deseado - ruedas), GIRO_MAXIMO)
ruedas += (pedido - ruedas) * dt
```

Además, al empezar cada tramo dejo que las ruedas se orienten con el robot casi parado.

**Alinearse.** Como no puede corregir girando en el sitio, antes de entrar compruebo si está recto. Si se ha desviado más de 8 cm o 0,17 rad, vuelve a planificar y hace otra maniobra, parecida a cuando se aparca un coche. También le dejo más distancia antes de las estanterías y de las plazas.

<!-- Añade aquí una captura de una maniobra del Ackermann -->

## Dificultades

- **Centrar la estantería.** El enunciado da X = 3,728, pero midiendo las patas en el mapa el centro queda más cerca de 3,84. En la parte C es importante, porque la plataforma es más pequeña.
- **El robot cuadrado no gira sobre su centro.** Gira sobre el eje de las ruedas, que está 5 cm por delante. Si se controla el centro, al alinearse se desplaza y entra descentrado. La solución es controlar el eje.
- **No pedir demasiada precisión.** Con una tolerancia de pocos milímetros, el robot puede quedarse oscilando alrededor del punto sin terminar nunca. Es mejor una tolerancia razonable e ir corrigiendo en la recta de entrada.
- **La hora del simulador.** La documentación dice que se lee con `sec` y `nanosec`, pero en la HAL se llaman `seconds` y `nanoseconds`, y el programa fallaba nada más arrancar.
- **La plataforma.** `getLiftState()` devuelve la última orden, no si la plataforma ha terminado de moverse. Por eso espero 2 segundos antes de mover el robot.

## Conclusiones

En las tres partes el robot consigue mover las 6 estanterías. La diferencia está en lo que se parece el modelo al robot real:

- La **A** es la más sencilla y la comprobación es muy rápida, pero desperdicia mucho espacio cuando lleva la estantería.
- La **B** aprovecha mejor el espacio, a cambio de comprobar muchos más puntos y de planificar también la orientación.
- La **C** añade las restricciones de movimiento, y ahí el control importa tanto como la planificación.

Lo más importante que saco de la práctica es que no basta con encontrar un camino libre de obstáculos: tiene que ser un camino que el robot pueda seguir.
