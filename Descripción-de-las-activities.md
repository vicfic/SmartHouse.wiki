Descripción de los estados de cada Activity con las tareas generales que tienen que hacer en cada caso.

**Activity 1: Configuración del servidor**
* Una vez instalada la aplicación, es necesario configurar el servidor al que se tiene que conectar para obtener la información del sistema domótico.
* Es necesario introducir la dirección IP y el puerto del servidor
* Una vez introducidos los datos, el servidor le enviará toda la información necesaria para que la aplicación pueda trabajar con el sistema domótico de la casa.


**Activity 2: Listado de lugares**
* Al seleccionar esta sección de la aplicación, se muestra una lista con cada una de las habitaciones/escenarios de la vivienda. 
* Al seleccionar un lugar, se muestra una lista con cada uno de los sensores/actuadores que se encuentran en el mismo (Activity 3)

**Activity 3: Listado de sensores y actuadores**
* Al entrar en esta activity, se cargará un listado de los actuadores dados de alta en el lugar seleccionado en la anterior activity.
* Al seleccionar alguno de estos actuadores se podrá interactuar con ellos en función del actuador que se use (Siendo una bombilla, se podrá apagar/encender, siendo un radiador se podrá establecer su temperatura a mayores de lo anterior … ) 
* También podremos añadir alguno de estos actuadores a favoritos haciendo click en el botón de la estrella (O bien quitarlos de favoritos si ya están)
* Al salir de la activity sería interesante dejar de escuchar del servidor el estado actual de los sensores y actuadores del lugar en el que estamos

**Activity 4: Rutinas**
* Al entrar en esta activity se muestra el listado de todas las rutinas disponibles. Las rutinas son acciones automáticas que ejecuta la aplicación móvil para realizar ciertas funciones en el sistema domótico, por ejemplo encender las luces de una instancia de la casa mediante el posicionamiento por bluetooth.
* La rutinas podrán ser activadas o desactivadas directamente desde la lista de rutinas.
* Si la rutina de localización por bluetooth es activada, se iniciará un servicio en background para la comprobación periódica de los beacons bluetooth.
* Si la rutina de geolocalización en activada, se iniciará un servicio en background para la comprobación periódica de la posición del móvil fuera de la casa.
* Para realizar la configuración de una rutina, simplemente se seleccionará la rutina de la lista y se lanzará una actividad nueva para modificar dicha configuración.


**Activity 5: Favoritos**

* Esta activity plantea un funcionamiento similar al de la Activity 3: Listado de sensores y actuadores pero los sensores y actuadores que manejaremos no serán de un lugar específico sino que serán los que haya ido seleccionando el usuario como favoritos durante su uso del sistema. 

**Activity 6: Login**
* Inicio de la activity, la misma muestra en la pantalla:
  * Formulario donde se podrán proveer las credenciales de algún usuario registrado en el servidor.
  * Acceso haciendo uso de una API externa, que se comunicará con un servicio online no administrado por nosotros. Este servicio tendrá posibilidad de registro y login, que deberá ser compatible con nuestro servidor y devolver en la respuesta si se aceptan o no las credenciales.


**Activity 7: Listado de usuarios**
* Al seleccionar esta sección de la aplicación, se muestra una lista con cada una de las habitaciones/escenarios de la vivienda. 
* Al seleccionar un usuario, se muestra una lista con los permisos que tiene sobre los distintos tipos de elementos (Activity 8)

**Activity 8: Permisos usuario**
* La funcionalidad de esta actividad será la de administrar los permisos que tiene cada usuario dado de alta en el sistema domótico para poder tener el control de ciertas funcionalidades del sistema.
* Por ejemplo, un cierto usuario puede tener permisos para encender la calefacción, pero otro quizá no disponga de este permiso.
* Los cambios en los permisos serán reflejados en el servidor. 

**Activity 9: Realidad Aumentada**
* Será una aplicación aparte sincronizada con la aplicación principal. 
* Cuando esta actividad se crea, deberá activar la cámara.
* En el momento de iniciarse, deberá empezar a detectar en las imágenes recibidas en la cámara algún identificador en el ambiente que pueda relacionarse con un sensor/actuador.
  * Si se localiza un sensor/actuador válido, este deberá cargar un menú de configuración/informacional en consecuencia para permitir la interacción/comunicación con el usuario.
  * El menú que cargue deberá de abrir una conexión con el servidor para el usuario logueado actualmente preguntando por la información/habilitando la configuración de ese dispositivo.
  * Si la activity se para/destruye, esta debe parar la cámara con ella y dejar de leer de la misma para liberar el recurso. También deberá cerrar las posibles conexiones con el servidor que puedan estar abiertas, guardando la información de conexión del usuario y cerrando las posibles interfaces de interacción con un sensor/actuador que pudiese estar activo.
  * Cuando se reinicia la activity, debe volver a activar la cámara y empezar a procesar la información de nuevo, manteniendo la sesión del usuario, pero cerrando las interfaces de interacción con los sensores que estuviesen abiertas en la sesión anterior.

**Activity 10: Configuración de rutinas.**
* Esta actividad servirá para configurar cada una de las rutinas. Por ejemplo, en la geolocalización en exteriores, se podrá seleccionar el rango de proximidad a la casa (mediante Google Maps) para realizar determinadas acciones automáticamente. Por ejemplo, encender la calefacción cuando se está a 1 kilómetro de casa.

