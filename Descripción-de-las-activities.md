Descripción de los estados de cada Activity con las tareas generales que tienen que hacer en cada caso.

**Activity 2: Listado de lugares**
* Al seleccionar esta sección de la aplicación, se muestra una lista con cada una de las habitaciones/escenarios de la vivienda. 
* Al seleccionar un lugar, se muestra una lista con cada uno de los sensores/actuadores que se encuentran en el mismo (Activity 3)

**Activity 3: Listado de sensores y actuadores**
* Al entrar en esta activity, se cargará un listado de los actuadores dados de alta en el lugar seleccionado en la anterior activity.
* Al seleccionar alguno de estos actuadores se podrá interactuar con ellos en función del actuador que se use (Siendo una bombilla, se podrá apagar/encender, siendo un radiador se podrá establecer su temperatura a mayores de lo anterior … ) 
* También podremos añadir alguno de estos actuadores a favoritos haciendo click en el botón de la estrella (O bien quitarlos de favoritos si ya están)
* Al salir de la activity sería interesante dejar de escuchar del servidor el estado actual de los sensores y actuadores del lugar en el que estamos

**Activity 5: Favoritos**

* Esta activity plantea un funcionamiento similar al de la Activity 3: Listado de sensores y actuadores pero los sensores y actuadores que manejaremos no serán de un lugar específico sino que serán los que haya ido seleccionando el usuario como favoritos durante su uso del sistema. 

**Activity 6: Login**
* Inicio de la activity, la misma muestra en la pantalla:
  * Formulario donde se podrán proveer las credenciales de algún usuario registrado en el servidor.
  * Acceso haciendo uso de una API externa, que se comunicará con un servicio online no administrado por nosotros. Este servicio tendrá posibilidad de registro y login, que deberá ser compatible con nuestro servidor y devolver en la respuesta si se aceptan o no las credenciales.


**Activity 7: Listado de usuarios**
* Al seleccionar esta sección de la aplicación, se muestra una lista con cada una de las habitaciones/escenarios de la vivienda. 
* Al seleccionar un usuario, se muestra una lista con los permisos que tiene sobre los distintos tipos de elementos (Activity 8)

**Activity 9: Realidad Aumentada**
* Será una aplicación aparte sincronizada con la aplicación principal. 
* Cuando esta actividad se crea, deberá activar la cámara.
* En el momento de iniciarse, deberá empezar a detectar en las imágenes recibidas en la cámara algún identificador en el ambiente que pueda relacionarse con un sensor/actuador.
  * Si se localiza un sensor/actuador válido, este deberá cargar un menú de configuración/informacional en consecuencia para permitir la interacción/comunicación con el usuario.
  * El menú que cargue deberá de abrir una conexión con el servidor para el usuario logueado actualmente preguntando por la información/habilitando la configuración de ese dispositivo.
  * Si la activity se para/destruye, esta debe parar la cámara con ella y dejar de leer de la misma para liberar el recurso. También deberá cerrar las posibles conexiones con el servidor que puedan estar abiertas, guardando la información de conexión del usuario y cerrando las posibles interfaces de interacción con un sensor/actuador que pudiese estar activo.
  * Cuando se reinicia la activity, debe volver a activar la cámara y empezar a procesar la información de nuevo, manteniendo la sesión del usuario, pero cerrando las interfaces de interacción con los sensores que estuviesen abiertas en la sesión anterior.

