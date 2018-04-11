En esta página se recogen qué actividades necesitarán realizar tareas en background.

* **Página de login:** Necesita una asyntask para llevar a cabo el proceso de login, ya sea mediante usuario y contraseña o mediante la autenticación con Google.

* **Rutinas**: Dentro de cada rutina se lanzará un servicio en background. Este tipo de servicios serán ejecutados en un thread distinto al de la UI, ya que aunque se cierre la interfaz, el servicio seguirá funcionando (por ejemplo, la localización en interiores o la geolocalización mediante Google)

* **Usuarios:** Al entrar en esta actividad se lanzará una asynctask para que el servidor envíe una lista con los usuarios registrados en el sistema domótico.

* **Permisos:** Una vez seleccionado un usuario, se realizará otra asynctask que enviará una petición GET al servidor, para obtener los permisos del usuario seleccionado. Si el usuario es root y  modifica los permisos de otro usuario, se realizará una petición POST al servidor, para guardar las modificaciones realizadas.

* **Favoritos**: Lanza un asynctask que lleva a cabo una petición GET para obtener los dispositivos favoritos del usuario logeado. Si el usuario modifica el estado de un dispositivo, se realizará una petición POST al servidor, para guardar dicho cambio.

* **Lugares:** Lanza un asynctask que ejecutará una petición GET contra el servidor para obtener la lista de lugares del domicilio registrados en el sistema domótico.

* **Dispositivos:** Una vez seleccionado un lugar, se Lanza un asynctask que ejecutará una petición GET contra el servidor para obtener la lista de dispositivos de dicho lugar. Si el usuario modifica el estado de un dispositivo, se realizará una petición POST al servidor, para guardar dicho cambio. 

