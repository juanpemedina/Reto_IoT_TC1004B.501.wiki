# Contenido
* [Descripción General](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/wiki/Lectura-de-datos-de-sensores-usando-los-perif%C3%A9ricos-de-un-ESP32-(Conexiones)#descripci%C3%B3n-general)
* [Sensores utilizados y Display](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/wiki/Lectura-de-datos-de-sensores-usando-los-perif%C3%A9ricos-de-un-ESP32-(Conexiones)#sensores-utilizados-y-display)
* [Conexiones Realizadas](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/wiki/Lectura-de-datos-de-sensores-usando-los-perif%C3%A9ricos-de-un-ESP32-(Conexiones)#conexiones-realizadas)

## Descripción General
Para que la mayor parte del codigo de Arduino funcione, se debe conectar al ESP32 a los diferentes sensores y al display de 7 segmentos. Gracias al uso de un Protoboard, Resistencias y Cables Hembra, Macho y Macho-Hembra, se pudieron realizar estas conexiones

## Sensores utilizados y Display 
### Sensor de Temperatura y Humedad relativa (DHT11)
![DHT11](https://user-images.githubusercontent.com/118299453/204112579-e2653cd1-e6d7-4e66-a9d3-71f27ffadc96.jpg)

En el Codigo la Conexion es:

![DHT11-Conexion](https://user-images.githubusercontent.com/118299453/204159396-14ae74c4-43c8-4f4c-b156-357c3b7a3835.png)

### Sensor de Luz
![Sensor de Luz](https://user-images.githubusercontent.com/118299453/204112607-1394aad5-f61b-45c6-83ff-f83aa7719bfb.jpg)

En el Codigo la Conexion es:

![Luz-Conexion](https://user-images.githubusercontent.com/118299453/204159405-b479be64-6326-48f6-96cc-0f9c26c16a6a.png)

### Sensor de movimiento (PIR)
![sensor-de-movimiento-pir](https://user-images.githubusercontent.com/118299453/204112656-f25f59ab-1a83-4b74-9ed3-7a8da544e85e.jpg)

En el Codigo la Conexion es:

![Presencia-Conexion](https://user-images.githubusercontent.com/118299453/204159415-1e4eda3a-8323-44b5-9fda-421624757e59.png)

### Sensor de Distancia Ultrasonico (HC-SR04)
![sensor-ultrasonico-de-distancia-ping](https://user-images.githubusercontent.com/118299453/204112685-53eee273-4202-4021-911a-499519213c0f.jpg)

En el Codigo la Conexion es:

![Distancia-Conexion](https://user-images.githubusercontent.com/118299453/204159426-a9ee5a21-8757-47e4-bfaa-48daf3b6b8e2.png)

### Display de 7 Segmentos
![display-7-segmentos-azul-anodo-comun](https://user-images.githubusercontent.com/118299453/204112952-d57b8a1e-adfe-40b9-b7fe-53352ebd8ea6.jpg)

En el Codigo la Conexion es:

![Display-Conexiones](https://user-images.githubusercontent.com/118299453/204159439-b84e3cf7-d12e-4c6b-9109-16da12bcbbef.png)

## Conexiones realizadas
Con las Conexiones a los Pin establecidas anteriormente para mandar y recibir datos, y conexiones hacia el Voltaje para que los sensores, display y ESP32 funcionen correctamente se tienen las siguientes conexiones

![ConexionesD](https://user-images.githubusercontent.com/118299453/204113068-0127a24c-f9c3-4c53-9f4c-faee3d0c3964.jpeg)

![ConexionesE](https://user-images.githubusercontent.com/118299453/204113070-9d6dff91-3422-430f-9a29-501d50c020d0.jpeg)

![ConexionesF](https://user-images.githubusercontent.com/118299453/204113071-20cddce1-04f1-4ffb-b2d1-48ff3e05fac3.jpeg)

![ConexionesG](https://user-images.githubusercontent.com/118299453/204113072-c42479d9-0bf3-4721-89e4-a483d1c0ff64.jpeg)

![ConexionesA](https://user-images.githubusercontent.com/118299453/204113074-d110ad6f-a4e9-48b6-8fab-1f72c7d72843.jpeg)

![ConexionesB](https://user-images.githubusercontent.com/118299453/204113075-34d9d9b8-a0ab-454f-9b06-0338ee1a1808.jpeg)

![ConexionesC](https://user-images.githubusercontent.com/118299453/204113076-344ad138-f78e-4252-949b-a3e940c5ab43.jpeg)

Todas estas, permiten el adecuado funcionamiento de nuestro codigo, y del reto en si.
