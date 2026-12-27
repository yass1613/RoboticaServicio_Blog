# P6 - End to End Visual Control

## Objetivo

En esta práctica hay que conseguir que un Fórmula 1 recorra un circuito siguiendo la línea roja, usando solo la cámara que lleva delante. Es la misma idea que el Follow Line de Robótica Móvil, pero allí programábamos nosotros la solución con OpenCV y controladores PID. Aquí es una red neuronal la que recibe la imagen y devuelve directamente la velocidad lineal (V) y la angular (W).

La técnica se llama Behavior Cloning: un experto conduce bien, se guardan las imágenes junto con las órdenes que da, y la red aprende a imitarlo.

## Estado de la práctica

No he podido terminarla. Unibotics me dejó de funcionar el domingo 27 de diciembre a las 13:00, el mismo día de la entrega, y sin el simulador no puedo grabar el dataset ni evaluar la red. Al entrar en la página, [qué ocurre].

<img width="1849" height="1005" alt="Screenshot From 2026-12-27 21-03-52" src="https://github.com/user-attachments/assets/6ca53d99-8fcb-48fe-9303-18f1f5f08704" />
<img width="1849" height="1005" alt="Screenshot From 2026-12-27 21-04-05" src="https://github.com/user-attachments/assets/49b3915d-fab0-42fe-871e-14e49b5e5a49" />



## Lo que he podido probar

Antes de la caída solo me dio tiempo a hacer el primer paso, que era comprobar que se puede ejecutar una red dentro del ejercicio. Para esto usé un programa de conducción y un modelo ONNX de prueba, los dos generados con IA. El modelo no está entrenado con un dataset mío.

La primera vez no salía nada en la consola, así que fui cargando las cosas por partes para ver dónde se quedaba. Con eso vi que el modelo se cargaba bien y que llegaban las imágenes de la cámara, de 640x480.

https://youtu.be/QbTGswTYWYU

Después ejecuté el programa de conducción en el circuito simple.

## Cómo quiero continuar

**Dataset.** Usaré como experto un controlador que siga la línea y guardaré cada imagen con su V y su W. Grabaré en Montmeló, Montreal y Nürburgring, en los dos sentidos. El circuito simple lo dejo fuera porque es el que sirve para evaluar.

También quiero empezar desde posiciones malas, con el coche separado de la línea o girado. Si la red solo ve ejemplos en los que todo va bien, no sabrá qué hacer cuando se desvíe un poco.

**Balanceo.** En un circuito hay muchas más rectas que curvas, así que casi todas las imágenes tendrán una W cercana a cero. Si entreno con los datos tal cual, la red tenderá a ir recta. Por eso hay que equilibrar los giros antes de entrenar. Además, puedo voltear las imágenes en horizontal cambiando el signo de W y así tengo más ejemplos de curvas a los dos lados.

**Red.** La idea es usar PilotNet, que es pequeña y está pensada para esto. Recortaré la parte de arriba de la imagen, porque por encima del horizonte no hay información útil.

**Evaluación.** Probaré la red en el circuito simple y en los demás, mirando el tiempo de vuelta, las oscilaciones y si es capaz de volver a la línea cuando la pierde.

## Qué falta

- Grabar el dataset propio
- Entrenar la red y exportarla a ONNX
- Dar una vuelta completa al circuito simple
- Probarla en el resto de circuitos y grabar el vídeo

Cuando la página vuelva a funcionar seguiré por aquí y actualizaré esta entrada con los resultados.
