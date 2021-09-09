Manage.py es como se le dan órdenes a Django

# init

-> Lo crea por defecto

# asgi 
-> Para configurar el servidor con la app terminada
* asgi -> responsive y dinámicas
* wsgi ->

# settings
-> Contiene la lógica de py. La configuración de la app. 

* Contiene la llave secreta
* Depuración (debug)
* allowed hosts - > en donde van los dominios y direcciones IP. Por defecto va vacío 
* Installed Apps 
* Base de datos - > sqlite

# url
-> Dirección de referencia interna de la aplicación web. 

* Dominio -> Como lo identifican los usuarios (tutribu.tk)
* url -> Es la dirección de referencia (Lo que va después del .com)

# urls.py 
-> Se manipulan las direcciones internas del proyecto

## python manage.py rumserver -> corre el servidor local
-> En el explorador se busca localhost:8000

## python manage.py makemigrations
-> Se usa para crear código SQL 

## python manage.py migrate
-> Se ejecutar el código SQL -> se crean las tablas de base de datos

## Salir del servidor local : control + C

## Limpiar la pantalla 
* windows: cls
* mac: clear

## python manage.py createsuperuser 
-> Crear una cuenta de tipo administrador: 

## localhost:8000/admin
-> Administrar el servidor, control de base de datos

# APLICACIÓN DEL PROYECTO - CARPETAS

# python manage.py staratpp <nomAplicacion> 

## init - archivo vacío de referencia

## admin.py
-> manipulamos el contenido de la sección de "administración"

## apps.py
-> sección en donde hace la descripción del proyecto. Poco usado

##tests.py
-> Para hacer pruebas finales. 
Poco usado 

#EL CORAZON DEL PROYECTO:

## models.py
-> CRUD: la conexión de base de datos a através de código python, normalmente mediante __Clases__
*  python manage.py makemigrations -> Crear código SQL
*  python manage.py migrate -> crear tablas de datos

-> Se crean las clases para los requerimientos funcionales
models https://docs.djangoproject.com/en/3.2/topics/db/models/

MODELS -> Creacion de tablas de datos SQL
Comandos:
* models.CharField(max_length=x)-> variable de texto
* models.FireignKey(CLASE_REF, on_delete=models.CASCADE) -> conexión entre tablas
on_delete: acaso de que la persona se borre de la base de datos, elimina todo lo que tenga asociado con él (ejemplo: músico - discografía). Elimina TODOS los registros cuando se elimine la conexión.
* models.DateField(auto_add_now=True) -> almacena fecha
-> auto_add_now añade automáticamente la fecha 

null: permite argumentos tipo nulo
blank: permite almacenar información vacía 

NOTA: una vez se actualizan los modelos (models.py) -> es necesario generar y ejecutar 


## views.py
-> La lógica tras el backend 
ejemplo: like en Facebook de oferta laboral y a la UIS
python: ofrece becas, ofertas de empleo

* from django.http import HttpResponseBadRequest
para imprimir mensajes sencillos 

def vistaEjemplo(request):
-> request: contiene la información del usuario que hace la petición de acceso a la aplicación a través de métodos GET y POOST. 

Modos de comunicación usuario - aplicación web 
* GET: Método con el que el usuario solicita acceder a una url.
-> Se utiliza cuando solicitamos acceso a una url de una aplicación.
* POST: Método con el cuál el usuario envía información a una url.
-> Se utiliza cuando enviamos información a una aplicación (generalmente en formularios, Registrarse, etc.)
* PUT: Envía información con el fin de actualizar base de datos (cambiar el usuario)

** Ejemplo en views **

from django.http.response import HttpResponse
from django.shortcuts import render
from django.http import HttpResponseBadRequest

def vistaEjemplo(request):

    return HttpResponse("Hello, world")

** Termina ejemplo ** 

** Ejemplo en urls principal **

from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('servicios/', include('Servicios.urls'))
]

** Termina el ejemplo **

** Ejemplo en url para "servicios"**

from django.urls import path
from Servicios.views import vistaEjemplo

urlpatterns = [
    path('ejemplo', vistaEjemplo)
]

** Termina el ejemplo **

## -> es una buena convención crear un urls.py para cada aplicación diferente a la central

from django.urls import path

urlspatterns = [
    path(nombre)
]

********

#Configurar settings.py


# SHELL
-> Espacio en donde se pueden hacer pruebas relacionadas con lógica y con conexión a base de datos

* Acceder: python manage.py shell

# 1. Crear objetos 
Juanes = Musico.objects.create(nombre="juan", apellido="Perez", salario=1000)


** Actualizar para usar imagenes: python -m pip install Pillow



