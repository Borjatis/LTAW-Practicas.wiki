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

La tienda está hecha con páginas estáticas, en HTML, javascript y css como mejora. Se ha llevado a cabo con las herramientas aprendidas en [CSAAI](https://github.com/myTeachingURJC/2020-2021-CSAAI/wiki).   

La tienda en sí, esta formada por una página principal en html, con estilo en css, donde se muestran una tienda formada por cuatro distintos artículos y dichos artículos igualmente hechos en html con un estilo css único para todos ellos. Todos los documentos complementarios se encuentran almacenados en la carpeta correspondiente, [Tienda Mejorada](https://github.com/Borjatis/LTAW-Practicas/tree/main/P2/Tienda%20mejorada).


### Servidor web (back-end)

En este aspecto, para programar el servidor web se ha utilizado nodejs. Se parece a la P1, solo que esta tienda nos brinda páginas dinámicas. Se tiene una identificación con login, carrito de la compra, procesamiento de compra... Todo ello implementado con javascript utilizando formularios, peticiones ajax, y json. Primero se requieren los módulos necesarios.

Después se define la constante mime para poder manejar,css ,json , imágenes...Luego para acomodar al usar el código, se lee con fs cada html y se convierte en constante. Se leen los productos y sus atributos del fichero json. Se crean una lista de usuarios registrados y otra de los productos disponibles. Posteriormente se compone una función para asignar la cookie del usuario, otra para el carro parecida a la anterior y una para obtener la pagina del producto.

A continuación se crea el servidor, ya explicado en la [práctica anterior](https://github.com/Borjatis/LTAW-Practicas/wiki/Pr%C3%A1ctica-1:-Node.js:-Tienda-B%C3%A1sica) de otra manera, luego se introducen las paginas de los distintos productos y como se añadirían al carrito, siempre si esta registrado uno. Todo esto lleva al formulario de registro _"login"_, en el cual se procesa la respuesta, la bienvenida, se asigna la cookie y la pagina web. Después procesa el acceso y formulario a la hora de comprar los productos, actualizando el stock de los productos.

Para terminar se procesa la barra de búsqueda con autocompletado y el servidor se pone en modo "escuchar". Dicho contenido del servidor web se desarrolla en [tienda.js](https://github.com/Borjatis/LTAW-Practicas/blob/main/P2/Tienda%20mejorada/tienda.js) de mi directorio.


## Mejoras

Se han implementado ciertas mejoras en la realización de esta práctica, algunas visibles y otras no tanto. Entre ellas se encuentra el stock de los diferentes productos, se actualiza en la base de datos después de realizar una compra y la creación de un nuevo registro json con el inventario de la tienda para ver las modificaciones que se han realizado tras hacer un pedido respecto al registro original.

## Manual de Usuario

Para ejecutar e interactuar con tu super tienda de NFT de confianza, lo primero que debes hacer es descargar en tu ordenador la carpeta [Tienda mejorada](https://github.com/Borjatis/LTAW-Practicas/tree/main/P2/Tienda%20mejorada) ubicada en la carpeta P2.

Una vez descargada, abre un terminal localizado en la dirección donde has guardado la carpeta con los archivos de la super tienda de NFT, y ejecuta la instrucción:

> node tienda.js

Una vez ya hayas hecho esto, habrás arrancado el servidor de la tienda. ¡Ahora viene la chicha!          
Abre un navegador, preferiblemente Mozilla Firefox, y busca la url localhost escribiendo cualquiera de estas dos opciones:
> 127.0.0.1:9090/    

> localhost:9090

Y Wuaaaaalaah !!! Bienvenido/a a la super comunidad NFT de Borjatis :wink: . Divierte cacharreando por tu cuenta, un saludo de tu colega Borja.


## Licencia

![](https://github.com/Borjatis/LTAW-Practicas/raw/main/P0/CC-BY-SA.png)