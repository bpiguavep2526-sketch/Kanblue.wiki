## PROCESO DE DESPLIEGUE

Nota: Este despliegue se ha realizado en Byet.Host.

1. Para realizar un despliegue, lo primero que debe hacer es ubicar su carpeta de la aplicación en el Explorador de Windows.

2. En Byet.Host, clicque en Online File Manager. Busque la carpeta de su dominio conectado, y clique la carpeta htdocs. Dentro de esta, cargaremos todos los archivos de nuestro proyecto (que encontrará en la carpeta del proyecto).

3. Luego, deberá preparar la BD. Desde phpMyAdmin (importante, sino no podrá crearla), de nombre a la base de datos, y luego seleccionela.

4. Se le abrirá un panel donde podrá ver y editar su BD. Aquí, utilice el script de la BD usado en el programa (!IMPORTANTE, recuerde traducirlo a mySQL de SQLServer.). Para recuperar los scripts de las tablas de sessions y migrations (creadas por Laravel), vaya al sqlserver, haga click derecho en la tabla->generar script de tabla como-> create to-> portapapeles.
Esta secuencia logrará que tenga en el portapapeles una copia exacta de como Laravel creó la tabla. Transfórmela a mySQL y súbala a la BD.

5. Por último, modifique el archivo .env:
- Nombre de BD-> su usuario en ByetHost + nombre de la BD.
- Usuario -> su usuario de byethost
- Contraseña -> su contraseña de byethost

6. Para evitar problemas con CloudFlare a la hora de hacer un fetch con un PUT, cambiamos la ruta del updateStatus de PUT a POST, lo mismo con el fetch, debido a que CloudFlare el PUT con fetch no lo considera seguro.

Con todas estas configuraciones, la página web será desplegable en su dominio (de igual manera que si la desplegara en localhost).