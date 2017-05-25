Crear un tema nuevo en CyclopeCMS es bastante fácil. Sin embargo, requerirá que personalices tanto el html como el css para lograr la apariencia deseada. CyclopeCMS asume que diseñarás tu mismx tu propio tema. 

Para esto hemos realizado un Custom Theme o Tema Personalizado que nos servirá de base para arrancar a diseñar nuestro propio tema. 

### Paso 1

La idea es clonar el tema base para a partir de ahí modificarlo según nuestros requerimientos.

1. Descarga el tema custom_theme de [aquí](https://github.com/CodigoSur/cyclope_custom_theme/archive/master.zip).
1. Dentro del sitio de su proyecto ('tudominio.org/cyclope_project') copia las carpetas `templates` y `static` con todo su contenido.
3. Agrega al settings.py 
  ```# Cyclope settings
CYCLOPE_LOCAL_THEMES_DIR = os.path.join(CYCLOPE_PROJECT_PATH, 'templates/cyclope/themes/')
CYCLOPE_LOCAL_THEMES_MEDIA_PREFIX = '/static/custom_themes/'
```

### Paso 2

Si tienes el directorio del proyecto (tu sitio) indexado en Git, puedes agregar tu tema al repositorio. Es importante que forcemos el 'git add' de 'static', ya que está ignorado y de lo contrario no funcionará.

`git add -f static/custom_themes`

`git add -f templates`

`git commit -m "agregado el tema"`

Luego entra CyclopeCMS y en Dashboard > Diseño seleccionar el nuevo tema.

Enjoy :)

## Algunas cosas importantes:

* La carpeta 'custom' contiene el html del Tema: Si quieres cambiar la grilla o cualquier elemento HTML debes modificar los templates del Tema. Si quieres agregar nuevos templates y layouts puedes hacerlo desde el archivo `__init__.py` del tema.

* La carpeta 'custom_themes' contiene el css vacío del Tema llamado `cyclope.css`. Puedes escribir tu CSS o pisar los estilos de Bootstrap para lograr la apariencia deseada.

Si cambias el nombre de las carpetas "custom", asegúrate de cambiar también la ruta del css en el base.html