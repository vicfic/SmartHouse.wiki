Como mejora para la aplicación se decidió añadir una funcionalidad extra que permita interactuar con sensores IoT haciendo uso de Realidad Aumentada a través del servidor. 

Los objetivos de la implementación de esta funcionalidad son:

* Permitir la visualización interactiva de la información proveniente de un sensor.
* Dar la capacidad al usuario de modificar y configurar ciertos valores de los dispositivos (e.g. Regular la temperatura de un termostato).
* Disponer de la capacidad de habilitar/deshabilitar un dispositivo por medio de una petición al servidor
* Habilitar la interacción del usuario con los distintos elementos gráficos de la UI de la Realidad Aumentada mejorando la experiencia de usuario con esta reciente tecnología.

Para aproximarse a una solución de este tipo, se ha implementado una interfaz de Realidad Aumentada haciendo uso de [Vuforia](https://www.vuforia.com/) con la que se puede interactuar y que se genera a partir de un marcador reconocido específico.

**Marcadores**
La funcionalidad de Realidad Aumentada necesita reconocer los marcadores registrados haciendo uso de la cámara del movil para generar a partir de estos la interfaz con la que posteriormente interactuará el usuario. Para esta práctica se ha decidido asignar un único marcador a la interfaz para demostrar la potencia de la aplicación de Realidad Aumentada.

![Primer Marcador](https://i.imgur.com/dHm73Rj.jpg)

**Funcionalidad**
La aplicación cumple con los objetivos que se buscaban salvo por la interacción con el servidor, en este caso, por falta de tiempo para la entrega final. Al iniciarse y reconocer el marcador mostrado anteriormente (puede incluso reconocerlo en la pantalla, con lo que no tienes que descargar la imagen), se generará la siguiente interfaz:

![Interfaz de AR](https://i.imgur.com/6M9VGB1.png)

**Guia de Instalación**