# Documentación del servidor (PHP)

## Scripts PHP 
En el directorio raíz, están todos los scripts PHP que gestionan alguna petición del cliente (alta de producto, inicio de sesión, ...)

En el directorio scripts/, se encuentran scripts auxiliares que son requeridos por los scripts anteriores.


## Scripts auxiliares PHP

### Scripts PHP que permiten comunicar con la BD MySQL 

* scripts/DBMySQL.php => Gestiona la conexión a la BD MySQL. Nos permite abstraernos de como nos conectamos a la BD.
Además, facilita el control de errores causados por los accesos a la BD; Convierte los errores generados por PHP por excepciones, que pueden ser gestionadas con bloques try { } catch() { }

* scripts/DBMySQLStatement.php => Script php que permite ejecutar queries preparadas.

* script/DBMySQLQueryManager.php => Es el gestor de consultas a la base de datos. Este script realiza todas las consultas a la base de datos.


### Scripts PHP para generar hashes para las contraseñas de los usuarios.

* hash.php => Tiene un método que genera un hash de 64 carácteres hexadecimales (256 bits) 

