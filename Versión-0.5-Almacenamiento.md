En esta versión se detallan las funcionalidades incluidas respecto al almacenamiento en la aplicación.

Para el almacenamiento se ha optado por utilizar preferencias compartidas (Shared preferences) debido a la naturaleza de los datos a almacenar. Se trata de muy poca información, almacenada en forma de datos primitivos de forma persistente como pares clave-valor. Concretamente, las funcionalidades que necesitan hacer uso de almacenamiento son las siguientes:

* **Configuración del servidor:** Datos necesarios para conectarse con el servidor doméstico, que constituye el núcleo del sistema domótico. Se trata de la dirección IP del servidor y el puerto.

* **Geofencing:** Almacenamiento de las coordenadas del domicilio en el que se encuentra el sistema domótico.

* **Estado rutinas:** Se toma como ejemplo la rutina de encender la calefacción automáticamente cuando el usuario se encuentra a una distancia determinada del domicilio. Para esto, se almacena si dicha funcionalidad está activada y la distancia deseada.

En cuanto al servidor Django, se utiliza la base de datos por defecto, SQLite 3.

Implementamos esta semana dicha base de datos siguiendo el siguiente diagrama Entidad-Relación:

[[/images/entrega9/EntidadRelacion.png]]

Para esta entrega no se ha generado un nuevo APK, dado que en anteriores versiones ya surgió la necesidad de implementar el almacenamiento.

