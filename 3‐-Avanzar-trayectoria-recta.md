## Conectando el hub
Primeramente pulsamos el botón de encendido si este está en verde tenemos el hub actualizado, en caso contrario debemos actualizar el firmware siguiendo las instrucciones del programa.  
Una vez conectado, en caso de que no lo detecte a la primera podemos pulsar el botón de bluetooth para que lo busque una vez más, pulsamos en el botón de la conexión del hub y abrimos la configuración de puertos y de sensores. Podemos asegurarnos que tenemos los motores conectados al puerto deseado.  
  
<img width="500" height="480" alt="ValoresHub" src="https://github.com/user-attachments/assets/30d55021-b035-4d34-b628-5e4efdc7451f" />  


## Trayectoria rectilínea
Para realizar movimientos con el robot son muy importantes las ruedas, unas ruedas con mucho agarre (generalmente anchas) describen recorridos rectos con más fiabilidad. También el tipo de superficie, si la lona es muy resbaladiza los movimientos pierden fiabilidad. En la FLL el tablero de la edición pasada era muy resbaladizo era como patinar en una pista de hielo.  
Vamos a poner un ejemplo en el que mostramos diferentes modos de realizar un desplazamiento recto, por tiempo y por rotaciones.En el control de programa por tiempo usamos un "wait", esta estructura la podemos considerar de control de programa.  

<img width="350" height="320" alt="1-avanzar" src="https://github.com/user-attachments/assets/cc6229cb-d2bb-45a5-945e-7aeb8210af6c" />

Ahora añadimos alguno de los bloques de más movimiento, es interesante la aceleración de los motores para que controlar el arranque.  

<img width="350" height="400" alt="1b-avanzar" src="https://github.com/user-attachments/assets/667aa98c-f4ab-414d-8cef-25ea64eca7c3" />


En este programa el robot avanza una rotación al 50%. Las ruedas de nuestro robot son de 57mm de diámetro, por lo que el avance de una rotación son 179mm. Podemos proponer a los alumnos diferentes cálculos con el perímetro de una circunferencia, ya que en una rotación la distancia recorrida coincide con el perímetro.   
<img width="444" height="250" alt="1-avanzar" src="https://github.com/user-attachments/assets/66507855-ba51-4808-a2d1-821546bda7b4" />   

Los programa se pueden descargar en el número de programa que seleccionemos, así vamos creando un menú con los diferentes programas.  
