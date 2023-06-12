- <a href="https://github.com/EnzoDtoste">Enzo Rojas D´Toste</a>
- <a href="https://github.com/DanielAbadF">Daniel Abad Fundora</a>

Este proyecto tiene como objetivo implementar un pequeño servidor web que permita la transferencia de archivos desde un servidor a un cliente.
Al ejecutarlo se le puede especificar el puerto y el root del servidor, en caso de omitirlos se pone el puerto 8080 y el root path.

Un cliente puede realizar las siguientes acciones:
* Descargar un archivo del servidor.
* Listar los archivos del directorio actual, con sus respectivos nombre, tamaño y última fecha de modificación, y ordenarlos por cualquiera de estos campos, al ordenar siempre se hace agrupando por carpetas y archivos para una mejor experiencia de navegación.  
* Cambiar de directorio, tanto al directorio padre como a un directorio hijo.


El protocolo de comunicación es el HTTP, por lo que el servidor recibe una solicitud HTTP y envía una respuesta HTTP.
Este protocolo se basa en el intercambio de mensajes entre el cliente y el servidor, donde cada mensaje tiene un formato
específico.

## Detalles de Implementación

El flujo de los datos comienza en el método `main` que se encarga de definir el puerto y el root del servidor; luego se inicializa el servidor en el puerto especificado y comienza el ciclo principal en el que se crean los hilos y se manejan las peticiones a través del método `handle_client`.

### Mensaje de solicitud

El mensaje de solicitud tiene el siguiente formato:

```
<method> <path> <version>
<headers>
```

Donde:

* `<method>`: es el método de la solicitud, debe estar en formato GET.
* `<path>`: es la dirección de la ubicación a la que se desea acceder o del archivo a descargar.
* `<version>`: es la versión del protocolo, debe estar en formato HTTP/1.1.
* `<headers>`: son los headers de la solicitud.

### Respuestas

Luego de realizar alguna operación se envía una respuesta Http con código de estado `200 OK`, con header  `Content-Length` y el contenido es el texto en formato html con css, o el archivo que se desea descargar.

En caso de no existir el archivo o carpeta, o no se tiene permisos de lectura para ese directorio, se enviará una repuesta html donde el contenido será una explicación del error ocurrido.  

### Múltiples Clientes

El servidor puede manejar múltiples clientes de forma concurrente, para esto
se crean hilos que se encargan de manejar a cada petición, esto ocurre en el método `main`.
