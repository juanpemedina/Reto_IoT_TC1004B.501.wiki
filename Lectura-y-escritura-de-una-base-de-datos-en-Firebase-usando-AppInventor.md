# Contenido
* [¿Qué es AppInventor?](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/wiki/Lectura-y-escritura-de-una-base-de-datos-en-Firebase-usando-AppInventor#qu%C3%A9-es-appinventor)
* [Creación de de la app](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/wiki/Lectura-y-escritura-de-una-base-de-datos-en-Firebase-usando-AppInventor#creaci%C3%B3n-de-de-la-app)
* [Configuración de la base de datos de la app](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/wiki/Lectura-y-escritura-de-una-base-de-datos-en-Firebase-usando-AppInventor#configuraci%C3%B3n-de-la-base-de-datos-de-la-app)
* [Configuración de los Blocks para el funcionamiento de la App](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/wiki/Lectura-y-escritura-de-una-base-de-datos-en-Firebase-usando-AppInventor#configuraci%C3%B3n-de-los-blocks-para-el-funcionamiento-de-la-app)

## ¿Qué es AppInventor?
App inventor es un entorno de programación que permite crear aplicaciones móviles de forma muy sencilla y que sean totalmente funcionales para smartphones y tablets de dispositivos Android o iOS. App Inventor se ha creado como un software de programación profundamente visual e intuitivo

## ¿Cómo se configuró la aplicación de teléfono con AppInventor?
### Creación de de la app

Ya estando en la página principal de AppInventor selecionamos el botón de "Create Apps!" para poder comenzar a configurar nuestra primera aplicación como se observa a continuación. 
![image](https://user-images.githubusercontent.com/64823850/202485882-e2ca17b2-1d88-4d9f-a505-38272b80edad.png)

Debemos de aceptar los términos y servicios para que luego se despliegue la imagen que se observa a continuación. A partir de esta página selecionamos el botón de "Start new proyect" para poder comenzar a diseñar nuestra aplicación. 
![image](https://user-images.githubusercontent.com/64823850/202487485-d01d7418-f9a7-4446-9419-67ff5e210172.png)

Se nos pide asignarle un nombre al proyecto para poder guardarlo y comenzar a trabajar.
![image](https://user-images.githubusercontent.com/64823850/202488235-c7ba96cb-ff1b-4064-bdb0-b41d72c3fcb0.png)

Se te va a abrir esta pestaña y vamos a configurar la app de la siguiente manera utilizando los componentes "button", "label", "textBox", y "FirebaseDB":
![image](https://user-images.githubusercontent.com/64823850/202488801-ca923017-38a7-4c7b-bd78-67d8e1c93a24.png)
* El componente "button" se va a usar para enviar la información a la base de datos
* El componente "label" se va a usar para identificar que se esta leyendo de la base de datos (texto que no va a cambiar).
* El componente "textBox" se va a usar para poder leer la información de la base de datos
* El componente "FireBaseDB" se va a usar para ingresar la información a la base de datos que serían la "FirebaseToken" y "FirebaseURL")

### Configuración de la base de datos de la app
![image](https://user-images.githubusercontent.com/64823850/203875052-4903c240-d89c-4422-8344-512dcb86133f.png)

En el apartado Components debemos de deslizar hasta el final para acceder a FirenaseDB1. Para que se despliegue la página de properties donde en FireBaseToken vamos a añadir el apiKey de nuestra base de datos, en Firebase URL el databaseURL de la base datos, y en projectBucket test que va a ser donde se van a encontrar los diferentes valores de la base de datos.

### Configuración de los Blocks para el funcionamiento de la App
Para **leer** datos a la base de datos usamos el block "when.DataChanged - do" que se encuentra en el apartado de FirebaseDB1, que se encarga de revisar el tag en la base de datos y de cambiar el valor.

![image](https://user-images.githubusercontent.com/64823850/204187282-4c108a90-e88b-4d4b-bfcd-09a65dcba74a.png)

![image](https://user-images.githubusercontent.com/64823850/203875112-f63e42df-5ebe-40cb-ab8d-bff7fae41dac.png)

Para **enviar** datos a la base de datos usamos el block "when.Click - do" que se encuentra en el apartado del botón, que se encarga de enviar 2 valores a la base de datos que serian "usuario" y "digito".

![image](https://user-images.githubusercontent.com/64823850/204187245-56721593-0d08-426e-8282-6f43be8c0fcf.png)

![image](https://user-images.githubusercontent.com/64823850/204184210-1a6e120b-06cf-4f83-8f73-cb558eb6bc5f.png)






