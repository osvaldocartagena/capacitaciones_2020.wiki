La capacitación de esta semana estuvo enfocada a la estimación de la distancia entre el duckiebot y los patos que lo rodean. El desafío de la semana fue programar un script que detecte cuando el duckiebot está muy cercano al pato y en este caso impedir que el bot choque al pato.  

Para estimar la distancia entre el duckiebot y el pato se realizo una aproximación por triángulos semejantes, luego para cada distancia se compara con el valor permitido, y en caso de ser menor a nuestra distancia permitida el duckiebot no podrá moverse. Para poder estimar la distancia es necesario saber el tamaño real del pato, el foco de la cámara y la altura observada, esta ultima corresponde al parámetro h de la detección del pato realizada con cv2.

La ecuación para estimar la distancia entre el pato y el bot fue vista en clases y fue esencial para el desarrollo de este desafío, es difícil estimar la distancia utilizando una imagen 2d.

Los mas complejo fue encontrar el valor constante f, dado que en mis estimaciones no era realmente constante y variaba según que tan lejos estaba del pato, termine utilizando la constante f que se comportaba mejor a distancias pequeñas, puesto que queremos estimar cuando el duckiebot va a colisionar.

Del desafío aprendi una aplicación de detectar y enmarcar a los patos(esto ultimo aprendido en la capacitación anterior) y otro aprendizaje  no menos importante es que es posible printear datos en la consola de lo que ocurre dentro del simulador.