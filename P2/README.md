# Práctica 2 · Rescate de personas con un dron

**Robótica de Servicio · Unibotics**  

## Introducción

En esta práctica he programado un dron que despega desde una lancha y se desplaza hasta la zona donde se ha perdido el contacto con un grupo de personas. Una vez allí, utiliza la cámara inferior para buscar sus caras y guarda las coordenadas aproximadas de cada persona para poder informar a la vuelta.

En una de las primeras pruebas se veía perfectamente a una persona en la cámara y, aun así, el dron pasaba por encima sin apuntarla. Fue uno de los problemas que más me ayudó a entender la práctica. Para que el dron registre a alguien tienen que cumplirse tres condiciones distintas. Tiene que detectar la cara, verla lo suficientemente centrada y comprobar que no la ha guardado antes.

## Vídeo de la práctica completa

https://youtu.be/j6BQGQZTZy0

En esta ejecución el dron registró **6 personas en 3 vuelos**, con dos paradas para recargar. Estos son los momentos que mejor muestran cómo funciona la búsqueda.

| Minuto | Qué se ve en la grabación |
|---|---|
| **01:14** | La cámara ventral muestra la primera cara inclinada con el recuadro verde. La terminal registra una persona. |
| **05:55** | En la lancha se ven las tres primeras coordenadas y el aviso de batería al 100 %. El barrido lleva 179,5 m. |
| **06:57** | El dron ya está buscando otra vez. En la terminal se aprecia cómo el contador pasa de 179,5 m a 181,6 m y sigue aumentando. |
| **10:30** | El dron vuelve por segunda vez por batería baja. El contador permanece en 372,8 m durante el regreso. |
| **11:40** | Tras la segunda recarga se ve la cuarta coordenada en la terminal y el dron vuelve al punto de pausa con los mismos 372,8 m. |
| **14:04** | La terminal ya muestra seis personas. El dron sigue buscando porque aún le quedan metros por recorrer. |
| **15:00** | El dron está en la lancha. Se ven las dos últimas coordenadas, el total de personas y los 470,39 m de búsqueda. |

## Objetivos

- Llegar directamente a la zona de rescate y empezar el barrido desde su centro.
- Detectar caras en distintas orientaciones y evitar contar varias veces a la misma persona.
- Volver a la lancha con batería suficiente, informar y retomar el recorrido donde lo había dejado.
- Completar una distancia de búsqueda configurable sin saber de antemano cuántas personas hay.

## 1. De la lancha a la zona de rescate

Mi primer error fue comenzar la espiral nada más despegar. Así, las primeras vueltas las daba alrededor de la propia lancha, a unos **50 metros** de donde tenía que buscar.

El enunciado proporciona dos posiciones GPS. Para calcular la distancia entre ellas pasé las coordenadas a UTM, donde puedo trabajar directamente en metros.

| Punto | Latitud | Longitud | Este UTM (m) | Norte UTM (m) |
|---|---|---|---:|---:|
| Lancha | 40°16′48,2″ N | 3°49′03,5″ O | 430 492,16 | 4 459 162,06 |
| Zona de búsqueda | 40°16′47,23″ N | 3°49′01,78″ O | 430 532,50 | 4 459 131,78 |

Al restar la posición de la lancha a la de la zona de búsqueda obtuve un desplazamiento de **40,34 m hacia el este y 30,28 m hacia el sur**. Según los ejes indicados en el enunciado, X positiva hacia el norte e Y positiva hacia el oeste, mi primera referencia fue X = −30,28 m e Y = −40,34 m.

Al probarlo en mi escenario, el dron se desplazaba hacia la derecha, pero se alejaba de los muñecos en el otro eje. Mantuve la Y y cambié el signo de la X. Con ese ajuste llegué a la zona correcta. Dejé el centro de la espiral en **X = 30,28 m e Y = −40,34 m**. El cambio de signo fue un ajuste que hice al probar el recorrido en el simulador.

Antes de despegar guardo la posición de la lancha para poder volver al mismo punto. Una vez alcanzados los 3 m de altura, mantengo fija la orientación del dron. Así puede desplazarse lateralmente sin tener que girar en cada esquina.

Doy por alcanzado un objetivo cuando la distancia horizontal hasta él es inferior a 30 cm y el error de altura también es inferior a 30 cm. Esperar a que las coordenadas coincidieran exactamente haría más difícil pasar al siguiente tramo.

## 2. Cómo he organizado el vuelo

He utilizado una máquina de estados. Al salir de la lancha por primera vez, el destino es el centro de búsqueda. Después de recargar, el destino pasa a ser el punto donde interrumpí la espiral.

| Fase | Qué hace el dron |
|---|---|
| Despegue | Sube hasta los 3 m sobre la lancha. |
| Desplazamiento | Se dirige al centro de búsqueda o al punto donde se quedó antes de recargar. |
| Búsqueda | Recorre la espiral, acumula metros y guarda las posiciones de las personas. |
| Regreso y aterrizaje | Vuelve al alcanzar la reserva de batería o al completar el recorrido. Al aterrizar comunica las nuevas coordenadas. |
| Recarga o fin | Si quedan metros, espera 10 segundos y vuelve a despegar. Si ha terminado, se queda en la lancha. |

Al principio hacía que el dron volviera cada vez que encontraba a alguien. Con la zona a unos 50 m de la lancha, cada detección suponía aproximadamente 100 m extra entre ida y vuelta. En la versión final puedo guardar varias personas durante un mismo vuelo. Detectar una cara ya no interrumpe el barrido.

## 3. Barrido en espiral cuadrada

Como conozco un punto aproximado donde puede haber personas, me interesa recorrer primero sus alrededores. Por eso elegí una espiral cuadrada. Para generarla solo necesito saber hacia dónde voy, cuánto mide el tramo y cuántos tramos llevo con esa longitud.

Empiezo en el centro y voy cambiando de dirección en el orden +X → +Y → −X → −Y. Cada dos tramos aumento la longitud en un metro. Los primeros objetivos, tomando el centro de búsqueda como origen, quedan así.

| Tramo | Movimiento | Posición al terminar (m) |
|---:|---|---|
| 1 | 1 m en +X | (1, 0) |
| 2 | 1 m en +Y | (1, 1) |
| 3 | 2 m en −X | (−1, 1) |
| 4 | 2 m en −Y | (−1, −1) |
| 5 | 3 m en +X | (2, −1) |
| 6 | 3 m en +Y | (2, 2) |

Lo importante es aumentar la longitud cada dos tramos. Si avanzara siempre la misma distancia y girara 90° al llegar a cada esquina, después del cuarto giro volvería al punto de partida y repetiría el mismo cuadrado.

### ¿Por qué reduje la separación?

Con las pasadas separadas **1,5 m** llegué a registrar cinco personas. Al final de la prueba el dron ya estaba recorriendo bastante agua por fuera de la zona donde había visto a los muñecos. Antes de seguir ampliando la espiral decidí aprovechar esos metros para pasar más cerca de ellos.

Bajé la separación a **1 m**. Entre dos pasadas rectas y paralelas, un punto situado justo a mitad de camino queda ahora a 50 cm de la trayectoria más cercana, frente a los 75 cm anteriores. Esto es importante porque solo guardo las caras que pasan cerca del centro de la cámara.

### Cómo cuento los metros

He fijado el objetivo en **470 m de búsqueda acumulada**. Durante el barrido sumo las distancias horizontales entre cada dos posiciones consecutivas del dron.

Así cuento lo que se ha desplazado el dron aunque deje un tramo a medias. Cuando vuelvo de recargar, tomo el punto donde reanudo el barrido como referencia para la siguiente medida. De esta forma, la ida y la vuelta a la lancha consumen batería, pero no se suman a los metros de la espiral.

## 4. Detección de caras con OpenCV

Para localizar a las personas utilizo la cámara ventral, que apunta hacia el agua, y el detector de caras frontales de OpenCV basado en cascadas Haar incluido en el ejercicio. Muestro la cámara durante el vuelo y ejecuto el detector únicamente mientras estoy buscando.

### Qué hago si la cara está girada

Los muñecos están orientados de distintas maneras. En vez de hacer girar el dron, convierto la imagen a escala de grises y pruebo rotaciones de 30° en 30°, desde 0° hasta 330°. En el peor caso hago 12 intentos por imagen. Si encuentro una cara centrada, dejo de probar ángulos en ese fotograma.

El detector devuelve un rectángulo en la imagen girada. Para dibujarlo en la vista original necesito recuperar la posición de su centro. Aplico la transformación inversa al punto medio del rectángulo.

Las coordenadas que obtengo están en píxeles y me sirven para comprobar cuánto se aleja la cara del centro de la cámara. Las coordenadas en metros las obtengo después, a partir de la posición del dron.

### ¿Por qué aparece un recuadro verde y el contador sigue igual?

En el minuto **1:14** se ve la primera cara enmarcada en verde. Cuatro segundos después sigue apareciendo en la cámara y el contador continúa en uno. El recuadro indica que el detector ha encontrado una cara en ese fotograma. Para guardarla compruebo además que esté centrada y que su posición no coincida con otra que ya tenga registrada.

En las primeras pruebas solo aceptaba un margen del 15 % a cada lado del centro de la imagen. Algunas caras se veían bien, pero quedaban fuera de esa franja durante toda la pasada. Amplié el margen al 23 % del ancho y del alto. Así aprovecho el 46 % central de cada dimensión sin llegar a aceptar caras situadas en los extremos.

## 5. Cómo guardo las coordenadas sin repetir personas

Cuando la cara está centrada, tomo la posición horizontal del dron como **estimación de la posición de la persona**. Guardo ese par de coordenadas locales en metros. Como el dron se sigue moviendo, puedo ver a la misma persona en varios fotogramas y volver a encontrarla en la siguiente vuelta de la espiral.

Para evitarlo comparo la nueva posición con todas las que ya tengo guardadas.

He utilizado un radio de **2 m**. Por ejemplo, si guardo una detección en (30, −40) y en otra pasada obtengo (31, −40), la distancia entre ambas es de 1 m y descarto la segunda. El inconveniente es que podría confundir a dos personas distintas si sus posiciones estimadas están muy próximas.

Conservo todas las posiciones durante la misión y llevo la cuenta de cuántas he comunicado ya en la lancha. Si en el primer vuelo guardo tres personas y en el siguiente encuentro dos nuevas, al aterrizar por segunda vez imprimo solo las coordenadas de la cuarta y la quinta.

## 6. Batería, aterrizaje y reanudación

Para simular el consumo de batería utilizo un cronómetro. El tiempo empieza a contar antes de cada despegue y sigue avanzando durante los desplazamientos, el barrido y la vuelta. La autonomía está medida en segundos reales, por lo que la velocidad a la que se ejecute el simulador influye en los metros que puedo recorrer por carga.

Con **360 segundos** de autonomía, el 25 % se alcanza a los **270 segundos**. Quedan 90 segundos de reserva para volver y aterrizar. Es un margen fijo que he elegido para esta práctica.

### El problema que tuve al aterrizar

En una prueba el dron llegó a la lancha con **135,3 m** de barrido acumulado. Aunque el dron parecía estar sobre la plataforma, seguía en la fase de aterrizaje. Vi cómo la batería bajaba hasta el 0 % sin que empezase la recarga.

Hasta entonces esperaba a que el simulador confirmara el aterrizaje. Mantuve esa comprobación y añadí una segunda forma de estimar el aterrizaje. Durante dos segundos seguidos tienen que cumplirse estas tres condiciones.

- Distancia horizontal a la posición inicial inferior a 0,6 m.
- Diferencia de altura respecto a la lancha inferior a 0,15 m.
- Velocidad vertical en valor absoluto inferior a 0,05 m/s.

Si alguna deja de cumplirse, reinicio la espera. También permito un único reintento de aterrizaje si pasan ocho segundos y el simulador sigue indicando que el dron está en vuelo, cerca de la base, a más de medio metro de altura y prácticamente sin desplazamiento vertical.

### Cómo retomo un tramo a medias

Al llegar a la reserva guardo el punto donde interrumpí la búsqueda y conservo la esquina hacia la que me dirigía. Necesito las dos posiciones para poder terminar el tramo pendiente.

Por ejemplo, si la batería baja al 25 % cuando llevo 3 m de un tramo de 8 m, después de recargar vuelvo al punto de pausa y desde allí continúo los 5 m restantes. Si volviese directamente a la esquina, dejaría esos 5 m sin comprobar con la cámara.

Una vez en la lancha, informo de las detecciones nuevas y espero **10 segundos** para simular la recarga. Al despegar se reinicia el tiempo de batería. La distancia recorrida, la dirección, la longitud del tramo y las personas encontradas se conservan.

## 7. Resultados de la ejecución

El objetivo era recorrer **470 m de espiral**. El dron terminó con **470,39 m** porque compruebo la distancia después de sumar cada desplazamiento. En la última lectura había superado el objetivo en 39 cm.

| Vuelo | Barrido acumulado al volver | Personas nuevas | Total acumulado | Motivo de la vuelta |
|---|---:|---:|---:|---|
| Primero | 179,5 m | 3 | 3 | Batería baja |
| Segundo | 372,8 m | 1 | 4 | Batería baja |
| Tercero | 470,39 m | 2 | 6 | Distancia completada |

Estas son las posiciones que el dron comunicó en la lancha a lo largo de los tres vuelos. Las he redondeado a dos decimales para poder compararlas. Son estimaciones en metros respecto al punto de despegue.

| Persona | X (m) | Y (m) | Vuelo |
|---|---:|---:|---|
| 1 | 30,91 | −40,39 | Primero |
| 2 | 35,25 | −35,28 | Primero |
| 3 | 24,78 | −34,36 | Primero |
| 4 | 38,26 | −31,26 | Segundo |
| 5 | 40,30 | −33,49 | Tercero |
| 6 | 41,28 | −39,93 | Tercero |

El momento que mejor explica por qué mantuve la búsqueda hasta el final está en el **minuto 14:04**. Después de registrar a la sexta persona, el contador de distancia sigue aumentando. El dron desconoce cuántas personas hay en el escenario y solo da por terminado el barrido cuando alcanza la distancia que le he indicado.

En el aterrizaje final también se ve cómo funciona la comprobación que añadí después de las primeras pruebas. El simulador mostraba un estado desconocido, pero el dron estaba a unos **6 cm del punto de partida**, a la altura de la plataforma y con velocidad vertical prácticamente nula. Tras comprobar que se mantenía estable, dio por terminado el vuelo y comunicó las dos últimas posiciones.

## Conclusiones y posibles mejoras

Lo que más me sirvió fue distinguir entre recorrer más superficie y pasar lo suficientemente cerca de cada persona. Al ver que me quedaban zonas de agua vacía al final de la espiral, decidí juntar las pasadas. También tuve que revisar qué ocurría después de detectar la cara, porque con el margen inicial podía perder una detección válida.

Lo primero que mejoraría sería el cálculo de las coordenadas. Ahora asigno a la persona la posición del dron en cuanto entra en el margen central. Con la calibración de la cámara, la altura y la orientación del dron podría estimar el desplazamiento de la cara respecto al punto que tengo justo debajo. Así podría distinguir mejor a dos personas cercanas.

También me gustaría ajustar la reserva según la distancia a la lancha y el tiempo que haya tardado en regresar en vuelos anteriores. A medida que crece la espiral, el tiempo necesario para volver depende de la esquina en la que se encuentre el dron.
