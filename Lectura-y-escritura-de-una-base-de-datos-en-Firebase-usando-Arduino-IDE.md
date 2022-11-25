# Contenido
* ESP32
* Conectar ESP32 al internet
* Asignar nuestra base de datos en Firebase
* Enviar información a Firebase

## ESP32
Para comenzar necesitamos una placa ESP32, esta placa es capaz de conectarse al internet y mandar información a traves de la red. 

//Imagen del esp

En nuestro arduino IDE tenemos que instalar 2 librerias importantes para poder usar el ESP con firebase. Estas se llaman EspMQTTClient y Firebase Arduino Client Library for ESP8266 and ESP32

//Imagen de las librerias

Es importante tambien asegurarnos que tengamos el modelo correcto de ESP32 en el apartado de placas, como se ve en la foto. 

//Imagen de board

Si ya tenemos conectado por usb a nuestra computadora el ESP32, podemos seguir con los siguientes pasos.

## Conectar ESP32 al internet

En nuestro codigo, despues de haber importado las librerias necesarias

//foto de librerias

Podemos conectarnos a internet definiendo estos parametros

//Foto de contraseña 

Donde ssid es el nombre de nuestra red. Identity es el usuario que se requiere para entrar a la red y password la contraseña. En el caso de redes privadas como las del Tec de Monterrey, tienen que ponerse estos parametros para que el ESP32 pueda ingresar a la red. 
Con el siguiente codigo en el setup() vamos a poder utilizando las librerias de WPA2 ingresar a la red que definimos

//Foto de codigo de red

## Asignar nuestra base de datos en Firebase

Para comenzar tenemos que definir cual es la clave API y el URL de nuestra database

//foto define database url

Utilizando la libreria Firebase_ESP_Client vamos a poder configurar la clave API y el URL que definimos

//foto conectar firebase 

##Enviar información a Firebase
