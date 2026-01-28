## Sensor de color
Para usar el sensor de color para detectar colores en el suelo lo debemos situar lo más cerca que podamos y luego subirlo una posición respecto a los encajes de las piezas technic.
Si queremos detectar colores en un tablero de juego, casi siempre lo mejor es por luz reflejada. Para ello medimos la que refleja el color deseado para las condiciones de luz que tenemos y luego configuramos el valor para esa medida.  

Tenemos que tener en cuenta que nosotros percibimos los colores de forma diferente según la luz ambiental.   


<img width="863" height="727" alt="8-reflejo luz negro" src="https://github.com/user-attachments/assets/12b5c8ae-e989-4407-987e-fafe0b5a3d8b" />

En este caso en las mediciones del hub, cuando seleccionamos el reflejo del puerto del sensor observamos que para el negro refleja un 35% de luz.  

<img width="545" height="428" alt="9- Sensor de color meow" src="https://github.com/user-attachments/assets/b8b304b1-81ff-4e10-805f-d760371366b7" /
En este ejemplo puedes ver un programa un poco más avanzado para la detección de colores:  

<img width="385" height="853" alt="8- colores" src="https://github.com/user-attachments/assets/f1b2929b-77f3-47a8-9201-394c51c34752" />  

En este programa detectamos los colers respecto a la contidad de azul que tienen, debido a que si usamos la luz reflejada el cambio de valores es más brusco. Por supuesto, tenemos que hacer una calibración para determinar en función de la luz que tenemos saber cuanto azul tiene cada color.

