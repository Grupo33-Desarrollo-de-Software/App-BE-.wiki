
***

El trabajo práctico final consta de la realización de una aplicación que permita mantener información relacionada a álbumes, dándole la posibilidad al usuario de indicar aquellos álbumes que desearía escuchar, y de calificar aquellos que haya escuchado. 

La aplicación interactuará con una API (https://www.last.fm/api/intro) para obtener la información de álbumes que posteriormente será almacenada en una base de datos interna. A continuación se describen los requerimientos funcionales necesarios que la aplicación debe 
satisfacer:
- **Administración de usuarios**

La aplicación deberá permitir administrar usuarios. Deberá tener al menos un usuario con rol administrador el cual podrá registrar nuevos usuarios,       así como eliminar usuarios existentes y visualizar todos los datos del resto de los usuarios. Por cada usuario se deberá almacenar un nombre de usuario, así como su nombre completo real, una contraseña y una foto de perfil. Cada usuario únicamente podrá administrar sus propios datos, y a excepción del administrador, un usuario solamente podrá visualizar el nombre del resto de los usuarios.

- **Flujo general**

Cuando la aplicación es utilizada deberá solicitar el ingreso del nombre de usuario y la contraseña para poder acceder a las funcionalidades que brinda. Una vez que hayan ingresado, los usuarios deberán disponer de herramientas que les permitan buscar álbumes mínimamente a través de su título y su género. Para realizar dichas búsquedas se utilizará una API externa dando la aplicación la posibilidad de persistir los datos de manera interna en la base de datos. Por cada álbum, mínimamente se deberá persistir el título, género, fecha de lanzamiento, duración, artista, artistas invitados, foto de portada, país de origen y calificación en LastFM.

- **Lista de seguimiento**

Se le deberá permitir a los usuarios mantener una lista de seguimiento sobre aquellos álbumes que desean recibir notificaciones. Cuando un álbum entra en la lista, cualquier cambio en el álbum de tipo trascendental será notificado al usuario. Los cambios mínimos a notificar son: cambio de estado del álbum (en el aire, muy pronto) y lanzamiento de nuevo álbum, pero se pueden agregar cualquiera que se consideren necesarios. El sistema buscará periódicamente dichos cambios y notificará al usuario de los resultados.
Además de poder agregar álbumes de la lista de seguimiento deberán poder eliminarse de la misma.

- **Notificaciones**

Las notificaciones que recibirá el usuario se deberán manifestar de dos maneras diferentes:
  1. Se deberá mostrar en un área de notificación en pantalla principal, la información de 
    las notificaciones de la última semana. Manteniendo el estado leída / no leída de 
    manera correcta.
  2. Se deberá enviar un mail al usuario manifestando la situación.
El usuario en la configuración de su perfil podrá seleccionar que tipo de notificación quiere
recibir.

- **Calificación**

Los usuarios deberán poder calificar cualquier álbum con una calificación del 1 al 5, y opcionalmente deberán poner comentarios acerca de la calificación. Tanto la calificación como los comentarios deberán ser visibles solamente para el usuario y podrán ser editados.

- **Usuario administrador**

En el caso del usuario administrador, además de las funcionalidades anteriores, podrá acceder a una funcionalidad que le permita administrar los usuarios tal como fue descripto con anterioridad.

- **Monitoreo**

El usuario administrador podrá acceder al panel de monitoreo de la API en donde se visualizarán datos estadísticos de accesos realizados a la API como ser cantidad de accesos, tiempos promedio de acceso, cantidad de errores, etc; con el objetivo de controlar y verificar el correcto funcionamiento del acceso a la API. 
La aplicación deberá contener una bitácora de monitoreo (archivo de log), que permita hacer diagnósticos ante la ocurrencia de errores.


***



