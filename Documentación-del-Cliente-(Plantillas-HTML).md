
# Documentación del cliente (Plantillas HTML)

## Estructura general de una plantilla HTML

* Todas los HTML de la web tienen un encabezado (es un div con la id="encabezado"), donde está el logo, el nombre de la web, el buscador de productos y el panel de usuario (donde puede ir a su perfil, cerrar sesión, ...)
* Esto va seguido de un cuerpo (div con la id="cuerpo")
* Algunas páginas tienen un div con id="pie", para indicar que es el pie de página.

* El panel de login es un div cuya id es "login". Es un popup que aparecerá cuando se clickee en "Iniciar sesión"
* El panel de registro es un div con id = "alta". Es un popup que aparecerá cuando se clickee en 
"Registrarse"

Estos elementos aparecen en todas las páginas de la web (excepto el pie)



## Clases de los elementos de las plantillas

Hay elementos que tienen asociadas algunas clases (esto se establece con el atributo class en html)
* La clase "hidden" es para indicar que un elemento no es visible en la página (sirve para esconder o hacer que aparezcan elementos. Esto se hace via CSS)

* La clase "popup", permite dar estilo via CSS a los popups (para hacer que sean flotantes, cambiar su z-index, ...)

* La clase "imagen" maqueta una estructura en la cual hay una imagen con un título o descripción asociada a la misma (pie de imagen). Esta clase se asigna a un contenedor div, que encapsula tanto a la imagen como al pie de imagen.
 
* Las clases "overlay" y "overlay_container". Se usan para conseguir el efecto de superposición en un elemento input
Por ejemplo, en el buscador de productos, aparece un span con el texto "Buscar productos.." encima del input).

Al span que va por encima, se le asigna la clase "overlay", y al contenedor que encapsula el input (un div o un form), se le añade "overlay_container"

* La clase "error" que da estilo a párrafos o spans que representan un error (poner letras rojas al texto)


## Marcas en las plantillas HTML
Hay dos tipos de marcas: ##marca## y <!-- %%MARCA%% --> algo aqui <!-- FIN%%MARCA%% -->
Las primeras suelen usarse para reemplazar valores concretos, y las segundas para repetir una estructura N veces (para crear una lista o un tabla dinánmica, por ejemplo), o para hacer código HTML condicional.

### Marcas habituales:
* USUARIO_LOGEADO => Es una marca que permite que solo se incluya el HTML dentro de las marcas en el documento, cuando el usuario está logeado.
* USUARIO_ANONIMO => Igual que la anterior, pero para usuarios anónimos.
* USUARIO_ADMIN => Lo mismo que las anterior, para usuarios administradores.





## Plantillas HTML

* index.html => Plantilla para el índice de la web.
* carrito.html => Plantilla de la página del carrito de la compra del usuario
* perfil.html => Plantilla de la página de perfil de usuario
* publicar.html => Plantilla de la página de publicar un nuevo producto.
* visor.html => Plantilla de la página de visualización de un producto.
* error.html => Plantilla que sirve para construir la página que se muestra cuando se produce un error interno en el servidor.
* sitionodisponible.html => Plantilla para la página que verá el usuario cuando accede a un sitio no válido.

* backdoor/login.html => Plantilla que se usa para crear la página que el usuario vé cuando accede a un sitio restringido, estando antes logeado en la web, pero su tiempo de sesión expiró.

* catalogos/categorias.html => Es para la página de catálogos de categorías de productos.
* catalogos/productos.html => Es para la página de catálogos de productos.


[Código de Plantillas HTML](https://github.com/morfeo642/a4g/tree/master/plantillas)
