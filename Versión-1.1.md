Esta es la versión definitiva de la aplicación, dentro del marco de la asignatura de Aplicaciones y Plataformas Móviles. 

En ella se incorporan nuevas funcionalidades, como son:

* Rutinas relacionadas con la wifi

* Rutinas relacionadas con los beacons

* Uso de realidad aumentada

* Conectividad con el servidor domótico

* Mejoras UX

_Fecha de lanzamiento: 13 de junio de 2018_

A continuación se detallan algunas de las mejoras implementadas, que serán detalladas más en profundidad en la presentación.


Las mejoras incluidas en esta versión son las siguientes:

**UX**

Incluimos elementos de vibración en las notificaciones para asegurarnos que el usuario las veía cuando le llegaban así como al pulsar botones que consideramos de mayor importancia (Los de activación / desactivación de rutinas).

Incluimos un elemento sonoro en el botón de favoritos para aportar algo de feedback sonoro al usuario en esta parte de la aplicación.

También adaptamos el diseño del Fragment de Lugares para que concordara con el de Usuarios añadiendo también una imagen para que resultara más visual.

[[/images/entrega11/VistaLugares.png]] 

Por último, a la hora de arrancar la aplicación habíamos detectado un problema en el paso de la pantalla de Configuración Servidor a la pantalla de Menú Principal. Al realizar primero el paso a esta pantalla y posteriormente comprobar si estaba loggeado el usuario y, de no estarlo, mandarlo a la pantalla de Login; ocurría que durante unos segundos mientras hacíamos la comprobación, el usuario visualizaba la pantalla principal y luego se le redirigía a la de Login.
Hemos cambiado este proceso para que realice la comprobación de loggeo y en función de eso, redirija a una pantalla o a otra. De esta forma, el usuario no visualiza información hasta que hemos asegurado que está autorizado para hacerlo.

**Sensórica**

Implementamos una nueva rutina en esta versión, la rutina Wifi: Consiste en que, una vez activada, detectará cuando nos desconectamos del wifi (Ya que supondrá generalmente que salimos de casa) y nos preguntará si queremos apagar todas las luces de casa (Por si queremos asegurarnos de no haber dejado alguna encendida). También se puede automatizar para que no requiera de que el usuario seleccione sí cada vez que salga de casa.

[[/images/entrega11/RutinaWifi.png]]

**APIs**

Aprovechamos esta entrega a su vez para conectar el servidor Django desarrollado con nuestra aplicación de forma que los datos que se obtengan sean reales y se estén modificando, eliminando y visualizando a través de la aplicación.