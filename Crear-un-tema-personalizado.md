Crear un tema nuevo en CyclopeCMS es bastante fácil. Sin embargo, requerirá que personalices tanto el html como el css para lograr la apariencia deseada. CyclopeCMS asume que diseñarás tu mismx tu propio tema. 

### Paso 1

Primero necesitamos modificar el archivo de configuración de nuestro proyecto para decirle a CyclopeCMS donde se encuentran nuestros temas. Esta configuración la encontraremos en el archivo settings.py en la raíz de nuestro proyecto. 

Debemos buscar las líneas:

    #CYCLOPE_LOCAL_THEMES_DIR = os.path.join(CYCLOPE_PROJECT_PATH, 'templates/cyclope/....../')``
    #CYCLOPE_LOCAL_THEMES_MEDIA_PREFIX = '/media/........../'

Y las descomentamos borrando el caracter “#” que figura al comienzo de cada línea.

Grabamos y cerramos el archivo.

### Paso 2

Los temas serán guardados en nuestro proyecto según la ruta (path) que definimos en el paso anterior. Por lo tanto la idea es clonar el tema base para a partir de ahí modificarlo según nuestros requerimientos.

1. Descarga el tema custom_theme de [aquí](https://github.com/CodigoSur/cyclope_custom_theme/archive/master.zip).
1. Dentro del sitio de tu proyecto ('tudominio.org/cyclope_project') copia el archivo settings.py y las carpetas 'templates' y 'static' con todo su contenido.

### Paso 3

Ahora puedes agregar tu tema al repositorio Git. Es importante que forcemos el 'git add' de 'static', ya que está ignorado y de lo contrario no funcionará.

``git add -f static/custom_themes``

``git add -f templates``

``git commit -m "agregado el tema"``

Luego entra CyclopeCMS y en Dashboard > Diseño seleccionar el nuevo tema.

Enjoy :)

Algunas cosas importantes:

* La carpeta 'custom' contiene el html del Tema
* La carpeta 'custom_themes' contiene el css vacío del Tema

Si cambias el nombre de las carpetas "custom", asegúrate de cambiar también la ruta del css en el base.html