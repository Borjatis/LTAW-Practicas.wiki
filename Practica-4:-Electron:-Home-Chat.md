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

El Home Super Chat se ha llevado a cabo con las herramientas aprendidas en CSAAI, se ha creado una página html, donde se configura la estructura y su correspondiente documento de estilo en css. En el html, se cargan el css, el index.js y el Chat_server.js.

Todos los documentos y imágenes necesarias para la visualización correcta de la pagina web, se encuentran en la carpeta [client](https://github.com/Borjatis/LTAW-Practicas/tree/main/P4/Home%20chat/client) dentro de la carpeta chat de la P4.


### Servidor web (back-end)

En un primer momento se dispone de dos archivos javascript, index.js y Chat_server.js. Primero se va a hablar del [Chat_server.js](https://github.com/Borjatis/LTAW-Practicas/blob/main/P4/Home%20chat/Chat_server.js), es muy parecido al hecho en la práctica anterior, la 3, pero añadiéndole algunos términos.

Lo primero que se hace en el código es requerir los módulos que vamos a utilizar: socket.io, http, express, colors(para el terminal) y fs, hasta aquí nada nuevo, requerimos el módulo electron, ip y process, para saber la información del sistema.  Después se define en una constante el puerto, siendo 9090, pero pudiéndose cambiar sin tener que tocar más código según las necesidades del usuario.

Al estar reciclando el chat, la mayoría del código ya esta explicado, va a funcionar desde el navegador como en la P3. Otras novedades respecto al código de la P3 son el uso de let win = null; para acceder a la ventana principal. Cada vez que queremos mandar información a la ventana principal usaremos una línea similar a la siguiente _win.webContents.send('print-users', counter)_. Sencillamente habrá que cambiar lo que queremos mandar, en este caso, buscamos mandar el número de usuarios por eso usamos la variable users. También mandaremos el mensaje de conexión de un nuevo cliente, los mensajes que escriba cada cliente y los avisos de desconexión. Cuando un cliente ejecuta en el chat web los comandos, no lo envíamos a la ventana principal, es una información que solo se le brinda al cliente que la requiere.

Se arranca electron, se configuran el largo y el ancho de la ventana principal de la aplicación y se le dan permisos a la aplicación.

Luego se obtiene la información del sistema y se configura el archivo html que tiene que abrirse cuando inicie la aplicación de electron. Se espera a que cargue la aplicación (a veces puede tardar unos segundos).

En cuanto al archivo [index.js](https://github.com/Borjatis/LTAW-Practicas/blob/main/P4/Home%20chat/index.js), primero se recuperan los elementos del html:

```javascript
     const node_v = document.getElementById("info1");
     const electron_v = document.getElementById("info2");
     const chrome_v = document.getElementById("info3");
     const arquitectura = document.getElementById("info4");
     const plataforma = document.getElementById("info5");
     const directorio = document.getElementById("info6");
     const info_users = document.getElementById("users");
     const display = document.getElementById("display");
     const button_test = document.getElementById("button_test");
     const dir_ip = document.getElementById("dir_ip");
     const qr = document.getElementById("qr");
```

Creamos el código QR, se extrae la información de arquitectura del sistema, plataforma, versiones... y imprimimos la url donde está el chat.

Mandamos a electron los datos que queremos que imprima, como es el caso del número de usuarios en el chat,y se imprimen los mensajes de los usuarios en el display de la aplicación. Además también se aplica el funcionamiento del botón de test que envía mensajes al proceso Chat Server.      
¡Estamos ready para chatear!


## Mejoras

Se han implementado ciertas mejoras en la realización de esta práctica, algunas visibles y otras no tanto. Entre las más importantes se encuentran el que se da más información de la requerida, además se proporciona un código qr con el módulo de npm qrcode, para poder escanearlo y acceder al chat web. 

Otra mejora ha sido empaquetar la app en los S.O. Linux y Windows. Gracias al package.son en mi carpeta P4 y un par de comandos se puede empaquetar en tu sistema, ya que con lo que pesa no es viable subir a github la app empaquetada. Si ejecutas estos dos comandos en el terminal ubicado en el Home Super Chat la aplicación se empaqueta fácilmente. 
```
npm i electron-builder --save-dev 
npm run dist
```

## Manual de Usuario

Para poner en marcha el Home Super Chat, lo primero que debes hacer es descargar en tu ordenador la carpeta [Chat]() ubicada en la carpeta P4.

Una vez descargada, abre un terminal localizado en la dirección donde has guardado la carpeta con los archivos del chat, y para que se instalen todos los módulos necesarios, ejecuta las instrucciones:

>npm install

>npm start

Una vez ya hayas hecho esto último, habrás arrancado el servidor del chat. ¡Ahora viene la chicha!

Abre un navegador, preferiblemente Mozilla Firefox, y busca la url localhost escribiendo cualquiera de estas dos opciones:

>127.0.0.1:9090/

>localhost:9090

Y Wuaaaaalaah !!! Bienvenido/a al Home Super Chat :wink: . Divierte chateando, eso sí recuerda avisar a tus amigos.     
Un saludo de tu colega Borja.


## Licencia

![](https://github.com/Borjatis/LTAW-Practicas/raw/main/P0/CC-BY-SA.png)
