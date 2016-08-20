En CyclopeCMS un Boletín es una Colección con sus respectivas Categorías. 
Cada Categoría es un número del Boletín.

Ícono Boletín

CyclopeCMS permite generar una plantilla con los contenidos de nuestro Boletín en formato HTML, a la vieja usanza (con tablas y usando CSS) para lograr compatibilidad con las cientos de diferentes formas de mostrar el contenido HTML de cada webmail y cliente de correo.

Para realizar la distribución se debe contar con una lista de correo que gestione la entrega de los correos. En Código Sur usamos GNU/Mailman, un sistema de listas de correo software libre. Pero también pueden utilizarse otras listas, como Google Groups o eListas, que son gratuitas.

Configuración inicial para Boletín

Para configurar un boletín en un sitio web desde cero se deben realizar algunos pasos requeridos iniciales que sólo se realizarán una vez.

Paso 1
Crear la colección Newsletter aceptando artículos, imágenes y el resto de contenidos multimedia: documentos, audios, videos.
Img-Cap-5.1.1


Paso 2
Crear una categoría relacionada a esa colección por ejemplo “Boletín 1”.
img-Cap-5.1.2

Paso 3
Ingresar en Configuración Global 
Img-Cap-5.1.3

En la opción que dice Colección de Boletines seleccionar la colección creada para ese fin y guardar los cambios. En nuestro caso “Newsletter”
img-Cap-5.1.4

Paso 4
Ingresar a Complementos Boletín y hacer clic en agregar. 
img-Cap-5.1.5
Ud nunca debe crear más de un boletín.








Añadir boletín 
Aquí agregaremos cada boletín que deseamos enviar cambiando solo la categoría por cada boletín.

Se nos desplegará el siguiente formulario:
img-Cap-5.1.6

Contenidos en este boletín (Ver y ordenar elementos): Sirve para ordenar los contenidos de nuestro boletín, con drag and drop. También nos ayuda a separar los contenidos para las distintas regiones por ejemplo si en región top queremos solo una noticia debemos ordenarla primero.

1. Region top: 0 
2. Region center: 0 
3. Region lateral: 0 
Aquí se nos indica la configuración actual de las regiones que podremos modificar más abajo.

Nombre: Es el nombre de tu boletín por ejemplo ” Boletín Septiembre”, también es el asunto del boletín.

Categoría de los contenidos: Esta es la categoría que agrupa los contenidos que serán enviados con cada boletín. Recuerda que para crear un nuevo boletín solo debes crear la categoría y seleccionarla en esta opción.

Vista: Puedes escoger entre dos tipos de vista
Mostrar resúmenes del contenido enlazados al sitio web
Mostrar el contenido completo

img-Cap-5.1.7

Ejemplo Mostrar resúmenes del contenido enlazados al sitio web
img-Cap-5.1.8 falta

Ejemplo Mostrar el contenido completo.
Img-Cap-5.1.9 falta

Imagen del boletín:  Es la imagen para el cabezal de tu boletín.
Img-Cap-5.1.10

Mostrar el nombre del Boletín: Aquí debe estar activa esta opción para que muestre el nombre del boletín. Te recomendamos lo puedas dejar activo.
Img-Cap-5.1.11

Mostrar tabla de contenidos (sumario):  Permite mostrar un resumen de tus contenido que se mostrara en la parte inicial.
Img-Cap-5.1.12

Encabezado: Este texto aparecerá sobre la imagen del cabezal. Se puede dejar en blanco. En este caso ingresamos “Nuestro primer boletín”
Img-Cap-5.1.13

Opciones del Esquema: Definimos que tipo de esquema utilizar para enviar nuestro boletín, debes elegir newsletter.

Regiones: Hay 4 regiones disponibles que puedes utilizar según tu preferencia.
img-Cap-5.1.14

Dependiendo de la configuración elegida podremos seleccionar la cantidad de contenido a mostrar en cada una de las regiones seleccionadas.
	
1. Solo Central
2. Superior y Central
3. Central y Lateral
4. Superior, Central, Lateral

Cómo ordenar los contenidos en las regiones

Dependiendo las regiones que utilicemos en nuestro boletín, y cómo deseamos que se muestre, vamos a poner la cantidad de contenidos para cada región. 

Por ejemplo, si usamos Superior, Central, Lateral, podríamos definir que:

1: Superior muestra 1 contenido
2: Central muestra 4 contenidos
3: Lateral muestra 3 contenidos

Probablemente, lo primero que suceda al definir esto, es que los contenidos categorizados aparezcan de forma mezclada en las regiones y no cómo realmente queremos que se vean. 

Para ordenar los contenidos, debemos remitirnos a Ver y Ordenar elementos y poner en primer lugar el contenido superior, en segundo lugar el contenido central, y en tercer lugar el contenido lateral. Esta logica aplica para cualquiera de las opciones de regiones disponibles. 


Información extra
img-Cap-5.1.10

Esquema: Esquema usado para construir el boletín. Siempre deberá ser Newsletter, salvo que tu hayas construido un esquema custom.

Nombre del remitente: Nombre de quién envía el boletín. Por ejemplo el nombre de la organización.

E-mail del remitente: e-mail que será usado para enviar el boletín.

Destinatarios de prueba: Separa con una coma la lista de emails que recibirán el correo de prueba. Importante hacer una prueba antes de enviar el boletín.

Destinatarios: Aquí debes poner la dirección de tu lista de distribución.

URL Administración de la lista: Aquí va la url de la página de administración de tu lista. Ejemplo: https://listas.codigosur.net/admin/bla  

Finalmente, para guardar el boletín Ud. dispone de tres opciones. En la parte inferior de la pantalla encontrará tres botones con funciones semejantes:
    Grabar y continuar editando Guarda el contenido sin cerrar el formulario.
    Grabar y añadir otro Guarda el contenido y abre un nuevo formulario vacío.
    Guardar Guarda el contenido y vuelve a la sección artículos para modificar.

Debe hacer click en alguno de los tres para guardar el contenido cargado en el formulario.

Img-Cap-4.1.12

Opciones de envío
Vista preliminar
Permite ver una pre-visualización del tu boletín. 
Imagen del boletín falta
Enviar prueba
Permite enviar una prueba por correo electrónico a las direcciones definidas en el campo de Destinatarios de Prueba.
Enviar correo
Envía el correo a la lista de distribución configurada.
Administrar la lista
Acceso directo a la administración de la lista que haya configurado en URL de administración. 