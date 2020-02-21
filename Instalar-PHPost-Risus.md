# Instalar PHPost Risus
En esta guía vamos a ver dos formas de instalar el script en su última versión.

## Instalación por primera vez.
Si es la primera vez que va a utilizar nuestro software, debe seguir las siguientes instrucciones para lograr crear un sitio con PHPost.

## Paso 0: Descargar el script.
Debe descargar el script desde [aquí](https://github.com/isidromlc/PHPost/archive/master.zip).

## Paso 1: Crear la base de datos
Antes que nada debe crear la base de datos que será utilizada para su sitio web, la forma de crear una base de datos depende del proveedor donde contrató su servicio de hosting, le recomendamos que si no sabe cómo hacerlo, pida soporte a su proveedor.

[Aquí](https://www.youtube.com/watch?v=0NoflLLymwk) puede ver un video de cómo crear una base de datos con cPanel.

## Paso 2: Subir los archivos a su servidor
Descomprima el paquete phpost_risus.zip, suba el contenido de esa carpeta al directorio principal de su servidor (public_html, htdocs, www) puede variar dependiendo el proveedor. Debe utilizar un cliente FTP para poder hacer esto.

Los datos de acceso FTP le deben ser entregados por su proveedor de hosting al momento de contratar un servicio, si no los ha recibido póngase en contacto con ellos.

## Paso 3: Permisos de Archivos
Es necesario establecer permisos CHMOD a ciertos archivos.

Para aplicar un permiso a un archivo determinado en el FTP solo tenemos que hacer clic -> Botón Derecho -> Permisos CHMOD (Dependiendo del FTP se llama de otra forma)

En la imagen de abajo podemos ver como se dan los permisos chmod en Filezilla.

![](https://i.imgur.com/DH81b.jpg)

Esta es la lista archivos y los permisos CHMOD que deben tener:

* /cache/ : 777
* /files/avatar/ : 777
* /files/uploads/ : 777
* /config.inc.php : 666

## Paso 4: Instalación
Ingrese desde su navegador a la dirección URL de su sitio, el script automáticamente lo enviará al instalador.

_Siga las instrucciones de instalación y en menos de 5 minutos tendrá su sitio con PHPost._

_Nota: Recuerde eliminar o renombrar la carpeta **install**, aunque en esta versión no es posible saltar la protección, es preferible no tenerla._

## Paso 5: Disfrutar de PHPost Risus
Sólo debe iniciar sesión para comenzar a administrar su sitio, recuerde visitar [el foro](https://phpost.net/foro/) si necesita ayuda, modificaciones, temas, etc. Siempre habrá alguien dispuesto a ayudar con sus dudas.

_Dudas o comentarios se aceptan en el [foro](https://phpost.net/foro/)._

## Instalar en un sitio existente
Para saber como actualizar su sitio web por favor lea la siguiente guía: [Actualizar PHPost 1.5.x a Risus](https://github.com/isidromlc/PHPost/wiki/Actualizar-PHPost-1.5.x-a-Risus)

_Fuente: https://www.phpost.net/docs/guide/topics/install-phpost-risus.html_