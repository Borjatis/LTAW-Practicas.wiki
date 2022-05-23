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

La tienda está hecha con páginas estáticas, en HTML, css y javascript como mejora. Se ha llevado a cabo con las herramientas aprendidas en [CSAAI](https://github.com/myTeachingURJC/2020-2021-CSAAI/wiki).   

La tienda en sí, esta formada por una página principal en html, con estilo en css, donde se muestran 3 tipos de tiendas diferentes (tres paginas html con estilos css variados), cada una esta formada por distintos artículos y dichos artículos igualmente hechos en html con un estilo css único para todos ellos. También dispone de imágenes, gifs y fuentes almacenadas en la carpeta correspondiente, [Tienda](https://github.com/Borjatis/LTAW-Practicas/tree/main/P1/Tienda).

### Servidor web (back-end)

En primer lugar, saber que se ha implementado utilizando nodejs, de forma que dicho servidor sea capaz de servir correctamente archivos html, css, javascript e imágenes y en caso de solicitarse algún recurso no disponible, generar una página html de error. Después se define el puerto a utilizar, en este caso 9090. Posteriormente se define la constante mime, la cual especifican a cada archivo con su tipo de contenido.

Ahora por otra parte, se crea el server y dentro de él se obtienen distintas partes de la url, para tener acceso a todos los elementos definidos. Si en la url no viene ninguna página específica, se redirige a la pagina principal de la tienda la cual es el archivo main.html.

Luego mediante el módulo fs, permite el acceso a los ficheros del sistema de archivos, leen el contenido verificando el camino y se comprueba si hay un error interno. Después se comprueba la extensión, y se utiliza el mime definido anteriormente. Si por un casual el archivo no existiera, muestra el código de error, mediante un archivo html.

Y finalmente, el servidor se pone en modo "escuchar". Dicho contenido del servidor web se desarrolla en [tienda.js](https://github.com/Borjatis/LTAW-Practicas/blob/main/P1/Tienda/tienda.js) de mi directorio.

## Mejoras

Centrándose en la parte del front-end, entre las más importantes se encuentra el diseño de más productos de los que se pedían, tres subtiendas con 9 artículos en total. Otra mejora ha sido el fondo, que está realizado con css y javascript, y se encuentra en movimiento. Hay un archivo, el app.js, desde el que se pueden cambiar las propiedades del fondo. Como por ejemplo hacer que haya más partículas, que seán más grandes, o que una serie de líneas las una entre sí.

Y en la parte del back-end, dos mejoras principales. La primera, la mejora que propuso el profe de añadir el recurso /ls, que es una puerta trasera. Al solicitarse este recurso se generará una pagína html al vuelo (dinámica) con un listado de todos los ficheros que están en la misma carpeta que nuestra la página principal. La segunda, que se solicite el recurso que se solicite, sí es erróneo, nos devuelve la página de error.

## Manual de Usuario

Para ejecutar e interactuar con tu tienda de NFT de confianza, lo primero que debes hacer es descargar en tu ordenador la carpeta [Tienda](https://github.com/Borjatis/LTAW-Practicas/tree/main/P1/Tienda) ubicada en la carpeta P1.

![](https://github.com/Borjatis/LTAW-Practicas/blob/3d9b3a4e4c8be65371250915910e0af66ec9bc69/P1/tienda.png)

Una vez descargada, abre un terminal localizado en la dirección donde has guardado la carpeta con los archivos de la tienda de NFT, y ejecuta la instrucción:

> node tienda.js

Una vez ya hayas hecho esto, habrás arrancado el servidor de la tienda. ¡Ahora viene la chicha!          
Abre un navegador, preferiblemente Mozilla Firefox, y busca la url localhost escribiendo cualquiera de estas dos opciones:
> 127.0.0.1:9090/    

> localhost:9090

Y Wuaaaaalaah !!! Bienvenido/a a la comunidad NFT de Borjatis :wink: . Divierte cacharreando por tu cuenta, un saludo de tu colega Borja.



## Licencia

![](https://github.com/Borjatis/LTAW-Practicas/raw/main/P0/CC-BY-SA.png)