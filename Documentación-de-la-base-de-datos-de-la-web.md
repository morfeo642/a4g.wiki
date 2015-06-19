# Documentación de la base de datos de la WEB (MySQL)
## Tablas
* final_categoria => Guarda datos sobre las categorías de productos
* final_comentario => Guarda los comentarios realizados por los usuarios sobre los productos
* final_usuario => Almacena información de los usuarios.
El campo passwd es un hash generado por el algoritmo sha256, por lo que tendrá 64 caracteres (hexadecimales)

* final_producto => Guarda datos de los productos.
El atributo eliminado es un atributo booleano que indica si el producto fue eliminado por un usuario administrador o no (queremos seguir manteniendo información del producto a pesar de que pudiera haber sido eliminado)

* final_valora, final_comenta => Mantienen información de las valoraciones y los comentarios realizados por los usuarios a los productos, respectivamente.

* final_adquiere => Nos permite saber que productos adquirió cada uno de los usuarios.

* final_descarga => Con esta tabla, podremos conocer que usuarios descargaron los productos de la web, y cuando lo hicieron.

## Vistas
Para reducir el tamaño del código de las consultas realizadas a la base de datos (vía PHP),
se crean varias vistas (estas comienzan con un _)

* _final_ids_productos => Proyecta únicamente las ids de los productos (es una vista auxiliar)

* _final_descarga => Nos dice, por cada producto, el número de usuarios que lo han descargado (solo aparecen aquellos productos que hayan sido descargados al menos una vez).
Es una vista auxiliar para la siguiente.

* _final_num_descargas_producto => Es igual que la anterior, solo que aqui aparecen todas los productos (da igual que no hayan sido descargados). Si no han sido descargados, el campo que indica el número de descargas totales del producto estará a 0.

* _final_valora => Indica la valoración media de cada uno de los productos, por parte de los usuarios. (solo aparecerán aquellos productos que hayan sido valorados al menos una vez)
Es una vista auxiliar para la siguiente.

* _final_valoracion_producto => Es lo mismo que la anterior, pero también aparecen los productos que no han sido valorados por los usuarios (tendrán como valoración 0)



## TRIGGERS

Cuando eliminamos una categoría, todos los productos que están en esta, pasan a la categoría "Miscelanea"
El trigger _final_categoria_eliminada actualiza la tabla final_producto de forma que, al eliminarse una categoría, los productos que pertenecían a esa categoría, pasen a formar parte de la categoría Miscelanea (de la misma familia. Es decir, si el producto estaba por ejemplo en la categoría "suelos" de la familia "Texturas", esta pasaría a esta en "Miscelanea" de la familia "Texturas")


[Script MySQL para la creación de la BD](https://github.com/morfeo642/a4g/blob/master/sql/crearEsquema.sql)

