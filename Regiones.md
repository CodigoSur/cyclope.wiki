bc. layout_templates = {
    'layout_two_columns_left.html':
        {
        'verbose_name': _('Two columns Left'),
        'regions' : {
            'header': {'name': _('Header'), 'weight': 1},
            'left': {'name': _('Left'), 'weight': 2},
            'top': {'name': _('Top'), 'weight': 3},
            'bottom': {'name': _('Bottom'), 'weight': 4},
            'footer': {'name': _('Footer'), 'weight': 5}
            }
        },
    'layout_two_columns_right.html':
        {
        'verbose_name': _('Two columns Right'),
        'regions' : {
            'header': {'name': _('Header'), 'weight': 1},
            'right': {'name': _('Right'), 'weight': 4},
            'top': {'name': _('Top'), 'weight': 2},
            'bottom': {'name': _('Bottom'), 'weight': 3},
            'footer': {'name': _('Footer'), 'weight': 5},
            }
        },
    'layout_three_columns.html':
        {
        'verbose_name': _('Three columns'),
        'regions' : {
            'header': {'name': _('Header'), 'weight': 1},
            'left': {'name': _('Left'), 'weight': 2},
            'right': {'name': _('Right'), 'weight': 5},
            'top': {'name': _('Top'), 'weight': 3},
            'bottom': {'name': _('Bottom'), 'weight': 4},
            'footer': {'name': _('Footer'), 'weight': 6}
            }
        },
    'layout_one_column.html':
        {
        'verbose_name': _('One column'),
        'regions' : {
            'header': {'name': _('Header'), 'weight': 1},
            'top': {'name': _('Top'), 'weight': 2},
            'bottom': {'name': _('Bottom'), 'weight': 3},
            'footer': {'name': _('Footer'), 'weight': 4}
            }
        },
    'empty.html':
        {'verbose_name': _('Empty'),
         'regions': {}
         },
    'newsletter.html':
        {'verbose_name': _('Newsletter'),
        'regions' : {
            'footer': {'name': _('footer'), 'weight': 1}
            }
         },
}

Aquí lo importante es indicarle a CyclopeCMS en que región queremos ubicar la vista. 

Encabezado: Es el encabezado de nuestro sitio web. Donde se encuentra normalmente nuestro logo principal que identifica el sitio y el menú principal entre otros elementos.

Izquierda: Es la columna de la izquierda de nuestra web que puede incluir varios tipos de vista.

Arriba:  Es el espacio superior que 

Bloque de contenido: Es la parte principal de nuestro sitio web donde se muestra en detalle nuestros contenidos.

Abajo: 

Derecha: Es la columna de la derecha de nuestra web que puede incluir varios tipos de vista

Pie de página: Es el footer de nuestro sitio web, donde normalmente va información de la organización.