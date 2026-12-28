# P6 - End to End Visual Control

En esta práctica el Fórmula 1 tiene que seguir la línea roja del circuito usando solo la cámara. Es lo mismo que hacíamos en el Follow Line de Robótica Móvil, pero en vez de programar el control con OpenCV y PID, ahora una red neuronal recibe la imagen y devuelve directamente la velocidad lineal (V) y la angular (W).

La técnica se llama Behavior Cloning: un experto conduce bien, se guardan las imágenes con sus órdenes y la red aprende a imitarlo. El código está hecho con ayuda de IA.

## Vídeo

Entrenamientos en los tres circuitos:

- Montreal:
  https://youtu.be/_BnG935F6-w

- Montmelo:
  https://youtu.be/JqYzxkZUmL0

- Nurburgring:
  https://youtu.be/zJ4Mon9YT9w


Vuelta completa al circuito simple, que no se usó para entrenar:



https://youtube.com/shorts/QBrdroGNwjk?feature=share

Tiempo de vuelta: 46 segundos

## Dataset

El experto detecta la línea roja, calcula el giro hacia un punto adelantado de la línea y baja la velocidad cuando viene una curva. Con él grabé 5000 imágenes en cada uno de estos circuitos, la mitad en cada sentido:

- Montmeló
- Montreal
- Nürburgring

Mientras graba, el programa empuja el coche fuera de la línea de vez en cuando, pero guarda siempre la orden correcta. Así la red también ve cómo volver a la línea cuando se desvía.

De cada imagen solo se usa la franja que está justo debajo del horizonte, reducida a 200x66.

## Entrenamiento

Como hay muchas más rectas que curvas, casi todas las imágenes tienen una W cercana a cero. Para que la red no aprenda a ir siempre recta, los giros menos frecuentes se eligen más veces al entrenar.

<img width="1200" height="420" alt="distribucion" src="https://github.com/user-attachments/assets/e12a5414-44fa-4a4c-bbc6-d5aede6d3603" />


También hay aumentado de datos: imágenes en espejo cambiando el signo de W, cambios de brillo y color, y algo de ruido.

La red es PilotNet con dos salidas, V y W. La entrené en Google Colab durante 40 épocas, con un 80% de los datos para entrenar y un 20% para validar. Al final se exporta a ONNX para poder usarla en Unibotics.

<img width="720" height="420" alt="curva_perdida" src="https://github.com/user-attachments/assets/65820719-69b5-4a85-9493-872fb63f24d4" />


En esta gráfica se compara lo que hace el experto con lo que predice la red. Cuanto más cerca de la diagonal, mejor:

<img width="1080" height="480" alt="prediccion" src="https://github.com/user-attachments/assets/5f3c483d-b25d-4443-943d-ee9d55c7be91" />


| Salida | R2 en validación |
|---|---|
| V | 0.998 |
| W | 0.998 |

## Conducción

En cada iteración del bucle se coge la imagen, se recorta igual que en el entrenamiento, se pasa por la red y se mandan V y W a los motores.

Si la línea desaparece de la imagen, el coche va despacio y gira hacia el último lado donde se vio hasta que la encuentra.

Primero lo probé con la velocidad que daba la red. Como iba estable, multipliqué V y W por 1.2 para bajar el tiempo de vuelta, y me quedé con ese valor.

## Problemas

- **El programa no arrancaba.** No salía nada en la consola. Probando por partes vi que el modelo y la cámara funcionaban, y se arregló ejecutando la red en CPU y cambiando el orden de los imports.
- **El coche se salía en Nürburgring al grabar.** Los empujones eran demasiado fuertes y a veces pillaban en plena curva. Ahora solo se hacen cuando el coche va centrado y sin curva fuerte.
- **Sobrescribí un circuito.** Se me olvidó cambiar el nombre del circuito en el código y tuve que repetir grabaciones.

## Conclusión

La red ha aprendido a seguir la línea imitando al experto y completa un circuito que no había visto. Lo que más me ha llamado la atención es que el dataset importa tanto como la red: si solo ve ejemplos en los que todo va bien, no sabe qué hacer cuando se desvía.
