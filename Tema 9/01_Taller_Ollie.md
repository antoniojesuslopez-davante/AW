# Taller guiado · El taller de soporte del aula
**2.º SMR · Aplicaciones Web · 120 minutos · WordPress 7.1 es_ES en XAMPP**

Hoy publicarás una pequeña web de ayuda para compañeros. Trabaja en tu instalación. En la próxima sesión la transformarás en tu portfolio. Guarda tus claves en privado.

## 0–10 min · Prepara el sitio
1. En XAMPP inicia Apache y MySQL. Abre tu URL habitual, por ejemplo http://localhost/wordpress/ y añade wp-admin/ al final para entrar al escritorio. Mantén ambas pestañas abiertas.
2. En Ajustes → Generales escribe «Taller SMR», descripción «Soluciones probadas en el aula», idioma Español y zona horaria Madrid. Guarda. Conserva las direcciones de WordPress y del sitio.
3. En Apariencia → Temas → Añadir nuevo tema busca **Ollie**, de Mike McAlister. Instálalo y actívalo. Si tienes el [ZIP oficial](https://wordpress.org/themes/ollie/), usa Subir tema. Trabaja con las funciones gratuitas del editor de WordPress.

## 10–30 min · Estructura y medios
1. Haz una captura recortada del panel XAMPP y otra de tu navegador mostrando la web local. Oculta nombres, rutas personales y datos privados. Guárdalas como panel.png y web.png.
2. En Medios → Añadir archivo multimedia, sube ambas. Describe en el texto alternativo lo que se ve, por ejemplo «Apache y MySQL en ejecución en XAMPP».
3. En Páginas → Añadir nueva crea y publica por separado **Taller**, **Guías**, **Avisos** y **Escríbenos**. Deja Avisos vacía para que WordPress genere el listado.
4. En Guías inserta un encabezado H2 «Comprobar el servidor», una lista numerada con «Abre XAMPP», «Comprueba los dos servicios» y «Visita localhost». Escribe /imagen en un bloque vacío y elige panel.png desde la biblioteca. Añade un pie de foto y guarda.
5. En Taller pulsa + → Patrones. Elige una sección sencilla de Ollie con título y botón, o crea un grupo con esos bloques. Cambia el título a «¿Falla tu web local?» y enlaza el botón «Ver guía» buscando la página Guías desde el icono de enlace. Sustituye el contenido de ejemplo.
6. Ajustes → Lectura → Una página estática. Portada = Taller y página de entradas = Avisos. Guarda y abre la raíz del sitio. Prueba el botón.

## 30–55 min · Diseño con Ollie
1. En Apariencia → Editor → Estilos elige una combinación de colores legible. Guarda y revisa dos páginas. Los estilos globales afectan a todo el sitio.
2. Desde el Editor abre una plantilla de página y entra en edición. Abre la vista de lista (tres líneas). Localiza la cabecera y el bloque Navegación. Si falta, insértalo en la cabecera. Si aparece una lista automática, edítala para convertirla en enlaces individuales cuando se solicite.
3. Ordena Taller, Guías, Avisos y Escríbenos. Añade los enlaces que falten buscando cada página publicada. Guarda y revisa qué elementos compartidos se van a modificar. Abre dos páginas y comprueba la cabecera.
4. En Apariencia → Editor → Plantillas, abre las opciones de la plantilla de páginas y duplícala si está disponible. Ponle «Ficha de ayuda». También puedes usar Añadir plantilla → Plantilla personalizada y añadir la cabecera existente, Título de la entrada, Contenido de la entrada y el pie existente.
5. En la nueva plantilla coloca un separador y el texto «Ayuda del aula» encima del bloque de contenido. Guarda. En Páginas → Guías → Editar, abre la barra lateral de Página → Plantilla, selecciona «Ficha de ayuda» y guarda.
6. Comprueba que Guías muestra el texto y sus tres pasos, y Taller conserva su diseño. Si faltan los pasos, busca el bloque Contenido en la plantilla. Es el espacio donde WordPress inserta lo escrito en cada página.

**Reto breve.** Predice qué páginas cambiarán al editar el nombre del menú, el contenido de Guías y la plantilla Ficha de ayuda. Comprueba una de tus predicciones.

## 55–70 min · Publicación y moderación
1. En Entradas → Categorías crea «Servidores» y «Navegadores». Crea una entrada «Antes de iniciar la práctica» con dos comprobaciones reales. Asígnale Servidores, la etiqueta XAMPP y web.png como imagen destacada. Activa los comentarios en los ajustes de debate de la entrada y publica.
2. Crea «Cómo recargar una página» y guárdala como borrador. Visita Avisos en una ventana privada sin iniciar sesión. Solo debe aparecer la primera de tus dos entradas.
3. En Ajustes → Comentarios activa la aprobación manual y permite comentar sin iniciar sesión para esta prueba local. Entra en la entrada publicada desde la ventana privada y envía «¿Cómo sé si Apache está activo?» con un correo ficticio de example.com. Si falta el formulario, revisa el bloque Comentarios de la plantilla de entrada individual.
4. En Comentarios, aprueba el mensaje y responde. Recarga como visitante. Restaura los ajustes de comentarios previos al ensayo.

## 70–90 min · Dos cuentas, dos permisos
1. En Usuarios → Añadir nuevo crea redaccion_lab como Colaborador y revision_lab como Editor. Usa correos distintos de example.com y claves únicas que puedas recuperar. Desmarca el aviso por correo. Mantén abierta tu cuenta administradora.
2. Entra como colaborador en la ventana privada. Crea «Consejo del día», añade un párrafo y envíalo a revisión. Anota qué opción de publicación tienes. Cierra sesión.
3. Entra como editor. En Entradas localiza la pendiente de revisión, corrige el título y publícala. Comprueba la autoría y abre Avisos.
4. En Usuarios → Perfil cambia el idioma del editor a English (United States) y guarda al final. Verifica que el escritorio del administrador sigue en español. Cambia de nuevo el perfil del editor a español para el siguiente ejercicio.
5. Compara con un compañero qué cuenta puede publicar textos ajenos y cuál puede instalar plugins. Cada uno maneja sus propias cuentas.

## 90–105 min · Formulario y mantenimiento
1. Como administrador, entra en Plugins → Añadir nuevo. Instala y activa [WPForms Lite](https://wordpress.org/plugins/wpforms-lite/). En WPForms → Añadir nuevo crea «Solicitud de ayuda» con la plantilla de contacto sencilla.
2. Incluye nombre, correo y mensaje. Marca mensaje como obligatorio en sus opciones. Guarda e inserta el bloque WPForms en Escríbenos. Selecciona tu formulario y actualiza la página.
3. Desde el sitio público rellena el nombre y un correo ficticio, deja vacío el mensaje y pulsa enviar. Identifica el aviso. La prueba termina con la validación del campo.
4. Abre Escritorio → Actualizaciones y Herramientas → Salud del sitio. Registra una observación real y qué harías antes de actualizar. Deja las actualizaciones para la sesión de copias.

## 105–120 min · Preparación individual
- [ ] Prueba los cuatro enlaces en ventana privada y revisa la vista móvil.
- [ ] Elige dos prácticas del ciclo para tu portfolio. Prepara dos capturas propias distintas de las del ensayo, un título y tres frases por práctica (problema, intervención y resultado).
- [ ] Anota tu URL y conserva el acceso a las tres cuentas. Deja preparados los recursos para la evaluación.

[Editor del sitio](https://wordpress.org/documentation/article/site-editor/) · [Plantillas](https://wordpress.org/documentation/article/template-editor/) · [Roles](https://wordpress.org/documentation/article/roles-and-capabilities/)
