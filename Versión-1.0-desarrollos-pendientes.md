En esta página se recogen qué actividades necesitarán realizar tareas en background:

* **Página de login:** necesita una asyntask para llevar a cabo el proceso de login, ya sea mediante usuario y contraseña o mediante la autenticación con Google.
* **Rutinas**: dentro de cada rutina se lanzará un servicio en background. Este tipo de servicios serán ejecutados en un thread distinto al de la UI, ya que aunque se cierre la interfaz, el servicio seguirá funcionando (por ejemplo, la localización en interiores o la geolocalización mediante Google)
* **Usuarios:** Al entrar en esta actividad se lanzará una asynctask para que el servidor envíe una lista con los usuarios registrados en el sistema domótico.
**Permisos:** Una vez seleccionado un usuario, se realizará otra asynctask que enviará una petición GET al servidor, para obtener los permisos del usuario seleccionado.
**Favoritos**: Lanza un asynctask que lleva a cabo una petición GET para obtener los dispositivos favoritos del usuario logeado.
**Lugares:** Lanza un asynctask que ejecutará una petición GET contra el servidor para obtener la lista de lugares del domicilio registrados en el sistema domótico.


