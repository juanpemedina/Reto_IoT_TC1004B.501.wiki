# Contenido
* [¿Qué es Firebase?](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/wiki/Creaci%C3%B3n-de-una-base-de-datos-en-Firebase#qu%C3%A9-es-firebase)
* [¿Cómo se configuró la base de datos con Firebase?](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/wiki/Creaci%C3%B3n-de-una-base-de-datos-en-Firebase#c%C3%B3mo-se-configur%C3%B3-la-base-de-datos-con-firebase)
* [Llaves para el acceso a la base de datos](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/wiki/Creaci%C3%B3n-de-una-base-de-datos-en-Firebase#llaves-para-el-acceso-a-la-base-de-datos)

## ¿Qué es Firebase?
Firebase es una plataforma digital diseñada por Google para facilitar el desarrollo de aplicaciones web y móviles de manera rápida y eficiente, con el objetivo de mejorar el rendimiento mediante la implementación de las diferentes herramientas que harán a la aplicación mucho más manejable, segura y fácil de utilizar para los usuarios.

## ¿Cómo se configuró la base de datos con Firebase?
### Creacion de proyecto de Firebase y aplicación (Web).
Ya estando en la página principal de Firebase selecionamos el botón de consola como se puede observar a continuación para poder crear nuestro proyecto.

![image](https://user-images.githubusercontent.com/64823850/202095938-62e26b7f-7e1c-4aa0-87f1-d773fe5864da.png)

Luego se nos debe de presentar está página y le selecionamos el botón agregar proyecto, donde nos van a solicitar el nombre del proyecto, habilitar el Google Analytics para este proyecto, y por último configurar el Google Analytics.

![image](https://user-images.githubusercontent.com/64823850/202096863-a0b6180d-4317-4357-85ef-43fe278199d4.png)

Ya con nuestro proyecto creado se nos va a presentar la siguiente página y vamos a selecionar agregar app, para que se nos despliegue un menu donde vamos a selecionar Web. Registamos nuestra app asignandole un nombre y confirmando la información que se nos es consultada.

![image](https://user-images.githubusercontent.com/64823850/202098160-db40cff5-da39-4266-bfcb-e859308f3053.png)
![image](https://user-images.githubusercontent.com/64823850/202098297-5f27f0fb-a8b8-4c83-8ceb-dbe0c30d63ef.png)
A partir de esta fase podemos comenzar a trabajar con nuestra base de datos.

### Configuramos nuestra base de datos
Accedemos a la pestaña que indica todos los productos y accedemos a la pestaña Realtime Database
![image](https://user-images.githubusercontent.com/64823850/202099957-5b0094f8-bddd-406f-8cbd-69cd4d72d59b.png)

En la pesataña Realtime Database le tocamos al botón "Crear una base de datos" e ingresamos la ubicación en Estados Unidos y lo configuramos en modo de prueba.

![image](https://user-images.githubusercontent.com/64823850/202099776-7bf80e3b-d986-4563-b855-5f7994a2b082.png)

Ya creada y configurada nuestra base de datos debemos de acceder al apartado de Reglas para configurarlo. Se debe de acceder la siguiente información con el fin de habilitar la escritura y lectura de la base de datos.

![image](https://user-images.githubusercontent.com/64823850/202101344-917eb20d-6c36-470c-94d7-b1c924532913.png)

### Authentication (Autenticación)
Para poder darle de alta a los usuarios debemos de configurar el Sign-In method que se encuentra en el apartado de authentication que se encuentra en el apartado de compilación.
![image](https://user-images.githubusercontent.com/64823850/202255254-40c9ca56-5807-43cf-8c43-4b10d2049e0c.png)
Utilizando un script de Python podemos configurar un proveedor anónimo y desde Fyrebase podemos ingresar nuestro proveedor nativo.
![image](https://user-images.githubusercontent.com/64823850/202255691-402c2a51-d8e0-4c60-b347-407cb18c4925.png)
Este debería de ser el resultado final. 

## Llaves para el acceso a la base de datos
*  apiKey: "AIzaSyAzXLpt54jZP6Q3yUQoEYq2A-v_0vDQix8",

*   authDomain: "si-quieres-te-la-saco.firebaseapp.com",

*   databaseURL: "https://si-quieres-te-la-saco-default-rtdb.firebaseio.com",

*   projectId: "si-quieres-te-la-saco",

*   storageBucket: "si-quieres-te-la-saco.appspot.com",

*   messagingSenderId: "1095716845856",

*   appId: "1:1095716845856:web:8cb684d054ee5c2ddd3f45",

*   measurementId: "G-MSZ11G7GG9"


