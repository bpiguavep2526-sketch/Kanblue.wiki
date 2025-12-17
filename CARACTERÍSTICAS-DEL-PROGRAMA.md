## **¿QUE ÉS KANBLUE?**

Kanblue es nuestra aplicación para gestión de proyectos.
En ella, equipos pueden crear y gestionar proyectos en estilo Kanban, asignando usuarios, tipos de tarea, estados....

<img width="auto" height="300" alt="image" src="https://github.com/user-attachments/assets/1d008f5f-42e8-4ed2-9135-3dcadbcecfb6" />

Esta captura, representativa de la sección de tareas en tipo Kanban, no es mas que una de las muchas que forman nuestra aplicación, la cual esperamos sea sencilla y fácil de entender y emplear para cualquier persona.

A continuación, iremos tratando parte por parte como utilizar cada apartado.

***

## **1 | REGISTRO**

Para poder empezar a utilizar nuestra aplicación, debe crear una cuenta de usuario.
Para ello, disponemos de un formulario de registro.

<img width="auto" height="300" alt="image" src="https://github.com/user-attachments/assets/2a0c680b-a1d6-414b-a424-adcd7fcb5f68" />


En esta pantalla, el usuario debe escribir en 4 campos:
- Email
- Username (Nombre de usuario)
- Contraseña
- Confirmar Contraseña

Esta pantalla tiene varios filtros de error:
- Recuerde escribir todos los campos.
- Las contraseñas deben de ser iguales.
- El email y el nombre no deben estar ya registrados.

Con todo esto, usted podrá registrarse en nuestra plataforma, y comenzar a utilizarla.

***

## **2 | LOGIN**

En LOGIN, usted podrá iniciar sesión con su perfil para así acceder a las características de nuestra aplicación.

<img width="auto" height="300" alt="image" src="https://github.com/user-attachments/assets/75fafcaa-efc2-48a5-b8af-aea7183fb970" />

El formulario es bastante sencillo. Basta con introducir su nombre de cuenta y su contraseña.

El sistema comprobará que los datos adjuntos sean válidos, en caso contrario no podrá iniciar sesión.


***

## **3 | PANTALLA PRINCIPAL - PROYECTOS**

Una vez iniciado sesión, veremos la lista de proyectos. En esta, aparecerán aquellos proyectos activos que hayamos creado nosotros, o tengamos una tarea adjunta.

<img width="auto" height="300" alt="image" src="https://github.com/user-attachments/assets/11f3824a-252c-4940-9641-92f4928704c9" />

Para CREAR UN PROYECTO, haga clic en el botón de CREAR PROYECTO.
A continuación, introduzca el nombre y descripción de este. El sistema no le dejará crearlo si algún campo está vacio.

<img width="auto" height="300" alt="image" src="https://github.com/user-attachments/assets/591779f2-28e0-447e-bee7-c481e0e859dd" />

Dichos proyectos aparecerán con este aspecto de carpeta, y mostrará su título y su descripción.

Si tu eres el propietario del proyecto, a la derecha del título aparecerá un botón de editar.

<img width="auto" height="300" alt="image" src="https://github.com/user-attachments/assets/a6a8c2fe-b1da-4c28-a524-6cbc52a3ec5e" />

Al seleccionar dicho icono, podrás editar los detalles del proyecto.

Si dejas algún campo en blanco, no te preocupes, el sistema lo omitirá y no te lo sobrescribirá.

Por otro lado, puedes darle a eliminar para borrar el proyecto.

**IMPORTANTE**! Eliminar no borra el proyecto de la Base de Datos, solo la desactiva (cambiando el valor de su campo activo a 0), haciendo que el sistema no la lea.

Para acceder a las tareas del proyecto, haga clic en ABRIR PROYECTO.

***

## **4 | TAREAS**

En TAREAS podrás visualizar y controlar las tareas existentes sobre tu proyecto.
Al acceder, veras una tabla al estilo KANBAN.

<img width="auto" height="300" alt="image" src="https://github.com/user-attachments/assets/a846be15-c2bc-4cd7-a6dc-ddadf10a8fb7" />

- ¿Qué es Kanban? Es una metodologia de gestión de equipos visual. Los integrantes definen las tareas necesarias a hacer, y van desplazandolas entre las diferentes columnas según el estado/progreso que lleven. Esto permite visualizar el flujo de trabajo, la cantidad de recursos disponibles y el progreso del proyecto.

Las tareas se verán mostradas en formato de estas tarjetas, que mostrarán título, descripción, usuario asignado y clase.

Para crear tareas, basta con seleccionar CREAR TAREA.
Navegará al formulario de creación de tareas, donde deberá especificar el título, usuario, descripción, tipo y estado.
Al clicar guardar, la tarea se registrará, y el formulario se reiniciará para que usted pueda crear una nueva tarea.

Para editar una tarea existente, haga clic en el botón azul de información (i), que encontrará en la parte inferior izquierda de la tarjeta.
Al hacerlo, cargarán los datos existentes de esta. Puede modificarlos como vea oportuno.
Si deja algún campo vacío, el sistema no lo guardará.

Para DESACTIVAR una tarea, puede hacerlo desde el mismo menú de edición de TAREAS.

Por último, recalcar que las tareas son arrastrables entre columnas. Al hacerlo, el estado de esta se actualizará a la de la columna indicada.
Si una tarea esta en estado DONE (ACABADO), no será arrastrable.

***

## **5 | PERFIL DE USUARIO**

Por último, si lo desea puede editar su perfil.

<img width="auto" height="300" alt="image" src="https://github.com/user-attachments/assets/23a66699-9477-4292-84c7-0b705681fc73" />


Desde la vista de proyectos, en la esquina superior derecha, verá un icono de usuario. Clique, y accederá a los datos de su perfil.
Desde aquí podrá cerrar sesión, y modificar sus detalles.

La modificación de perfil de usuario sigue las mismas directrices que el registro: asegurese de llenar todos los campos si desea editar, si algun campo está vacio, no será tomado en cuenta. Las contraseñas deben ser identicas en caso de quererse cambiar, y el nombre y email que desee editar a uno nuevo, no debe estar registrado previamente.

Recuerdo, cierre sesión antes de cerrar la página. Sino, al acceder será redirigido a la vista de proyectos (o hasta que su sesión activa expire.)

***

## **6 | GRÁFICOS DE TAREAS**

<img width="auto" height="300" alt="image" src="https://github.com/user-attachments/assets/2489e513-c151-4d6b-bca6-d638380480b2" />


Como adición extra a la pantala de tareas, encontramos la pantalla de gráficos, la cual muestra:

- Un primer gráfico que indica sobre el total de tareas la cantidad que hay en cada estado. Clicando en el estado superior, podemos ocultar o mostrar variables.
- Un segundo gráfico que parte de un selector. Dicho selector, que solo contendrá los usuarios que tengan tareas en el proyecto,  puede mostrar la cantidad de tareas y sus estados que tiene cada usuario asignadas.



