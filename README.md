# Práctica 2: Autoencoders

Aprendizaje Automático II · Sara Carrizosa Tomé y Karla Mederos Delgado

Autoencoders sobre MNIST para dos tareas:

- **Eliminación de ruido:** autoencoder denso frente a convolucional, con varios niveles de ruido gaussiano y una prueba de humano frente a autoencoder.
- **Superresolución:** de 14×14 y 7×7 a 28×28, comparado con el reescalado bicúbico. También se prueban otras resoluciones de entrada (4, 10, 21) y de salida (7×7 → 14×14).

Para evaluar se usan el MSE, el PSNR y un clasificador «juez», que comprueba si el dígito reconstruido se sigue reconociendo.

## Archivos

- `entrega_final_no_comentarios.ipynb`: cuaderno final con el código y los resultados.
- `entrega_final_explicaciones.ipynb`: versión anterior, con más explicaciones.

## Ejecución

Está pensado para Google Colab con GPU. Los modelos se cargan de `modelos/` en Drive si existen; si no, se entrenan desde cero (más o menos 1 h).