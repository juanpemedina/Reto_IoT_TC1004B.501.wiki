# Contenidos
* [Acerca de Python y las librerias utilizadas](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/wiki/Lectura-y-escritura-de-una-base-de-datos-en-Firebase-usando-Python#acerca-de-python-y-las-librerias-utilizadas)
* [Lectura de Base de Datos usando Firebase](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/wiki/Lectura-y-escritura-de-una-base-de-datos-en-Firebase-usando-Python#lectura-de-base-de-datos-usando-python) 
* [Escritura de Base de Datos usando Firebase](https://github.com/juanpemedina/Reto_IoT_TC1004B.501/wiki/Lectura-y-escritura-de-una-base-de-datos-en-Firebase-usando-Python#escritura-de-base-de-datos-usando-python)
## Acerca de Python y las librerias utilizadas
### Python
Python es un lenguaje de programación gratuito muy utilizado en distintas areas como: aplicaciones web, desarrollo de software, ciencia de datos y el machine learning (ML). Python es eficiente y fácil de aprender, además de que se puede ejecutar en muchas plataformas diferentes.
### Libreria Pyrebase
Un contenedor de python simple para el uso del [Firebase API](https://firebase.google.com/) con el cual se puede acceder y manipular a una base de datos en Firebase.

Se instala unicamente escribiendo en la consola:
pip install pyrebase

## Lectura de Base de Datos usando Python 
Para poder realizar la lectura de la Base de Datos de Firebase con Python, en primer lugar se recurre al uso de la libreria Pyrebase anteriormente mencionada, mediante el metodo mostrado. Posteriormente, se utiliza el siguiente codigo...

'''
Python Firebase Course for
Beginners
https://codeloop.org/python-firebase-course-for-beginners/
Equipo 10 - IoT
Programa Python para solucion del Reto
'''
import pyrebase # Importando la libreria Pyrebase

config = { # Configurando la Firebase del Reto
  "apiKey": "AIzaSyAzXLpt54jZP6Q3yUQoEYq2A-v_0vDQix8",
  "authDomain": "si-quieres-te-la-saco.firebaseapp.com",
  "databaseURL": "https://si-quieres-te-la-saco-default-rtdb.firebaseio.com",
  "projectId": "si-quieres-te-la-saco",
  "storageBucket": "si-quieres-te-la-saco.appspot.com",
  "messagingSenderId": "1095716845856",
  "appId": "1:1095716845856:web:8cb684d054ee5c2ddd3f45",
  "measurementId": "G-MSZ11G7GG9"
}

firebase = pyrebase.initialize_app(config) # Inicializa la Configuracion de la Firebase
db = firebase.database() # Accediendo la Base de Datos de la Firebase
all_users = db.child("test").get() # Leyendo los atributos de los Elementos en la llave test

for users in all_users.each(): # Ciclo for para recorrer todos los elementos de la base de datos con llave test
  print(str(users.key()), ":", str(users.val())) # Imprime los elementos con sus respectivas llaves
  if(str(users.key()) == "digito"): # Si la llave es el Digito
    if(int(users.val()) > 9): # Si el valor en Digito es mayor a 9
      db.child("test").update({"usuario": "elemento mayor a 9"}) # Se actualiza el elemento de usuario en la base de datos
      print("Se modifico el valor usuario ")

## Escritura de Base de Datos usando Python