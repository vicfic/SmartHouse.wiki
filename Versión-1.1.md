En esta página se muestran los mock-ups realizados para la aplicación utilizando tablets, las capturas de la solución desarrollada y posteriormente se indican los cambios realizados para la utilización de fragments.



1. Mock-ups realizados usando Marvel

[[/images/entrega6/MockupTabletMenuPrincipal.png]]

2. Capturas: La primera con el menú oculto y la segunda con el menú desplegado

[[/images/entrega6/captura1.PNG]]

[[/images/entrega6/captura2.PNG]]


3. Cambios realizados para utilizar fragments

Hemos cambiado las siguientes Activities a ListFragments : Lugares.java, Favoritos.java y Rutinas.java. Al ya disponer de sus adapters, el cambio es bastante sencilla la adaptación. 

En la activity_menu_principal.xml hemos creado un FrameLayout que, al pulsar en los tres botones recién añadidos crearán un nuevo fragment correspondiente y substituirán el actual por el recién creado.

Por defecto al entrar en MenuPrincipal, cargamos el Fragment Favoritos ya que lo consideramos el de mayor utilidad para el usuario recién entrando en el sistema.

Para el menú lateral de Configuración Servidor/Usuarios/Logout, creamos un navigation_menu.xml que poblaremos una vez seleccionado el botón de atrás en el MenúPrincipal  para el cual hemos substituido su funcionamiento y cambiado su icono.

Establecemos un método para, en función del botón seleccionado, crear un intent a la actividad correspondiente.

En esta entrega, hemos añadido también algunos botones de navegación:

-Un botón para acceder a la configuración del servidor desde el login 

-Un botón de "Favoritos" en la barra de la aplicación del menú principal, para que, sin importar el fragmento en el que se esté, se convierta el fragmento favoritos en el fragmento actual.

Para pantallas de mayor tamaño, hemos decidido mostrar siempre el menú lateral en vez de necesitar pulsar en el botón correspondiente como mostramos en el mockup aunque su implementación está pendiente

