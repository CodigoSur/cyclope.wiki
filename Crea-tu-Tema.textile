Para crear un nuevo tema local, debemos elejir primero qué tema de Cyclope deseamos utilizar como base.

Para verlos en acción podemos hacerlo activando el sitio de demostración (ver la "guía de instalación(guía de instalación)":http://cyclope.codigosur.org/category/guia-de-instalacion/).

Ingresando en _Configuración Global_ -- _Configuración del Sitio_ veremos que podemos modificar el _Tema_ elejido para nuestro sitio. Cambiamos la selección, grabamos y visitamos la URL del sitio para ver los resultados; repetimos el proceso para cada tema que deseemos probar.

Una vez que lo hemos elejido, deberemos copiar los archivos del tema a la carpeta de nuestro proyecto.

Los temas se componen de templates HTML, hojas de estilo CSS y sus imágenes asociadas.

Supondremos para esta guía que tenemos el entorno virtual de cyclope instalado en */opt/cyclope_workenv* y que el proyecto de nuestro sitio web se encuentra en */var/www/misitio.com/cyclope_project*. Si en tu caso se encuentran ubicados en otro lado, deberás reemplazar las rutas que se mencionen por las que correspondan a tu configuración. Si aún no has creado el proyecto, quizás necesites primero visitar la "guía correspondiente(iniciar tu sitio propio)":http://cyclope.codigosur.org/article/para-iniciar-tu-propio-sitio/.


Tomemos por caso que el tema de base elegido es Neutrona y que nuestro tema propio lo llamaremos Tema Local.

Nos ubicaremos en la raíz de nuestro proyecto:

bc. $ cd /var/www/misitio.com/cyclope_project

Crearemos  las carpetas que alojarán los templates de nuestro tema propio:

bc. $ mkdir -p templates/cyclope/themes

Crearemos un archivo que permitirá a Cyclope encontrar los temas que agreguemos:

bc. $ touch templates/cyclope/themes/__init__.py

Lo siguiente será copiar los templates de Neutrona para poder usarlos de base

bc. $ cp -a /opt/cyclope_workenv/src/cyclope/cyclope/templates/cyclope/themes/neutrona templates/cyclope/themes/tema_local

Ahora tenemos una copia de Neutrona en templates/cyclope/themes/tema_local.

Nos ubicamos en esa carpeta

bc. $ cd templates/cyclope/themes/tema_local

Allí veremos que hay una serie de archivos html que componen los templates del tema y un archivo que contiene la configuración. Lo editaremos para ponerle el nuevo nombre al tema (en el ejemplo utilizamos gedit, puedes usar tu editor habitual):

bc. $ gedit __init__.py

Buscaremos la línea que dice:

bc. verbose_name = _('Neutrona')

y la reemplazaremos por:

bc. verbose_name = _('Tema local')

Guardamos el archivo y lo cerramos.

El último paso será copiar los archivos de estilo e imágenes de Neutrona.
Nos ubicamos nuevamente en la base de nuestro proyecto

bc. $ cd /var/www/misitio.com/cyclope_project

Creamos la carpeta contenedora

bc. $ mkdir media/local_themes

Y copiamos los archivos de Neutrona

bc. $ cp -a /opt/cyclope_workenv/src/cyclope/cyclope/media/themes/neutrona media/local_themes/tema_local

Por último necesitamos modificar el archivo de configuración de nuestro proyecto para decirle a Cyclope donde se encuentran nuestros temas locales.

Ubicados en la raíz del proyecto editamos:

bc. $ gedit settings.py

Y buscamos las líneas:

bc. #CYCLOPE_LOCAL_THEMES_DIR = os.path.join(CYCLOPE_PROJECT_PATH, 'templates/cyclope/themes/')
 #CYCLOPE_LOCAL_THEMES_MEDIA_PREFIX = '/media/local_themes/'

Y las descomentamos borrando el caracter "#" que figura al comienzo de cada línea.

Grabamos y cerramos el archivo.

Con esto ya tenemos un nuevo tema con el nombre Tema Local basado en Neutrona que podremos modificar según nuestra necesidad.

Si corremos el servidor de desarrollo (siempre teniendo el entorno virtual activado), podremos ver en _Configuración Global -> Configuración del sitio_ que en el menú desplegable de temas aparecerá el que acabamos de agregar.

En otro tutorial explicaremos el funcionamiento básico de los templates que componen un tema, pero como para empezar a experimentar, te sugerimos abrir y modificar los archivos de estilo que se encuentran en:

bc. media/local_themes/tema_local/css/

Como siempre, esperamos sus comentarios para mejorar las guías de Cyclope!
