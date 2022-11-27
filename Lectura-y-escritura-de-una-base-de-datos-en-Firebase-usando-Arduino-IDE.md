# Contenido
* [ESP 32](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/wiki/Lectura-y-escritura-de-una-base-de-datos-en-Firebase-usando-Arduino-IDE#esp32)
* [Conectar ESP32 al internet](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/wiki/Lectura-y-escritura-de-una-base-de-datos-en-Firebase-usando-Arduino-IDE#conectar-esp32-al-internet)
* [Asignar nuestra base de datos en Firebase](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/wiki/Lectura-y-escritura-de-una-base-de-datos-en-Firebase-usando-Arduino-IDE#asignar-nuestra-base-de-datos-en-firebase)
* [Enviar información a Firebase](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/wiki/Lectura-y-escritura-de-una-base-de-datos-en-Firebase-usando-Arduino-IDE#enviar-informaci%C3%B3n-a-firebase)
* [Subir datos de los Sensores en Firebase](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/wiki/Lectura-y-escritura-de-una-base-de-datos-en-Firebase-usando-Arduino-IDE#subir-informaci%C3%B3n-de-los-sensores-a-firebase)
* [Leer datos de Firebase para enviarlos al Display de 7 Segmentos](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/wiki/Lectura-y-escritura-de-una-base-de-datos-en-Firebase-usando-Arduino-IDE#leer-datos-de-firebase-para-enviarlos-al-display-de-7-segmentos)

## ESP32
Para comenzar necesitamos una placa ESP32, esta placa es capaz de conectarse al internet y mandar información a traves de la red. 

![image](https://user-images.githubusercontent.com/88738102/203906281-49532412-20fa-45e9-a85f-5545cdd4e197.png)

En nuestro arduino IDE tenemos que instalar 2 librerias importantes para poder usar el ESP con firebase. Estas se llaman EspMQTTClient y Firebase Arduino Client Library for ESP8266 and ESP32

<img width="912" alt="image" src="https://user-images.githubusercontent.com/88738102/203906302-8fa8d2e6-7a27-44fc-9470-d2154f0292e7.png">

Es importante tambien asegurarnos que tengamos el modelo correcto de ESP32 en el apartado de placas, como se ve en la foto. 

<img width="854" alt="image" src="https://user-images.githubusercontent.com/88738102/203906316-1a8aee5e-9839-4ec4-adbc-559d307d2e59.png">

Si ya tenemos conectado por usb a nuestra computadora el ESP32, podemos seguir con los siguientes pasos.

## Conectar ESP32 al internet

En nuestro codigo, despues de haber importado las librerias necesarias

<img width="236" alt="image" src="https://user-images.githubusercontent.com/88738102/203906347-00bd9204-f98b-4b39-a423-8d3c1dd0189d.png">

Podemos conectarnos a internet definiendo estos parametros

<img width="284" alt="image" src="https://user-images.githubusercontent.com/88738102/203906377-ea700464-a1c4-4317-8fb7-f09544f94515.png">

Donde ssid es el nombre de nuestra red. Identity es el usuario que se requiere para entrar a la red y password la contraseña. En el caso de redes privadas como las del Tec de Monterrey, tienen que ponerse estos parametros para que el ESP32 pueda ingresar a la red. 
Con el siguiente codigo en el setup() vamos a poder utilizando las librerias de WPA2 ingresar a la red que definimos

<img width="614" alt="image" src="https://user-images.githubusercontent.com/88738102/203906407-03f631f3-2c12-4f86-9ef2-2adf133b093a.png">

## Asignar nuestra base de datos en Firebase

Para comenzar tenemos que definir cual es la clave API y el URL de nuestra database

<img width="699" alt="image" src="https://user-images.githubusercontent.com/88738102/203906443-d59bb5cf-c806-4682-9581-eb698b87875c.png">

Utilizando la libreria Firebase_ESP_Client vamos a poder configurar la clave API y el URL que definimos

<img width="569" alt="image" src="https://user-images.githubusercontent.com/88738102/203906462-2efeb40e-09bb-4f94-bc74-45a9334fa338.png">


## Enviar información a Firebase
Para enviar en la database se tiene definir el nombre de lo que vamos a mandar y a donde lo vamos a mandar. En el ejemplo a continuacion mandaremos a el firebase un numero flotante aleatorio.

<img width="522" alt="image" src="https://user-images.githubusercontent.com/88738102/203907158-af8a5982-41c2-47bc-b15d-9037a9f7b230.png">

En esta imagen podemos ver como se mandan los datos a el firebase, tenemos que definir a que seccion de la base de datos en tiempo real se va a mandar. En este caso esa seccion se llama test. A su vez tenemos que darle nombre el dato, que vendria siendo float. Por ultimo en color verde es lo que vamos a mandar en si, en este caso es un numero aleatorio entre 0 y 100, pero podria ser cualquier tipo de variable. 

## Subir datos de los Sensores a Firebase
Con el ejemplo mostrado anteriormente ahora se implementa el uso de los sensores conectados al ESP32 para poder obtener datos de las 5 variables fisicas Temperatura, Humedad, Luz, Presencia y Distancia y subirlos a la Base de Datos en Firebase.

### Sensor de Temperatura y Humedad relativa (DHT11)
![DHT11](https://user-images.githubusercontent.com/118299453/204112579-e2653cd1-e6d7-4e66-a9d3-71f27ffadc96.jpg)

Primero se coloca en el codigo los Pin con el que el Sensor DHT11 se conecta al ESP32
![DHT11-Conexion](https://user-images.githubusercontent.com/118299453/204157951-8409a5a6-ed09-44b5-b0b3-da4cf9add88a.png)

Para luego inicializar la funcion del Sensor
![DHT11-Iniciar](https://user-images.githubusercontent.com/118299453/204158030-466ffdb3-0405-40bb-beea-73c9ade52cbf.png)

E iniciarlo dentro del Setup

![DHT11-IniciarLOOP](https://user-images.githubusercontent.com/118299453/204158066-b0c5eb7b-7d71-497b-9135-4838455b7386.png)

Para finalmente subir los datos obtenidos por el sensor en la Base de Datos
![DHT11-Datos](https://user-images.githubusercontent.com/118299453/204158177-e576b70a-96c2-4624-91ab-39e5eda35b4b.png)
![DHT11-Subir](https://user-images.githubusercontent.com/118299453/204158182-aacb7e21-d3be-4598-af2c-c54647ae3474.png)

### Sensor de Luz
![Sensor de Luz](https://user-images.githubusercontent.com/118299453/204112607-1394aad5-f61b-45c6-83ff-f83aa7719bfb.jpg)

Igual que antes, se colocan los Pin correspondientes conectados al ESP32

![Luz-Conexion](https://user-images.githubusercontent.com/118299453/204158400-a10d4c93-66ab-4ceb-a1ba-661f619e5a9a.png)

Dentro del Ciclo para subir datos, se lee la luz por el sensor

![Luz-Datos](https://user-images.githubusercontent.com/118299453/204158444-0a2979ca-e151-42b2-80ad-0a3ee7b7c8c3.png)

Y por ultimo se sube a la Base de Datos

![Luz-Subir](https://user-images.githubusercontent.com/118299453/204158452-ea5cd846-fd67-4b24-9faf-bdcab9c8bf48.png)

### Sensor de movimiento (PIR)
![sensor-de-movimiento-pir](https://user-images.githubusercontent.com/118299453/204112656-f25f59ab-1a83-4b74-9ed3-7a8da544e85e.jpg)

Primero se establecen las conexiones 
![Presencia-Conexion](https://user-images.githubusercontent.com/118299453/204158602-a9344f0a-b443-44ec-b8b1-6d67665169cd.png)

Para luego iniciar el Sensor en Setup
![Presencia-Iniciar](https://user-images.githubusercontent.com/118299453/204158621-6ada856e-2f18-472a-a55d-6de322517eb4.png)

Leer los datos de la Presencia
![Presencia-Datos](https://user-images.githubusercontent.com/118299453/204158650-cf5ea745-c15d-4b3b-914c-ae786cc76be1.png)

Y subirlos a la Firebase
![Presencia-Sibur](https://user-images.githubusercontent.com/118299453/204158655-23b3f871-759c-4d3f-a421-f76067cbac33.png)

### Sensor de Distancia Ultrasonico (HC-SR04)
![sensor-ultrasonico-de-distancia-ping](https://user-images.githubusercontent.com/118299453/204112685-53eee273-4202-4021-911a-499519213c0f.jpg)

Se indican los Pin conectados al ESP32
![Distancia-Conexion](https://user-images.githubusercontent.com/118299453/204158857-20ef0f8b-d2cc-4470-b396-b0c184cecaf5.png)

Se inicializa el sensor en el Setup 
![Distancia-Iniciar](https://user-images.githubusercontent.com/118299453/204158862-bc625984-03f8-4297-98bc-1d237d3e3164.png)

Se leen los datos 
![Distancia-Datos](https://user-images.githubusercontent.com/118299453/204158865-99d4b612-670a-4ac4-b240-6a75ff0e413b.png)

Y por ultimo se suben a la Base de Datos
![Distancia-Subir](https://user-images.githubusercontent.com/118299453/204158871-78e2039c-6043-417b-abab-2a96789e129c.png)

## Leer datos de Firebase para enviarlos al Display de 7 Segmentos
Para poder llevar a cabo esta tarea, antes de leer el dato pertinente, se debe establecer la conexion entre el ESP32 y el Display. Por eso, en el codigo se encuentra la conexion de los Pines del ESP32 y el display ademas de la configuracion de las conexiones para mostrar el numero en el Display.
![Display-Conexiones](https://user-images.githubusercontent.com/118299453/204159152-8d691fba-ac83-4f21-b3d7-30502d9c2f91.png)

Posteriormente se inicia el en Setup al Display

![Display-Setup](https://user-images.githubusercontent.com/118299453/204159181-73a7a632-c6f8-4f2c-ad34-1e52b052c340.png)

Ahora, para poder interactuar con el Display, el reto solicita que se lea el valor de aquel elemento Digito hallado en la Base de Datos, para luego enviar este Digito al Display.
![Display-Lectura](https://user-images.githubusercontent.com/118299453/204159231-a7d4f323-5012-422b-8c91-090824308973.png)

Teniendo este valor en el codigo, lo colocamos dentro de la funcion del Display la cual, tomando en cuenta el numero recibido, escribira en el Display de 7 Segmentos dicho numero, si es mayor a 9, solo escribe una raya en medio.
![Distancia-FuncA](https://user-images.githubusercontent.com/118299453/204159300-9beb4b22-1ad4-4ea1-89d0-e6f14f97febc.png)
![Distancia-FuncB](https://user-images.githubusercontent.com/118299453/204159302-eef94c2c-f069-466f-b7e5-8ea896b46980.png)
