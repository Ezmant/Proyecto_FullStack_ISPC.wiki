## Aceptación del proyecto

Su número de Grupo asignado es el Nro 90

Analizando las dos propuestas, les aprobamos el proyecto de Web de animales, a la cual le daría un plus, de que puedan ver las mascotas a adoptar, y con login, poder ver los datos completos del animalito. y por otro gestión de donaciones para albergues (alimentos, mantas, trapos para cuchas, etc), mientras esperan en adopción,

Recordar que el sitio Institucional es para su empresa/consultora (con Sistema de Gestión de Contenidos).

El proyecto aprobado será para un potencial cliente al cual le crearán la App con registro de Usuario  y posterior login con datos exclusivos, y un futuro ecommerce/tienda virtual/ carrito de compra.

Siempre teniendo como meta que sea innovador y diferenciador con respecto al mercado para su posterior comercialización.

Te solicitamos notificar a todos los integrantes del equipo y subir este documento junto con el IEEE830 en la rama main creando una carpeta “Documentación” y asi iniciar con el SPRINT 0.

Saludos cordiales. 

## Funciones principales de la web
* Login 
* Adoptar animal (los usuarios pueden ver los datos de los animales a adoptar)
* Seguimiento de animales rescatados(fotos, videos)
* Solicitar veterinarios
* Donaciones para albergues(alimentos, mantas, cuchas, etc), mientras esperan en adopción.

## Tecnologías
Para el front utilizaremos HTML5, CSS3, Bootstrap y Javascript
En el back utilizaremos tanto mySQL como Pyhton para llevar a cabo el CRUD, debido a que estas son las tecnologías que se nos enseño en la cursada, también vemos la posibilidad de agregar algun framework como django si el tiempo nos permite.

## CRUD
* Se agregaron 3 paginas nuevas(`agregarAnimales.html`, `actualizarAnimales.html` y `modoEdicionAdopcion.html` para representar la view a modo de ejemplo del crud, **solo podemos acceder a esas paginas abriendolas directamente el arhivo `html` que se encuentra en la carpeta**
["Vistas/pages/modoEdicionAdopcion.html"](https://github.com/Ezmant/Proyecto_FullStack_ISPC/blob/main/Vistas/pages/modoEdicionAdopcion.html)
* Se realizao el crud tomando el caso de uso de adoptar animales, el codigo estara en los archivos: `animalModel.py` y `animalController.py`
ACLARACIÓN: Se decidió que la interaccion se haga por el `animalController.py` ya que para este sprint no se realiza la conexion con el Frontend.
Para ejecutar el Crud se debe abrir el archivo `animalController.py`, se recomienda ejecutarlo desde el IDE que nos provee la instalacion de python y tener instalado MysqlConnector.

