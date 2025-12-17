## EXPLICACIONES DE PROGRAMA

**Si desea hacer modificaciones o adaptar este programa a sus necesidades**, puede hacerlo libremente. Para facilitarle la comprensión del código, en esta sección hablaremos sobre como hemos preparado cada cosa.

***

## 1 | REGISTRO, LOGIN

Para el registro, utilizamos un **FORM** que realiza un POST (Crear y guardar) a la base de datos, según los valores indicados en este:
- **Nombre**
- **Email**
- **Contraseña**
- **Confirmar contraseña**

Al confirmar los datos, el sistema realiza una comprobación en el frontend, que comprueba que los campos estén llenos, que el email tenga un formato válido (@)... y el backend comprueba otros parámetros:
- El nombre no debe estar registrado en la BD (Mediante un whereRaw, que permite hacer una consulta a la BD igual que el where, pero pudiendo utilizar más métodos propios del SQL, como max, min, o en este caso el str:lower, que pasa a minusculas el valor textual que encuentre en la BD. Así, podemos comprobar la secuencia introducida sea igual, sin diferencias de minusculas y mayúsculas).
- El email no debe estar registrado en la BD (Sigue el mismo proceso que el nombre)
- Las contraseñas introducidas deben ser iguales.
Si todos los valores són correctos, el sistema encriptará la contraseña con Hash, y el usuario quedará guardado.

A la hora de hacer el login, introducimos el nombre de cuenta y la contraseña.
Al aceptar los valores, el sistema los coge y consulta la base de datos que dichos valores existan en algun perfil de Usuarios registrado.
La contraseña se compara enciptada con el Hash.
Si no coinciden, se vuelve a la vista de login y se le muestra al usuario que los datos introducidos són ERRONEOS.

Si son correctos, el sistema guarda el usuario en el Auth, y se redirige a la pantalla de proyectos.

***

## 2 | PROYECTOS

Una vez comprobado que el usuario introducido es correcto, sus datos se guardan en el Auth, como hemos dicho anteriormente.
Antes cargar la vista de proyectos, el sistema realiza una comprobación:
- Se realiza una select de proyectos, con inner join a tareas y la relacion crear (proyectos_usuarios). En esta, se cogen todos aquellos proyectos que tengan una tarea asignada al usuario, o que hayan sido creados por él. Esto se consigue comparando las id_usuario de CREAR y TAREAS.

Una vez conseguida la lista, es enviada a la vista, donde las procesará y mostrará en formato de lista en columnas.
Antes de generar los proyectos, se comprueban que su activo = 1. Esto quiere decir que el proyecto esta activado, si esta a 0, el sistema entiende que el proyecto ha sido desactivado y no será tomado en cuenta.

Al crear un proyecto, preparamos una vista con formulario de tipo POST.
Este formulario, comprueba que los campos estén llenos, y una vez toda la información llenada y clicado GUARDAR, se crea y guarda el proyecto en la BD. Recalcar, que al ser proyectos una tabla de nuestra BD, con una relación M:N con usuarios, debemos utilizar ATTACH.

**¿Qué hace attach?** Permite indicar los valores pertinentes a una relación en una M:N. En este caso, cogeríamos a nuestro usuario, el que ha iniciado sesión, y haríamos un attach con la id_proyecto del nuevo proyecto creado.

Para editar un proyecto, haga clic en el icono de editar. La id del proyecto seleccionado será enviada a la vista de edición, donde cogerá el proyecto de la BD y cargará sus datos en el formulario de edición. Una vez aquí, usted puede realizar 2 acciones:
- EDITAR | Modifica los valores del proyecto. Los existentes y guardados serán mostrados por pantalla. Si dichos valores se dejan en blanco, no se guardarán, pues el sistema realiza una comprobación de que el campo no esté vacío, y no sobrescribe valores en dicho caso.
Al introducir nuevos valores, y clicar el icono de GUARDAR, el sistema hará un UPDATE a la BD según el proyecto editado (el cual es reconocido por su id_proyecto pasada a la ruta PUT).

- ELIMINAR PROYECTO | Al hacer clic en eliminar proyecto, el sistema no lo borra de la BD, sino que lo da de baja (lo desactiva). Gracias a un campo denominado ACTIVO, el sistema reconoce si está activado (1), o desactivado (0). Por defecto, todos tienen el valor 1, pero al clicar este botón, se desactiva y ya no será tomado en cuenta. Esta propiedad también es tenida en cuenta al hacer cualquier edición. Si volvemos a un proyecto borrado, cuya vista se ha quedado en caché y lo editamos, el sistema comprueba que esté activo, sino, no hará nada y redirigirá a la vista de Proyectos.

Por último, al hacer clic en ABRIR PROYECTO, carga la vista TAREAS, la cual recibe la id_proyecto del proyecto seleccionado.

***

## 3 | TAREAS

Antes de cargar la vista de TAREAS, el sistema, que ha recibido la id_proyecto del proyecto seleccionado anteriormente, recoge todas las TAREAS de la BD asignadas a este. ¿Cómo? Primero coge todas las tareas de la BD, y a la hora de mostrarlas por la vista, comprueba que la id_proyecto de dicha tarea sea equivalente a la del proyecto elegido.
Por otro lado, al utilizar Kanban, disponemos de 4 columnas. Cada una además comprueba el id_estado de la tarea (1 Backlog, 2 Todo, 3 In progress, 4 Done). De esta forma, permite ubicar cada tarea en su debida columna.

Las tareas, una vez ubicadas cargan su información guardada en la BD, mostrada en la tarjeta. Dichas tarjetas són arrastrables - mediante Drag and Drop en Javascript, se la asignan a las tarjetas unos eventListener, dragStart y dragEnd. Esto permite que las tarjetas tengan el comportamiento draggable, y puedan arrastrarse por el entorno.

Luego, a las 4 columnas, se le asignan los eventos dragEnter, que detecta cuando una tarjeta en proceso de arrastre entra en el espacio de la columna; dragOver, que indica que la tarjeta está encima de el espacio ocupado por el elemento; dragLeave, que quita el estado dragOver, permitiendo que si se hace un drop fuera del espacio interactuable, no suceda nada; y el propio drop.

El drop comprueba que tarjeta tiene el estado de dragging activo, y guarda el elemento. Luego, mueve el la tarjeta de la columna previa a la nueva con un appendChild (que une el elemento al contenedor padre). Con los dataset data-task-id y data-status, coge la ID de la tarea y el estado de la columna, y luego los usa para actualizar el estado de la tarea. Adicionalmente, si el estado pasa a ser DONE, se desactiva el draggable en la tarea.


Para actualizar el estado por arrastre, realizamos un FETCH.
FETCH permite hacer una petición a una ruta desde Javascript. Nosotros realizamos un put a nuestra ruta updateStatus, que recibe la id_tarea de la tarea elegida y la id_estado de la columna a la que ha sido arrastrada.

Por otro lado, de esta sección también puedes CREAR Y EDITAR TAREAS.

**CREAR TAREAS**

Al seleccionar CREAR TAREA, enviamos la id_proyecto del proyecto seleccionado anteriormente a la tarea (debido a que dicha tarea debe ir vinculada a un proyecto). Desde ahí, deberá llenar el formulario. El sistema comprobará que todos los datos hayan sido seleccionados o rellenados. En caso de haber algún vació, se enviará y mostrará un mensaje de error en la vista.
Si los datos introducidos son válidos y correctos, la tarea se creará, y se mostrará el mensaje de éxito.
Desde el mismo formulario puede continuar creando, o clique en salir para volver a la vista de TAREAS.

**EDITAR TAREAS**

Para editar una tarea, debe clicar el icono (i) que encontrará en la parte inferior izquierda en cada tarjeta de tarea. Al hacerlo, la id_tarea de la tarea será enviada a la vista de EDITAR TAREA, que recibe la id, coge la tarea de la BD con misma ID, y carga sus datos.
Igual que anteriormente, el sistema comprueba que no deje ningún campo vacio. Al estar editando, si se deja vacio no se tendrá en cuenta y se ignorará.

Al clicar guardar, se realiza un UPDATE a la base de datos mediante una petición PUT a la ruta de actualizar tarea.
Si por el contrario, quiere desactivarla, haga clic en eliminar tarea. Esto pondrá su activo a 0, y a la hora de cargar tareas no será tomada en cuenta.
Igual que en tareas, si accede por caché a una vista anterior de un proyecto guardado, y este está desactivado, no sucederá nada y se le redirigirá a la vista de proyectos.

Para acabar con la vista de tareas, al clicar VER GRÁFICOS nos redirigirá a la pantalla de Gráficos, los cuales están hechos con Charts.js, cuya documentación podréis encontrar [aquí](https://www.chartjs.org/docs/latest/).

Charts.js es una librería de Javascript que permite crear gráficos de forma clara y sencilla.
Para empezar, por controlador, enviamos a la vista la lista de tareas del proyecto, y la lista de Usuarios que forman parte de este mediante el uso de dos selects con eloquent, una que recoje todas las Tareas con id_proyecto igual a la id_proyecto pasada por la vista; y los usuarios que tengan id_user igual a la id_user de alguna tarea del proyecto.

Para crear los charts, necestiamos dos componentes:
* Data, que serán los datos que cargará el gráfico. En este tendremos que definir dos características:
* * labels, que corresponderán al nombre de cada valor que tendrá.
* * datasets, que incluyen el valor númerico de cada label. En este indicamos data, una lista que tendrá el valor de cada columna/punto/apartado; backgroundColor, que nos define el color de la columna; hoverOffset, que hará una pequeña animación.
* Chart, que tendrá la información del formato del gráfico. Para ello, le indicamos:
* * Type, el tipo de gráfico. Ej. Pie, bar, bubble...
* * Data, los datos que cargarán el gráfico.

Con esto, creamos 2 gráficos:
* Uno de tarta (Pie) que calcula sobre el total de tareas, la cantidad que hay de cada estado. Para ello:
* * Calculamos el número mediante la función getAllTasksStatus(), la cual recorre el array tasks, y mediante un switch va aumentando los valores de backlogTasks, todoTasks, inProgressTasks y doneTasks según el estado correspondiente.
* * Al realizarse el conteo, configuramos el data y lo inficamos en el chart que vincularemos al elemento HTML de id TaskChart.
* Luego, creamos uno de barras, el cual cargará tras seleccionar un usuario con tareas asignadas sus datos correspondientes.
**El selector en el HTML carga todos los usuarios que hemos pasado por Controlador. Cada option tiene un dataset id para poder identificar luego al usuario.
**Tras clicar el botón VER, ejecutamos loadChartByUser. Esta primero hará una lista, resultante de filtrar tasks según si la id_user de la tarea corresponde con la del usuario elegido.
**Luego, filtramos la cantidad de tareas por estado como hemos hecho en el gráfico anterior, con un switch.
**Creamos el data que usará el chart, y le ponemos las variables de cantidad de tareas por estado del usuario.
**Antes de crear el gráfico, debemos comprobar si hay algún gráfico ya creado. Charts.js permite reutilizar el elemento HTML donde hemos creado el gráfico, pero para ello, primero debemos borrar el anterior. Para ello, hacemos usersChart.destroy(). Si no hay nada, esta línea no hará nada.
**Luego, creamos nuestro chart de tipo BAR. Para personalizarlo un poco, podemos cambiar la dirección de las barras con options, esconder la leyenda...

De esta forma, es como podemos crear nuestros gráficos de barras.

***

## 4 | EDITAR PERFIL

Al hacer clic en el icono de PERFIL, en la parte superior derecha de la vista de proyectos, cargará la vista de usuario, la cual mostrará los datos guardados en el Auth/Sesión del usuario activo. 
La edición de dichos datos se rige igual que en el registro: los campos vacios, se ignoran. Si las contraseñas no són iguales, no se realiza el UPDATE. Si el nombre/email introducidos ya están registrados, se le avisa al usuario...
Si clica en CERRAR SESIÓN, se reinicia el Auth, vacia la sesión y vuelve a la pantalla de Login.

***

## 5 | MISCELÁNEA

Antes de acabar, recordar algunos datos importantes.

**MIDDLEWARE**

Las rutas están limitadas por Middleware. Si no se realiza un inicio de sesión, no se podrá acceder al resto de contenido. Si se intenta, se le redirigirá a la vista de Login.
Si introduce una ruta no válida, se le redirigirá a la pantalla de proyectos, y si no se ha iniciado sesión, a la de Login.

Si deja la sesión abierta, y intenta entrar a la pantalla de login, el sistema le redirigirá a la pantalla de proyectos.

Si intenta realizar cambios a proyectos/tareas desactivados, no podrá y se le redirigirá a la pantalla de proyectos/tareas respectivamente.

**CARGADO DE USUARIOS, ESTADOS Y TIPOS DE TAREA**

Dichos valores provienen de la BD. Són invocados via eloquent en el respectivo controlador, según la vista que los necesite (por ejemplo, los formularios de TAREAS), y luego sus valores són cargados como <select> (opciones seleccionables) para que el usuario pueda elegir.
Si se quieren añadir nuevos tipos de tarea, puede hacerlo añadiendolas a su BD personalizada.