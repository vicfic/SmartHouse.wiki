En esta página se recogen qué actividades necesitarán realizar tareas en background:

* **Página de login:** necesita una asyntask para llevar a cabo el proceso de login, ya sea mediante usuario y contraseña o mediante la autenticación con Google.
* Rutinas: dentro de cada rutina se lanzará un servicio en background. Este tipo de servicios serán ejecutados en un thread distinto al de la UI, ya que aunque se cierre la interfaz, el servicio seguirá funcionando (por ejemplo, la localización en interiores o la geolocalización mediante Google)


