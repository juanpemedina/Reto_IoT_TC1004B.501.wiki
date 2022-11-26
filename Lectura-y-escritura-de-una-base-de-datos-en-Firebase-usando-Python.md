# Contenidos
* [Acerca de Python y las librerias utilizadas](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/wiki/Lectura-y-escritura-de-una-base-de-datos-en-Firebase-usando-Python#acerca-de-python-y-las-librerias-utilizadas)
* [Lectura de Base de Datos usando Firebase](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/wiki/Lectura-y-escritura-de-una-base-de-datos-en-Firebase-usando-Python#lectura-de-base-de-datos-usando-python) 
## Acerca de Python y las librerias utilizadas
### Python
Python es un lenguaje de programación gratuito muy utilizado en distintas areas como: aplicaciones web, desarrollo de software, ciencia de datos y el machine learning (ML). Python es eficiente y fácil de aprender, además de que se puede ejecutar en muchas plataformas diferentes.
### Libreria Pyrebase
Un contenedor de python simple para el uso del [Firebase API](https://firebase.google.com/) con el cual se puede acceder y manipular a una base de datos en Firebase.

Se instala unicamente escribiendo en la consola:
`pip install pyrebase`

## Lectura  y Escritura de Base de Datos usando Python 
Para poder realizar la lectura de la Base de Datos de Firebase con Python, en primer lugar se recurre al uso de la libreria Pyrebase anteriormente mencionada, mediante el metodo mostrado.
De esta manera se puede hacer uso del [codigo](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/blob/main/reto.py) mostrado a continuacion:

En el cual tras importarse la Libreria Pyrebase, se configura el acceso a la Firebase del Reto con una funcion Config la cual es inicializada para poder acceder a la Base de Datos, para luego concentrarse en leer los datos de la Base de Datos que se encuentren en la llave "test" para despues implementar un ciclo iterativo que recorre e imprime todos los elementos de "test".

Asimismo, se encuentra un metodo que utilza condiciones "if" para actualizar la base de datos si se encuentra que el valor del elemento "digito" de la base de datos es mayor a 9, y actualiza el campo de "usuario" en respuesta con el texto "elemento mayor a 9".

![Reto_1](https://user-images.githubusercontent.com/118299453/203451633-54d1d20d-b8d5-4ab5-abde-f8f3c2b4ec66.png)
![Reto_2](https://user-images.githubusercontent.com/118299453/203451650-a694fc5c-4927-4eeb-92af-f987cab88f6a.png)

Como se comenta en el codigo, lo unico que se realiza en este es la llamada a la libreria Pyrebase con la cual se configura el acceso a la Firebase a utilizar para posteriormente leer y actualizar los datos que contiene