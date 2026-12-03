# Rúbrica de evaluación · Festival Horizonte

Los ejercicios 1 y 2 valen **4 puntos** cada uno y el ejercicio 3 vale **2 puntos**. El total es de **10 puntos**. Cada fila indica la puntuación completa y la parcial. Si no hay evidencia suficiente, se asignan 0 puntos en ese criterio. Se admiten soluciones equivalentes que cumplan el enunciado.

## 1. Perfil del artista

| Criterio | Máximo | Puntuación completa | Puntuación parcial |
| --- | ---: | --- | --- |
| Edad y lugar de nacimiento | 1 | Muestra ambos datos a partir de `profile`. | 0,5 si muestra correctamente uno de los dos desde el objeto. |
| Foto | 1 | Asigna a la imagen la URL de `profile.foto`. | 0,5 si muestra la foto con una URL fija. |
| Contador inicial | 1 | Muestra el valor inicial de `profile.likes`. | 0,5 si muestra 15 como valor fijo. |
| Botón de «Me gusta» | 1 | Cada clic incrementa `profile.likes` en uno y actualiza el texto del contador. | 0,5 si responde al clic pero solo actualiza el estado o el texto. |
| **Subtotal** | **4** | | |

## 2. Entradas del concierto

| Criterio | Máximo | Puntuación completa | Puntuación parcial |
| --- | ---: | --- | --- |
| Envío | 1 | Gestiona `submit` sin recargar la página. | 0,5 si detecta el envío pero se recarga la página, o si calcula solo con el clic del botón. |
| Cantidades | 1 | Lee las dos cantidades actuales y las usa como números. | 0,5 si lee y trata correctamente una sola cantidad. |
| Cálculo | 1 | Multiplica cada cantidad por la variable de precio correspondiente y suma los importes. | 0,5 si calcula bien un importe o si calcula el total con precios fijos duplicados en la operación. |
| Resultado | 1 | Muestra y actualiza el total en la página, también cuando el total es cero. | 0,5 si solo se muestra en consola o la salida no se actualiza en todos los casos. |
| **Subtotal** | **4** | | |

## 3. Reto Phaser 3

Cada requisito del enunciado tiene su propia fila. El tamaño y el color del marcador valen 0,25 puntos cada uno. La puntuación por estrella, la posición inicial y las teclas A y D valen 0,50 puntos cada uno.

| Apartado | Máximo | Puntuación completa | Puntuación parcial |
| --- | ---: | --- | --- |
| 1. Tamaño del marcador | 0,25 | El texto es más grande que al inicio y sigue siendo legible. | 0,125 si aumenta de tamaño pero parte del texto queda cortada. |
| 2. Color del marcador | 0,25 | Usa un color distinto del negro y el texto se distingue del fondo. | 0,125 si el color cambia pero el contraste dificulta leerlo. |
| 3. Puntos por estrella | 0,50 | Cada estrella suma exactamente 1 y el marcador refleja el acumulado. | 0,25 si la variable suma 1 pero el marcador no refleja el valor correcto. |
| 4. Posición inicial | 0,50 | El personaje aparece dentro de la mitad derecha de la pantalla. | 0,25 si cambia la posición horizontal pero el personaje queda en el centro, a la izquierda o fuera de pantalla. |
| 5. Teclas A y D | 0,50 | A mueve a la izquierda, D a la derecha y las flechas siguen funcionando. | 0,25 si solo funciona una de las nuevas teclas o se pierde algún control original. |
| **Subtotal** | **2** | | |

**Total máximo: 10 puntos.**
