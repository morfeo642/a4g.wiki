# Documentación de la base de datos de la WEB (MySQL)

Se han creado varias tablas:
* final_categoria => Guarda datos sobre las categorías de productos
* final_comentario => Guarda los comentarios realizados por los usuarios sobre los productos
* final_usuario => Almacena información de los usuarios.
El campo passwd es un hash generado por el algoritmo sha256, por lo que tendrá 256 caracteres.

* final_producto => Guarda datos de los productos.
El atributo eliminado es un atributo booleano que indica si el producto fue eliminado por un usuario administrador o no (queremos seguir manteniendo información del producto a pesar de que pudiera haber sido eliminado)

* final_valora, final_comenta => Mantienen información de las valoraciones y los comentarios realizados por los usuarios a los productos, respectivamente.

* final_adquiere => Nos permite saber que productos adquirió cada uno de los usuarios.

* final_descarga => Con esta tabla, podremos conocer que usuarios descargaron los productos de la web, y cuando lo hicieron.

