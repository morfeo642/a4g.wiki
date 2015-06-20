# Documentación del servidor (PHP)

## Scripts PHP 
En el directorio raíz, están todos los scripts PHP que gestionan alguna petición del cliente (alta de producto, inicio de sesión, ...)

En el directorio scripts/, se encuentran scripts auxiliares que son requeridos por los scripts anteriores.


## Scripts auxiliares PHP

### Scripts PHP que permiten comunicar con la BD MySQL 

* scripts/DBMySQL.php => Gestiona la conexión a la BD MySQL. Nos permite abstraernos de como nos conectamos a la BD.
Además, facilita el control de errores causados por los accesos a la BD; Convierte los errores generados por PHP por excepciones, que pueden ser gestionadas con bloques try { } catch() { }

* scripts/DBMySQLStatement.php => Script php que permite ejecutar queries preparadas.

* scripts/DBMySQLQueryManager.php => Es el gestor de consultas a la base de datos. Este script realiza todas las consultas a la base de datos.


### Scripts de utilidad PHP 

* scripts/hash.php => Tiene un método que genera un hash de 64 carácteres hexadecimales (256 bits) 
Es un wrapper sobre la función hash de la API de PHP

* scripts/sesion.php => Gestiona el establecimiento de sesiones de los usuarios.

* scripts/cookies.php => Script que permite modificar y/o obtener los cookies del usuario. 

* scripts/compresor.php => Tiene un método para comprimir imágenes. Es un wrapper sobre la librería GD de PHP; Para comprimir imágenes con la librería GD, es necesario usar métodos distintos de la librería GD, en función del formato de imágen; Este script lo que nos permite es comprimir un archivo de imágen independientemente del tipo de imágen (Por ahora, es capaz de comprimir imágenes .png y .jpeg)

* scripts/validador.php => Se encarga de validar los archivos subidos por los usuarios.


### Scripts para la gestión del sistema de archivos.
 
scripts/almacen.php => 
* Cuando se da de alta un producto, categoría o usuario, reserva un directorio en el sistema de archivos, y copia los ficheros(temporales) subidos por el usuario a ese directorio. 

* Tiene métodos que permiten al resto de scripts, saber donde están localizados los ficheros.
Por ejemplo, en la página de perfil de usuario, se debe mostrar la foto de perfil. 
El script que gestiona la petición del cliente, llama a uno de los métodos proporcionados por almacen.php, para saber la ruta del fichero de la foto de perfil del usuario. 


### Scripts que definen la lógica de negocio de la web
scripts/usuario.php, scripts/producto.php, scripts/categoria.php, scripts/comentario.php 
Son scripts que crean las clases Usuario, Producto, Categoria y Comentario respectivamente.
Estas están definidas en base a sus responsabilidades.


### Scripts que gestionan el reemplazo de etiquetas y marcas en las plantillas HTML

* scripts/parser.php => Es un script que toma las plantillas y las procesa para generar el documento final que se le mostrará al usuario 



## Scripts que procesan las peticiones de los clientes.

* index.php => Gestiona todas las peticiones _GET de la WEB (cualquiera de las peticiones generada por el cliente al visitar alguna página de la web, es gestionada por este script). Todos los parámtros se pasán vía URL.

* login.php => Recibe la petición de inicio de sesión de lo usuario. 
* logout.php => Recibe la petición de cierre de sesión de lo usuario.
* alta.php => Gestiona las petición de alta de usuario.
* shopcart.php => Maneja las peticiones de añadir/eliminar productos del carrito de la compra, o hacer el checkout.
* product.php => Gestiona las peticiones de eliminar/descargar/valorar/comentar un producto.
(El alta de productos se hace en el index.php)
* category.php => Gestiona las peticiones de eliminar/renombrar/crear una categoría de productos.

Si quiere ver documentación adicional sobre los parámetros que deben pasarse (por _GET o por _POST) a estos scripts, vea el [código fuente](https://github.com/morfeo642/a4g)

