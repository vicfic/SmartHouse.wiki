En esta página se detallan las funcionalidades de sensorizado que se utilizarán en este proyecto. 

* **GPS**: Se utilizará para obtener las coordenadas geográficas del usuario, y así activar o desactivar diversos elementos del sistema domótico. Para esta versión se ha añadido una actividad, que comprueba si la aplicación tiene permisos para acceder al gps, si el gps está activado y en ese caso, muestra las coordenadas geográficas. 


* **Wifi**:  Se comprueba si la aplicación tiene permisos para acceder a la conexión wifi y si la conexión wifi está activada. A mayores, también muestra la conexión wifi a la que se conecta y cuando se desconecta, y en caso de estar conectada, se muestra el SSID de la wifi.


* **Beacons bluetooth:** Haciendo uso de la librería "AltBeacon" se creó un servicio en backgroud que comprueba los beacons que están cerca del dispositivo. Una vez que dicho servicio detecta algún beacon, transmitirá un mensaje a una actividad creada para testear el funcionamiento de dicha librería. A continuación podremos ver una captura de pantalla donde se detectan dos beacons (en realidad 1, pero replicado):

![test][[/images/entrega7/sensorBeacons.png] | width=100]
![test](/images/entrega7/sensorBeacons.png)
<img src="/images/entrega7/sensorBeacons.png" width="100">

Además, para esta entrega se han realizado **otras tareas**:
 - Se ha añadido la autenticación con Google.
 - Se envía, mediante HTTPS, el token obtenido en la autenticación a el servidor domótico para que este lo compruebe con Google.
 - Se ha añadido una barra de navegación donde es posible ver información del usuario autenticado y acceder a diferentes funcionalidades.
 - Se ha incorporado un TabLayout para poder navegar cómodamente entre los fragmentos "Usuarios", "Favoritos", "Rutinas" y "Lugares".

A continuación se muestra una imagen desde donde se puede acceder a las actividades creadas para testear los beacons, wifi y gps:

[[/images/entrega7/diagramaSensorica.jpg]]

