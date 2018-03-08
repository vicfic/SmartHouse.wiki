División en componentes de la  App y relación entre los mismos:

1. Activities: Detalladas más adelante.

2. Servicios:
    * Proximidad bluetooth. Lanzado por Activity 4
    * Geolocalización. Lanzado por Activity 4
    * Pull de cambios: Activity 1


3. Proveedores de contenidos:
    * API Google Maps: Activity 10
    * API Google Login: Activity 6
    * Servidor DJango propio: Activities 2, 3, 5, 7

4. Receptores de broadcasts: 
    * Estado WI-FI
