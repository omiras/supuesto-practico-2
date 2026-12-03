# Supuesto práctico 2 · Festival Horizonte

**UF1842 · Duración: 4 horas · Puntuación máxima: 10 puntos**

El Festival Horizonte abre su web esta semana. El equipo necesita completar el perfil de un artista, el calculador de entradas y un minijuego para el público. Los tres ejercicios son independientes.

## Uso de herramientas de inteligencia artificial

Puedes usar IA como apoyo para aclarar dudas puntuales, consultar documentación, entender código existente y obtener pistas o ejemplos pequeños. La solución completa y las partes sustanciales de cada ejercicio deben ser de elaboración propia.

Debes poder explicar y justificar el código que entregues y modificarlo si el docente te lo pide. Si usas un asistente, empieza con el [prompt de tutoría](PROMPT-IA.md).

Abre cada ejercicio con Live Server, guarda tus cambios y comprueba los casos indicados. Consulta la [rúbrica de evaluación](RUBRICA.md).

## 1. Perfil del artista · 4 puntos

Carlos participa en el festival. Su ficha ya muestra el nombre, pero el público necesita ver el resto del perfil y poder darle un «Me gusta».

Abre [el perfil del artista](1-ejercicio-profile/index.html) y completa su JavaScript.

1. Muestra la edad, el lugar de nacimiento y la foto a partir del objeto `profile`.
2. Muestra el número inicial de «Me gusta» guardado en `profile.likes`.
3. Cada vez que se pulse el botón de «Me gusta», suma uno a `profile.likes` y actualiza el contador visible.

Comprueba que empieza en 15 y muestra 17 tras dos clics. Cambia temporalmente un dato de `profile` y recarga para comprobar que la ficha lo lee del objeto.

## 2. Entradas del concierto · 4 puntos

La taquilla quiere que el público pueda calcular el coste de sus entradas antes de reservar. Se pueden combinar localidades de platea (100 €) y anfiteatro (25 €).

Abre [el formulario de entradas](2-ejercicio-formulario/index.html) y completa su JavaScript.

1. Gestiona el evento `submit` del formulario y evita que se recargue la página.
2. Lee las dos cantidades introducidas y trátalas como números.
3. Calcula el total con los precios facilitados en JavaScript y muéstralo en la página cada vez que se envíe el formulario.

Comprueba estos casos.

| Platea | Anfiteatro | Total |
| ---: | ---: | ---: |
| 2 | 3 | 275 € |
| 0 | 4 | 100 € |
| 1 | 0 | 100 € |
| 0 | 0 | 0 € |

## 3. Reto Phaser 3 · 2 puntos

El festival tiene un minijuego de plataformas en el que se recogen estrellas. El equipo quiere ajustar el marcador y ofrecer una segunda forma de mover al personaje antes de publicar el juego.

![Estrella del minijuego de Phaser](3-ejercicio-phaser/assets/star.png)

Abre [el juego de Phaser](3-ejercicio-phaser/index.html) con Live Server. Usa las flechas izquierda y derecha para moverte y la flecha arriba para saltar. Edita el bloque `<script>` al final del HTML. La biblioteca y las imágenes están incluidas en la carpeta.

Los requisitos 1 a 4 se pueden resolver cambiando una línea por apartado.

1. Prueba a poner el texto del marcador «Score» al doble de su tamaño actual.
2. Cambia el color del marcador por uno visible distinto del negro.
3. Haz que cada estrella recogida sume un solo punto.
4. Haz que el personaje aparezca en la mitad derecha de la pantalla al iniciar la partida.
5. **Apartado especialmente difícil.** Haz una copia de seguridad de tu código antes de empezar este apartado. Consulta la documentación de Phaser 3 y añade movimiento hacia la izquierda con **A** y hacia la derecha con **D**. Conserva los controles con flechas.

Recarga para comprobar la posición inicial. Recoge dos estrellas y comprueba que el marcador pasa de 0 a 1 y luego a 2. Prueba los dos juegos de teclas.

[Ejemplo original en Phaser Labs](https://labs.phaser.io/edit.html?src=src/games/firstgame/part9.js&v=3.55.2)

### Documentación de Phaser 3

- [Controles con teclado en el juego del tutorial](https://phaser.io/tutorials/making-your-first-phaser-3-game/part7)
- [API de teclado de Phaser 3](https://docs.phaser.io/api-documentation/3.88.2/class/input-keyboard-keyboardplugin)
- [Marcador y recogida de estrellas en el juego del tutorial](https://phaser.io/tutorials/making-your-first-phaser-3-game/part9)

🎬 [Vídeo con las funcionalidades esperadas](https://1drv.ms/f/c/76bcaa32df636442/IgBV9JVHyze3T7rt84N8S8huAY-kq9fS4eZQRjAs6k-8zmM?e=0n1RLG)

## Motivación

En vuestro desarrollo profesional os vaís a tener que entender y trabajar con herramientas con poco margen de tiempo. Es necesario coger soltura en detectar estructura de datos conocidos, nombres de funciones y variables sugerentes; o saber explorar la documentación de una biblioteca para poder llevar a cabo el trabajo.
