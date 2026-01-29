Siempre debemos tener en consideración que la estructura del robot condiciona los giros de este, por lo general, cuando hay mucha separación del punto de apoyo a las ruedas empeoramos los giros, pero los desplazamientos rectilíneos son más fiables, esto suele cumplirse también al contrario.
Cuando configuramos las rotaciones en Spike podemos fijar sentido y valor de giro así como la potencia de giro. Al especificar el valor del giro fijamos la amplitud del arco recorrido, siendo mayor el radio del arco para un valor pequeño, mientras que para un valor de 100 giraría en la misma posición.  
<img width="471" height="275" alt="2-rotación" src="https://github.com/user-attachments/assets/f7ff7c0d-b5a6-4a77-8c84-080e6e158f12" />   
En nuestro ejemplo la distancia entre ruedas es 100mm por lo que recorrería una distancia de 314,16mm, para una rotación completa en el sitio (con una arco completamente cerrado), para conseguir esta rotación necesitamos unos 627 grados de rueda para que el robot gire 365 grados de posición.  
Ahora vamos a comparar el control de giros por rotaciones y por girosensor, para ello usamos una nueva estructrua de control, el "wait", esperar hasta que se de una condición y continuar con el flujo de programa.  

<img width="529" height="435" alt="4-giro_gyro" src="https://github.com/user-attachments/assets/f41fb5dd-c93f-486b-a9e0-7dd38c4f9392" />  

Por otra parte Spike nos permite crear funciones, en este ejemplo tenemos una que nos permite configurar diferentes giros usando el girosensor. Puede ser muy útil si calibramos los giros en un primer lugar y luego solamente tenemos que introducir el valor.  


<img width="1104" height="609" alt="5-giro-func" src="https://github.com/user-attachments/assets/7c283952-085c-4313-b579-6d4de9c8ea65" />  



Si queremos ganar en fiabilidad podemos especificar como esta colocado nuestro hub en el robot. Para acceder a este bloque tenemos que tener habilitado más sensores.  
Debemos tener en consideración que la orientación del hub en nuestro robot condiciona mucho los giros.  


<img width="480" height="270" alt="9-establecer orientacion" src="https://github.com/user-attachments/assets/01d0e0a7-2ad5-4c10-a101-3e2542d45975" />
