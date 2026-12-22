# Práctica 2 · Rescate de personas con un dron

**Robótica de Servicio · Unibotics**

## Introducción

En esta práctica he programado un dron que despega desde una lancha, se dirige a la zona donde se ha perdido el contacto con un grupo de personas y utiliza la cámara inferior para localizar sus caras. Cada vez que vuelve a la lancha, comunica las coordenadas aproximadas de las personas nuevas que ha encontrado.

Como el dron desconoce cuántas personas hay, he fijado el final de la búsqueda en **470 m de barrido**. En la ejecución que he grabado ha localizado a **6 personas en 3 vuelos**, con dos paradas para recargar.

## Vídeo de la práctica

https://youtu.be/j6BQGQZTZy0

| Minuto | Qué se ve en la grabación |
|---|---|
| **01:14** | La cámara muestra la primera cara inclinada y el dron la marca en verde. |
| **05:55** | En la terminal aparecen las tres primeras coordenadas y el aviso de batería al 100 %. |
| **06:57** | El contador vuelve a avanzar desde los 179,5 m que llevaba antes de recargar. |
| **10:30** | El dron regresa por segunda vez con 372,8 m de búsqueda acumulada. |
| **14:04** | Ya ha registrado a seis personas y sigue buscando porque aún le quedan metros por recorrer. |
| **15:00** | El dron está en la lancha y comunica las dos últimas posiciones. |

## Desplazamiento a la zona de rescate

Al principio empezaba la espiral nada más despegar. El problema era que daba las primeras vueltas alrededor de la lancha, a unos 50 m de donde estaban las personas.

Para calcular el desplazamiento convertí las coordenadas GPS del [enunciado](https://jderobot.github.io/RoboticsAcademy/exercises/Drones/rescue_people/) a UTM y resté la posición de la lancha a la de la zona de búsqueda. Obtuve 40,34 m hacia el este y 30,28 m hacia el sur. Al probar los ejes indicados en el enunciado, vi que el dron se alejaba de los muñecos en una de las direcciones. Cambié el signo de la X y dejé el centro en **X = 30,28 m e Y = −40,34 m** para mi escenario.

Antes de despegar guardo la posición de la lancha. El dron sube a 3 m de altura, mantiene la orientación fija y se desplaza directamente hasta el centro de búsqueda.

## Barrido en espiral

Elegí una espiral cuadrada para explorar primero los alrededores del punto que me daban. El dron cambia de dirección 90° en cada esquina y aumenta la longitud cada dos tramos. Así recorre 1 m, 1 m, 2 m, 2 m, 3 m, 3 m y continúa ampliando la espiral.

En una prueba con **1,5 m entre pasadas** solo localicé a cinco personas. Al final del recorrido veía bastante agua vacía y ya había sobrepasado la zona donde estaban los muñecos. Decidí acercar las pasadas a **1 m** para aprovechar mejor el recorrido y aumentar las posibilidades de que cada cara pasase cerca del centro de la imagen.

Para medir el barrido voy sumando la distancia horizontal entre posiciones consecutivas. Los viajes a la lancha y al punto de reanudación consumen batería, pero quedan fuera de ese contador.

## Detección de caras y coordenadas

Utilizo la cámara ventral y el detector de caras Haar de OpenCV. Como los muñecos están orientados de distintas maneras, convierto la imagen a escala de grises y la giro de **30° en 30°**. Así puedo probar hasta doce orientaciones sin girar el dron.

Cuando encuentro una cara, deshago la rotación para situar su centro en la imagen original. En el vídeo se puede ver cómo el recuadro verde sigue a la primera cara durante varios segundos y el contador se mantiene en uno.

Para guardar una persona hago dos comprobaciones.

- **Centrado.** Al principio admitía un margen del 15 % a cada lado del centro. Algunas caras se veían bien, pero quedaban fuera de esa franja. Lo amplié al 23 % del ancho y del alto.
- **Distancia a detecciones anteriores.** Si la cara está centrada, tomo la posición del dron como estimación de la ubicación de la persona. Si ya tengo una posición guardada a menos de 2 m, descarto la detección.

## Batería y reanudación

He simulado una autonomía de **6 minutos por vuelo**. Al llegar al 25 % de batería, el dron dispone de 90 segundos de reserva para volver. Antes de regresar guarda dónde ha interrumpido la búsqueda y conserva la esquina hacia la que se dirigía.

En una de las pruebas se quedó en la lancha con 135,3 m recorridos y la batería bajó hasta el 0 % sin empezar la recarga. Estaba esperando una confirmación de aterrizaje que no llegaba. Añadí una segunda comprobación que exige que el dron permanezca durante dos segundos a menos de 60 cm de la base, con una diferencia de altura inferior a 15 cm y una velocidad vertical inferior a 5 cm/s en valor absoluto.

Tras aterrizar, comunica las coordenadas nuevas y espera 10 segundos para recargar. Después vuelve al punto de pausa y termina el tramo pendiente. Si fuera directamente a la siguiente esquina, se dejaría parte de ese tramo sin explorar.

## Resultados

| Vuelo | Barrido acumulado | Personas nuevas | Motivo de regreso |
|---|---:|---:|---|
| Primero | 179,5 m | 3 | Batería baja |
| Segundo | 372,8 m | 1 | Batería baja |
| Tercero | 470,39 m | 2 | Recorrido completado |

Estas son las coordenadas aproximadas que comunicó el dron en la lancha, en metros respecto al punto de despegue.

| Persona | X (m) | Y (m) | Vuelo |
|---|---:|---:|---|
| 1 | 30,91 | −40,39 | Primero |
| 2 | 35,25 | −35,28 | Primero |
| 3 | 24,78 | −34,36 | Primero |
| 4 | 38,26 | −31,26 | Segundo |
| 5 | 40,30 | −33,49 | Tercero |
| 6 | 41,28 | −39,93 | Tercero |

## Conclusiones

El cambio que más me ayudó fue reducir la separación de la espiral. En la prueba final registré a las seis personas y pude comprobar que, después de cada recarga, el dron continuaba desde los metros que ya llevaba acumulados.

Lo siguiente que mejoraría sería la precisión de las coordenadas. Al usar la posición del dron puedo confundir a dos personas cercanas. Con la calibración de la cámara y la altura de vuelo podría estimar cuánto se desplaza cada cara respecto al punto que tengo justo debajo.
