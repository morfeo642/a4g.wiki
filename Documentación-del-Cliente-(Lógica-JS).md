# Documentación del Cliente (Javascript)

# Scripts JS

* comun.js => Implementa la funcionalidad básica y común para cualquiera de las páginas de la web
Consta de varias partes:
** Una parte define una serie de métodos para jugar con la visibilidad de los componentes de la página, mostrar popups, ...

** La siguiente parte define otros métodos que indican como debe cambiar la apariencia de la web cuando ocurre algún evento (el usuario cierra sesión, se logea, ...)
Debido a este script, uando el usuario inicia sesión, se da de alta, o cierra sesión, la página no se refresca, si no que se cambiará la apariencia de la misma (esto ocurre en algunas páginas. Hay páginas cuyo contenido depende en gran medida de si el usuario está logeado o no. En esos casos, la página se actualiza)

** La última parte se encarga de implementar la lógica del panel de logeo y alta de usuario.



