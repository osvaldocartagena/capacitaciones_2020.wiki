En la capacitación 3 vimos que era una imagen, espacios de colores y procesamiento básico de imágenes, como el uso y creación de masks, función erode y dilate, etc. El desafío de la semana fue la confección de un programa que detecte patos dentro de simulador y que cree un rectángulo alrededor del pato para señalarlo. 

Para realizar el desafío utilice el template que se nos entrego. En este se incluía una estructura/bosquejo de como debía ser el código. En esencia para detectar al pato hay que tomar toda la imagen y fijarse en el color de cada pixel, si el color del pixel es amarillo pato entonces hay un pato en esta posición, y en una nueva matriz nueva llamada mask habrá un 1 en esta posición. Si el pixel no es color pato entonces en la matriz mask habrá un 0. Luego a esta matriz se puede procesar para obtener un resultado utilizando las funciones erode, dilate, etc. Por ultimo la librería cv2 detecta los _blobs_ en mask y retorna una lista con todos los contornos. Ya finalmente si el contorno es lo suficientemente grande es dibujado. 

Los conceptos vistos en clases fueron de ayuda, pero lo que fue mas me útil para mi fue el _collab_ con ejemplos del uso de cv2 y además los links dentro del template que llevaban a documentación del uso de dv2. 

Los mas difícil del desafío fue encontrar el color del pato en el espectro HSV, si no logro determinar bien el color del pato el programa no funcionaria, por lo cual termine utilizando la imagen en el espectro RGB, porque el simulador me da la facilidad de que al posar el cursor sobre cualquier pixel de la imagen me entrega su composición RGB y al hacer esto sobre el pato determino su color con facilidad.

El principal aprendizaje del desafío de esta semana fue el uso de la librería cv2.

