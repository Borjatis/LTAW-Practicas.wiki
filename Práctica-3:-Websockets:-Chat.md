![](https://github.com/Borjatis/LTAW-Practicas/raw/main/P0/portada_wiki.png)

## Índice

* [Documentación Técnica](#Documentación-Técnica) 
  - [Pagina web (front-end)](#Pagina-web-(front-end))
  - [Servidor web (back-end)](#Servidor-web-(back-end))
* [Mejoras](#Mejoras)
* [Manual de Usuario](#Manual-de-Usuario)
* [Licencia](#Licencia)

## Documentación Técnica

### Pagina web (front-end)

El Super chat se ha llevado a cabo con las herramientas aprendidas en CSAAI, se ha creado una página html, con su correspondiente documento de estilo en css.   

Todos los documentos, imágenes y melodías necesarias para la visualización y audición correcta de la pagina web, se encuentran en la carpeta [client](https://github.com/Borjatis/LTAW-Practicas/tree/main/P3/Chat/client) dentro de la carpeta chat de la P3.

### Servidor web (back-end)

Para programar el servidor web se ha utilizado nodejs. Hay un cliente y un servidor. Se va a explicar el archivo relativo al server "[chat-server.js](https://github.com/Borjatis/LTAW-Practicas/blob/main/P3/Chat/Chat_server.js)", ya que es el más complejo. Lo primero que se hace en el código es requerir las dependencias que vamos a utilizar: socket.io, http, express, colors(para el terminal) y fs. Después se define en una constante el puerto, siendo 9090, pero pudiéndose cambiar sin tener que tocar más código según las necesidades del usuario.

Una vez se tiene todo requerido, se introducen unas constantes que nos harán falta después, como son el número de usuarios conectados al chat, un mensaje de bienvenida...,y se crea la app web, el server y el servidor de websockets. Posteriormente se definen los puntos de entrada de la aplicación web, se permite el envió de la biblioteca socket.io de servidor a cliente y se gestionan dichos sockets.io.  
        
En primer lugar, se inicia la conexión, aumentando el número de usuarios por cada nueva conexión, y dándole la bienvenida a cada usuario. Avisa al resto de usuarios, si los hubiera, que alguien ha entrado en la sala. En segundo lugar, se define también el evento de desconexión, que avisa que un usuario ha abandonado la sesión y reduce el número de usuarios por cada nueva desconexión.

Ahora se define para reenviar todos los mensajes a los clientes conectados. Y se especifica que cuando el mensaje empieza por **"/"**, es porque el usuario desea visualizar la lista de comandos disponibles. Los cuales son: **/help** (ayuda al usuario), **/list** (número de usuarios en el chat), **/hello** (saludo del servidor), **/date** (fecha actual) y **/music** (reproducir música de fondo). En caso de que el mensaje no empiece por esto, se envían los mensajes con normalidad. Para la fecha (/date) se ha utilizado el método Date de Javascript. Por último, se lanza el servidor http, y ¡Estamos ready para chatear!

## Mejoras

Se han implementado ciertas mejoras en la realización de esta práctica, algunas visibles y otras no tanto. Las principales son:     
* Cuando un usuario recibe un mensaje, se reproduce un sonido a modo de notificación, así que asegúrate de tener los permisos de sonido activados en tu navegador. 
* Al introducir el comando **"/music"** el usuario disfrutará de música de fondo, lo mismo te digo que para el sonido de notificación ¡Los permisos de sonido!.
* Añadida la funcionalidad _Un usuario está escribiendo..._ , es decir, cuando un usuario empieza a escribir, aparece en el chat de los demás clientes el mensaje _Un usuario está escribiendo..._
* Si se introduce un comando incorrecto, se avisa con un mensaje de error.
* Si un usuario entra o abandona el chat, se avisa a los demás usuarios, en caso de haberlos, por medio de un mensaje.

## Manual de Usuario

Para poner en marcha el Super Chat, lo primero que debes hacer es descargar en tu ordenador la carpeta [Chat](https://github.com/Borjatis/LTAW-Practicas/tree/main/P3/Chat) ubicada en la carpeta P3.

![](https://github.com/Borjatis/LTAW-Practicas/blob/main/P3/chat.png)

Una vez descargada, abre un terminal localizado en la dirección donde has guardado la carpeta con los archivos del chat, y para que se instalen todos los módulos necesarios, ejecuta las instrucciones:

> npm install

> node chat-server.js

Una vez ya hayas hecho esto último, habrás arrancado el servidor del chat. ¡Ahora viene la chicha!

Abre un navegador, preferiblemente Mozilla Firefox, y busca la url localhost escribiendo cualquiera de estas dos opciones:

> 127.0.0.1:9090/

> localhost:9090

Y Wuaaaaalaah !!! Bienvenido/a al Super Chat :wink: . Divierte chateando, eso sí recuerda avisar a tus amigos.     
Un saludo de tu colega Borja.


## Licencia

![](https://github.com/Borjatis/LTAW-Practicas/raw/main/P0/CC-BY-SA.png)
