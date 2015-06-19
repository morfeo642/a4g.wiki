# Documentación del Cliente (Javascript)

# Scripts JS

comun.js => Implementa la funcionalidad básica y común para cualquiera de las páginas de la web

Consta de varias partes:
* Una parte define una serie de métodos para jugar con la visibilidad de los componentes de la página, mostrar popups, ...
* La siguiente parte define otros métodos que indican como debe cambiar la apariencia de la web cuando ocurre algún evento (el usuario cierra sesión, se logea, ...)
Debido a este script, uando el usuario inicia sesión, se da de alta, o cierra sesión, la página no se refresca, si no que se cambiará la apariencia de la misma (esto ocurre en algunas páginas. Hay páginas cuyo contenido depende en gran medida de si el usuario está logeado o no. En esos casos, la página se actualiza)
* La última parte se encarga de implementar la lógica del panel de logeo y alta de usuario.


ajax.js => Es un wrapper de la librería JS

vip.js => Pequeño script que redefine la acción a realizar cuando el usuario cierra sesión (ahora, el usuario sería redireccionado al índice principal)
Este script es usado en aquellas páginas a las que solo los usuarios logeados pueden acceder (si cierran sesión, no pueden seguir allí)

backdoor.js => Implementan la lógica de la página de backdoor. Cuando el usuario se logea, es redireccionado a la página a la que previamente estaba navegando.

combobox.js => Script creado por  Tkachev Philipp, que permite "crear" combobox editables.
Se usa en la página de alta de producto.

categorias.js y productos.js => Implementan la lógica en las página de catalogos de categorías y en la página de catálogo de productos.

visor.js => Define la lógica para la página de visualización de un producto. 


[Código de los scripts JS](https://github.com/morfeo642/a4g/tree/master/js)


