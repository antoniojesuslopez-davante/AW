# Taller de soporte del aula con Ollie
**2.º SMR · Aplicaciones Web · WordPress 7.1 y 7.2 en español de España · XAMPP en Windows**

Vas a construir una web donde un compañero pueda consultar una guía, leer avisos y pedir ayuda. Al terminar, probarás la web como visitante, colaborador y editor. En la siguiente sesión aprovecharás esta instalación para tu portfolio.

**Tiempo orientativo** · 120 minutos si WordPress ya funciona y puedes descargar el tema y el plugin. Si es tu primer contacto con el editor, reserva 30 minutos adicionales para la cabecera y las plantillas. Los minutos de cada apartado siguen el plan original.

## ¿Empezaste el taller la semana pasada?

**Abre tu web anterior.** Si estás haciendo también la evaluación, deja la instalación nueva de smr2 para esa prueba.

1. Entra en el escritorio de la web anterior. En **Escritorio → Actualizaciones** puedes consultar la versión. Con 7.1 o 7.2 puedes seguir esta guía. Sal de esa pantalla sin actualizar.
2. En **Apariencia → Temas**, mira qué tema lleva la indicación **Activo**. Si es Ollie, continúa. Si aparece Ipsum u otro tema, busca Ollie y pulsa Activar. Si no está instalado, ve al apartado 1, paso 4.
3. En **Páginas → Todas las páginas**, busca **Guías** y **Taller**. Si ya existen, pulsa **Editar** en la que necesites. Si están en borrador, termina el contenido y publica. Evita crear páginas repetidas.

| ¿Qué ves en tu web? | Continúa aquí |
|---|---|
| Me faltan las capturas de XAMPP o de la web | 2.1 |
| Me falta alguna página | 2.2. Crea solo las que faltan |
| Guías está vacía o incompleta | 2.3 |
| Ya tengo la lista y la imagen, pero me falta el botón | 2.4 |
| El botón funciona, pero al entrar veo las entradas | 2.5 |
| La portada y el botón funcionan | Haz la captura y sigue con el apartado 3 si queda tiempo |

**Para la sesión de recuperación**, abre Guías con la opción Ver y captura la dirección del navegador y tu trabajo. Si aún no tienes Guías, muestra Taller. Guarda la imagen para la primera evidencia de la evaluación. Puedes continuar el resto del taller más adelante.

### Si tu pantalla tiene otros iconos

En WordPress 7.2 cambió el aspecto de varios iconos del escritorio. Busca el **nombre** de cada opción. Deja el puntero encima para leerlo. Si el menú lateral está reducido a iconos, despliega el menú desde su parte inferior.

- **Para ver los bloques** dentro de una página, pulsa **Mayús + Alt + O** en Windows y elige Vista de lista. Si el atajo no responde, busca Vista general del documento en la barra superior del editor.
- **Para editar el texto de Guías**, entra por Páginas → Todas las páginas. Si ves los nombres Cabecera y Pie de página junto al contenido en la vista de lista, comprueba si estás editando una plantilla antes de guardar.
- **Para insertar bloques**, usa el + superior y escribe el nombre. Si no ves los patrones de Ollie, comprueba el tema activo y utiliza la alternativa manual del apartado 2.4.
- **Para publicar**, abre la página y mira la esquina superior derecha. Si ya la publicaste, busca Guardar o Actualizar. Usa Ver página para comprobar el resultado.

## Antes de tocar nada

Trabaja en tu instalación de prácticas con una cuenta de administrador. Necesitas conexión a Internet para las descargas o los ZIP facilitados por el profesor. No compartas contraseñas ni incluyas datos personales en las capturas.

| Dónde trabajas | Qué vas a cambiar | Cómo lo reconoces |
|---|---|---|
| Páginas → Todas las páginas → Guías | El texto y las imágenes de una página | Ves el título Guías y puedes escribir los pasos |
| Apariencia → Editor → Estilos | Colores y tipografía del sitio | Al guardar, cambia más de una página |
| Editor del sitio → Cabecera | Menú compartido | El mismo menú aparece en varias páginas |
| Editor del sitio → Plantillas | La estructura que rodea al contenido | Ves bloques como Título y Contenido en la vista de lista |

**Tres ventanas de trabajo.** En la ventana normal deja una pestaña A con el escritorio y otra B con la web. Usa Ctrl + Mayús + N en Chrome o Edge para abrir una ventana privada C. En Firefox usa Ctrl + Mayús + P. Las pestañas privadas pueden compartir sesión. Cierra sesión al cambiar de usuario.

### Aprende estos cinco gestos

1. **Añadir un bloque.** Pulsa el + de la esquina superior izquierda, abre Bloques, busca el nombre y haz clic. También puedes escribir /imagen en una línea vacía y elegir Imagen. Pulsa Esc para cerrar el buscador.
2. **Seleccionar el bloque correcto.** Abre Vista general del documento arriba a la izquierda y elige Vista de lista. Despliega las flechas de Grupo, Fila o Columnas. Haz clic en el nombre del bloque que quieres tocar.
3. **Abrir los ajustes.** Busca Ajustes arriba a la derecha y abre el panel lateral. La pestaña Bloque configura lo seleccionado. Página o Entrada configura el documento completo. Si no ves el nombre de un icono, deja el puntero encima.
4. **Colocar y corregir.** En Vista de lista, selecciona un bloque y abre ⋮ → Añadir antes o Añadir después. Para moverlo, arrastra su fila hasta que la línea azul quede al nivel adecuado. Si te equivocas, pulsa Ctrl + Z antes de guardar.
5. **Guardar.** En una página nueva pulsa Publicar y confirma si te lo pide. En una publicada usa Guardar o Actualizar. En el editor del sitio revisa la lista de cambios y confirma Guardar. Recarga B con Ctrl + F5. Los nombres pueden variar según la traducción de Ollie o del plugin.

## 1. Arranca WordPress y activa Ollie · 0–10 min

1. Abre XAMPP Control Panel. Si Apache y MySQL ya indican Stop, están iniciados. Si indican Start, pulsa Start en cada fila. Comprueba que aparecen los números de proceso y los puertos.
2. En B abre tu web, por ejemplo [http://localhost/wordpress/](http://localhost/wordpress/). Si usas otra carpeta o puerto, conserva tu dirección. En A añade **wp-admin/** a esa dirección y accede como administrador.
3. En **Ajustes → Generales** escribe **Taller SMR** en Título del sitio y **Soluciones probadas en el aula** en Descripción corta. Selecciona Español e indica Madrid en Zona horaria. Baja hasta Guardar cambios. Deja intactas las dos direcciones URL.
4. Abre **Apariencia → Temas → Añadir nuevo tema**. Busca **Ollie** y verifica el autor Mike McAlister. Pulsa Instalar y después Activar. Si ya está instalado, basta con activarlo. Con el [ZIP oficial](https://wordpress.org/themes/ollie/) utiliza Subir tema → Seleccionar archivo → Instalar ahora → Activar.
5. Si aparece un asistente de Ollie, vuelve al escritorio sin importar una web de demostración. En este taller montarás las páginas a mano. No necesitas Ollie Pro.

**Comprueba** que Ollie aparece como tema activo y que en Apariencia existe Editor. Si se abre un editor de archivos con código, vuelve atrás. Busca el editor visual del sitio.

## 2. Crea la estructura y los contenidos · 10–30 min

### 2.1. Prepara dos imágenes propias

1. Pulsa Windows + Mayús + S y recorta solo las filas Apache y MySQL. Abre la notificación de Recortes y guarda la captura como **panel.png**. Repite con la web de B y guarda **web.png**. Evita mostrar la barra de administración y otras pestañas.
2. En A entra en **Medios → Biblioteca → Añadir archivo multimedia**. Arrastra los dos PNG al área de subida o usa Seleccionar archivos.
3. Abre panel.png. En Texto alternativo escribe «Apache y MySQL en ejecución en el panel de XAMPP». Haz clic fuera del campo, espera a que se guarde y cierra la ficha. Repite con web.png describiendo lo que realmente aparece.
4. Vuelve a abrir una imagen y comprueba que conserva el texto. El texto alternativo describe la imagen para quien no pueda verla. El pie de foto será visible bajo la imagen.

### 2.2. Publica primero las cuatro páginas

Ve a **Páginas → Añadir nueva página**. Si aparece una galería de diseños, ciérrala con la X. Escribe el título, pulsa Publicar y confirma. Vuelve a Páginas mediante el icono superior izquierdo o el enlace para volver al listado. Repite el proceso con cada fila.

| Título exacto | Qué debes tener al terminar el taller |
|---|---|
| Taller | Portada con una llamada a la acción |
| Guías | Instrucciones e imagen de XAMPP |
| Avisos | Listado automático de entradas. Deja su cuerpo vacío |
| Escríbenos | Formulario que añadirás en el apartado 6 |

En **Páginas → Todas las páginas** comprueba que las cuatro están publicadas. Si una figura como borrador, ábrela y publícala. Así el buscador de enlaces podrá encontrarlas.

### 2.3. Escribe la guía

1. Abre **Páginas → Todas las páginas → Guías → Editar**. Haz clic bajo el título. Inserta Encabezado, selecciona H2 en su barra y escribe **Comprobar el servidor**.
2. Al final del encabezado pulsa Intro. Escribe «1.» seguido de un espacio para iniciar una lista numerada. Si no se transforma, inserta Lista y elige numerada en su barra.
3. Escribe **Abre XAMPP** y pulsa Intro. Escribe **Comprueba que Apache y MySQL están iniciados** y pulsa Intro. Escribe **Visita la dirección local de WordPress**. Pulsa Intro dos veces para salir de la lista.
4. Escribe /imagen, selecciona Imagen → Biblioteca de medios → panel.png → Seleccionar. Con la imagen seleccionada pulsa el icono de leyenda o Añadir leyenda en la barra del bloque y escribe «Figura 1. Servicios que deben estar activos antes de abrir WordPress».
5. Guarda. Abre Vista de lista. Debes encontrar Encabezado, Lista con tres elementos e Imagen. Si la imagen está dentro del tercer punto, arrástrala debajo de Lista al mismo nivel que el encabezado.

### 2.4. Diseña la portada con un patrón de Ollie

1. Edita **Taller**. Pulsa el + superior y abre **Patrones**. Busca una sección de llamada a la acción, a veces denominada *Call to Action* o *CTA*. Escoge una miniatura sencilla con título, texto y botón. Haz clic una sola vez para insertarla.
2. En Vista de lista despliega el grupo insertado. Sustituye el encabezado por **¿Falla tu web local?** y el párrafo por «Comprueba los servicios de XAMPP antes de volver a abrir WordPress». Elimina solo los bloques de ejemplo que sobren.
3. Si no encuentras el patrón, inserta **Grupo**, elige el diseño sencillo y usa el + interior para añadir un Encabezado H2, un Párrafo y un bloque Botones. Dentro de Botones, pulsa + si aún no hay un Botón. Introduce los mismos textos.
4. Haz clic dentro del botón individual y escribe **Ver guía**. Selecciona ese botón en Vista de lista. Pulsa el icono de cadena o Ctrl + K. Si ya tiene un enlace de ejemplo, edítalo con el lápiz o quítalo primero.
5. Escribe **Guías**, espera los resultados y pulsa la página publicada con ese título. Confirma con la flecha o Intro si aparece. Guarda. Si solo ves opciones de alineación, probablemente has seleccionado Botones en plural.

### 2.5. Indica a WordPress qué debe mostrar al entrar

En **Ajustes → Lectura**, localiza «Tu portada muestra» y marca **Una página estática**. Elige **Taller** como portada y **Avisos** como página de entradas. Guarda cambios al final.

**Prueba en B.** Abre la raíz de tu instalación, sin wp-admin ni el nombre de una página. Debes ver «¿Falla tu web local?». Pulsa Ver guía. Debes llegar a los tres pasos y la imagen. Si ves las últimas entradas, vuelve a Lectura. Si ves un diseño fijo de demostración, revisa si existe una plantilla Portada que carece del bloque Contenido antes de modificarla.

## 3. Personaliza Ollie · 30–55 min

### 3.1. Aplica un estilo global

1. Abre **Apariencia → Editor → Estilos**. Si ves una vista previa, pulsa el lápiz o entra en la zona de edición. Abre las variaciones de estilo, que pueden aparecer como miniaturas o en Explorar estilos.
2. Fíjate en el color original. Elige una variación con texto legible sobre el fondo. Si no hay variaciones, abre Colores → Elementos y ajusta el color de los enlaces para distinguirlos del texto.
3. Guarda los estilos. Abre Taller y Guías desde el listado de páginas con la opción Ver. Identifica un cambio común. Un botón con color propio puede conservarlo.

### 3.2. Construye el menú compartido

1. En **Apariencia → Editor → Patrones** busca **Partes de plantilla → Cabecera** o *Header*. Abre la cabecera utilizada por tus páginas y pulsa Editar. Si hay varias y dudas, usa la ruta del paso siguiente.
2. **Ruta desde una página.** En Apariencia → Editor → Plantillas abre **Páginas** o *Pages*. Entra en edición y abre Vista de lista. Despliega Cabecera y sus grupos hasta localizar Navegación. Si la cabecera se muestra como una sola pieza, selecciónala y pulsa Editar en su barra. Si ya la abriste en el paso anterior, continúa directamente aquí.
3. Busca **Navegación** dentro de Cabecera. Si falta, selecciona la fila que contiene el título del sitio y añade un bloque Navegación dentro de esa fila. Evita crear un segundo menú si ya existe uno.
4. Despliega Navegación. Si ves **Lista de páginas**, selecciónala, pulsa Editar en la barra y confirma la conversión a enlaces individuales. Esto permite ordenar y quitar enlaces sin borrar las páginas. Si ya aparecen enlaces separados, sigue al paso 5.
5. Selecciona Navegación y pulsa su + interior. Busca **Enlace de página** si se abre el insertador. Teclea el título de la página que falte y selecciona el resultado. Repite hasta tener los cuatro destinos. Quita enlaces de ejemplo con ⋮ → Eliminar sobre el enlace concreto.
6. Arrastra los enlaces en Vista de lista hasta dejarlos en este orden y con la misma sangría. Si queda uno dentro de otro, vuelve a arrastrarlo al nivel de los demás.

| Posición | Enlace | Resultado al pulsarlo |
|---|---|---|
| 1 | Taller | Se abre la portada |
| 2 | Guías | Se muestra la lista numerada |
| 3 | Avisos | Se abre el índice de entradas, quizá todavía vacío |
| 4 | Escríbenos | Aparece la página preparada para el formulario |

7. Pulsa Guardar. Revisa si figuran Navegación y Cabecera. Si aparece una modificación inesperada de la plantilla Páginas, vuelve y revisa qué moviste antes de confirmar. En B navega desde Taller a Guías y desde allí a Escríbenos. El menú debe seguir disponible.

**Si una página tiene otro menú**, revisa en sus ajustes qué plantilla usa. Abre esa plantilla y compara la parte Cabecera y el menú seleccionado en Navegación con los de la página que funciona.

### 3.3. Crea «Ficha de ayuda» sin cambiar el resto de páginas

El objetivo es que «Ayuda del aula» aparezca solo en Guías. Primero crea una plantilla independiente. Después asígnala a esa página.

Si no ves Duplicar, pasa directamente a la ruta B. No edites la plantilla general para hacer esta prueba.

**Ruta A · Si puedes duplicar.** Ve a Apariencia → Editor → Plantillas. En la tarjeta o fila de Páginas, abre ⋮ → Duplicar. Escribe **Ficha de ayuda** y abre la copia. Antes de continuar, comprueba el nombre superior. Si sigue indicando Páginas, vuelve al listado y abre la copia.

**Ruta B · Si no aparece Duplicar.** En Plantillas pulsa + o Añadir plantilla → Plantilla personalizada. Escribe **Ficha de ayuda** y pulsa Crear. Si ofrece diseños, puedes empezar en blanco. Otra vía es editar Guías, abrir el panel Página, pulsar el nombre de la plantilla actual y elegir Crear nueva plantilla si está disponible.

**Monta o revisa los bloques en Vista de lista.** Conserva lo que ya exista en la copia. Si empiezas en blanco, añade los elementos por orden con el + superior. Para insertar una parte compartida, busca Parte de plantilla, pulsa Elegir y selecciona la cabecera o el pie existentes.

| Orden | Bloque | Qué debes hacer |
|---|---|---|
| 1 | Cabecera / Header | Reutiliza la que contiene el menú anterior |
| 2 | Título / Título de la entrada | Usa el bloque dinámico que toma el título de la página |
| 3 | Separador | Inserta una línea debajo del título |
| 4 | Párrafo | Escribe **Ayuda del aula** |
| 5 | Contenido / Contenido de la entrada | Inclúyelo una sola vez para mostrar los pasos de Guías |
| 6 | Pie de página / Footer | Reutiliza el pie de Ollie |

Si has duplicado Páginas, selecciona **Contenido** en Vista de lista y usa ⋮ → Añadir antes. Inserta Separador. Selecciona el separador, usa Añadir después y escribe «Ayuda del aula». Los tres bloques pueden estar dentro de un mismo Grupo. Comprueba que el párrafo queda fuera de Cabecera.

**Importante.** El bloque dinámico Contenido funciona como un hueco. Al abrir Guías, WordPress coloca ahí la lista y la imagen que escribiste en el apartado 2. No vuelvas a escribir los pasos en la plantilla. Guarda la plantilla y vuelve al escritorio.

### 3.4. Asigna y comprueba

1. Abre **Páginas → Todas las páginas → Guías → Editar**. Muestra los ajustes de la derecha y elige **Página**.
2. Busca Plantilla, pulsa el nombre actual y elige **Cambiar plantilla**. Selecciona **Ficha de ayuda** y guarda la página. La opción Editar plantilla abre el diseño compartido, así que para asignarla usa Cambiar plantilla.
3. Abre Guías como visitante. Debes ver título, línea, Ayuda del aula, tres pasos e imagen. Abre Taller. Debe conservar su botón y carecer de la frase Ayuda del aula.
4. Si falta la lista, comprueba primero que sigue escrita en Páginas → Guías. Si está allí, revisa el bloque Contenido de Ficha de ayuda. Si el mensaje aparece en todas las páginas, comprueba si lo colocaste en Cabecera o en la plantilla general.

**Reto breve.** Predice dónde se verá cada cambio antes de probarlo. Cambia temporalmente el texto visible del enlace Guías por «Guías del aula», sin tocar su destino. Compruébalo desde dos páginas y restáuralo. ¿Qué pasaría si cambiaras únicamente el tercer paso de Guías? ¿Y si asignaras Ficha de ayuda también a Escríbenos? Distingue la etiqueta visible del enlace del nombre interno del menú.

## 4. Publica avisos y modera un comentario · 55–70 min

### 4.1. Una entrada publicada y otra en borrador

1. Desde A abre **Entradas → Categorías**. En Nombre escribe **Servidores**. Deja vacío el slug y pulsa Añadir nueva categoría. Repite con **Navegadores**. Comprueba que ambas aparecen en la tabla.
2. En **Entradas → Añadir nueva entrada** escribe **Antes de iniciar la práctica**. Añade dos comprobaciones que hayas realizado. Puedes usar este modelo adaptado a tu equipo.

> 1. Comprueba en XAMPP que Apache y MySQL están iniciados.
> 2. Abre la dirección de tu instalación y verifica que aparece el botón Ver guía.

3. En el panel derecho elige **Entrada**. Abre Categorías y marca Servidores. Desmarca Sin categoría si está seleccionada. En Etiquetas escribe **XAMPP** y pulsa Intro.
4. Pulsa **Establecer imagen destacada**, selecciona web.png en la biblioteca y confirma. Si el diseño no muestra la imagen en el listado, comprueba su miniatura en el panel Entrada.
5. En **Debate** o **Comentarios** elige Abierto o Permitir comentarios. Si el panel está oculto, revisa ⋮ de arriba a la derecha → Preferencias y busca los paneles de la entrada. Publica y confirma.
6. Crea otra entrada titulada **Cómo recargar una página**. Escribe «En Windows, pulsa Ctrl + F5 para forzar la recarga de la página». Marca Navegadores y pulsa **Guardar borrador**. Vuelve a Todas las entradas y comprueba su estado.
7. En C abre tu web y pulsa Avisos. De tus dos entradas solo debe aparecer la primera. Si aparece «¡Hola, mundo!» u otra entrada anterior, comprueba su fecha y título. No hace falta borrarla.

**Por qué funciona.** En Lectura elegiste Avisos como página de entradas. WordPress reúne allí las publicaciones. Para añadir un aviso nuevo trabajarás en Entradas.

### 4.2. Comprueba la moderación desde dos ventanas

1. En A abre **Ajustes → Comentarios**. Anota el estado original de las dos casillas siguientes para poder restaurarlo.
2. Desmarca la opción que exige estar registrado y conectado para comentar. En «Para que un comentario aparezca» marca la aprobación manual. Guarda los cambios. Haz la prueba solo en tu instalación local.
3. En C recarga Avisos y **pulsa el título de la entrada publicada**. Baja hasta el formulario. Escribe «¿Cómo sé si Apache está activo?», usa el nombre Visitante y el correo visitante@example.com. Deja Web vacío y pulsa Publicar comentario.
4. En A abre **Comentarios → Pendientes**. Busca la pregunta. Antes de aprobarla comprueba su estado. El visitante que la envió puede verla con un aviso de moderación.
5. Pasa el puntero sobre el comentario y pulsa Aprobar. Después pulsa Responder, escribe «En XAMPP, busca la fila Apache. Si ves un PID y el botón Stop, el servicio está iniciado» y confirma la respuesta.
6. Recarga la entrada en C. Comprueba la pregunta y la respuesta. Vuelve a Ajustes → Comentarios en A y restaura ambas casillas tal como estaban. Guarda.

**Si falta el formulario**, verifica que estás en la entrada individual, que está abierta a comentarios y que has guardado los ajustes. Después revisa Apariencia → Editor → Plantillas → Entradas individuales. En Vista de lista busca Comentarios y, dentro, el formulario de comentarios. Si falta toda la sección, añade Comentarios después de Contenido y elige una composición con formulario. Guarda sabiendo que afectará a las entradas que usen esa plantilla.

## 5. Simula una redacción con dos cuentas · 70–90 min

### 5.1. Crea los usuarios desde A

Abre **Usuarios → Añadir nuevo usuario**. Completa una fila cada vez. Usa una contraseña distinta para cada cuenta y guárdala de forma privada. Desmarca el envío de avisos por correo, revisa el desplegable Perfil y pulsa Añadir nuevo usuario. Comprueba los perfiles en Todos los usuarios.

| Nombre de usuario | Correo ficticio | Perfil |
|---|---|---|
| redaccion_lab | redaccion@example.com | Colaborador |
| revision_lab | revision@example.com | Editor |

### 5.2. Trabaja como colaborador en C

1. En C abre la misma dirección de wp-admin que usas en A. Entra como **redaccion_lab**. Comprueba el nombre de usuario de la esquina superior derecha.
2. Abre Entradas → Añadir nueva entrada. Titula el texto **Consejo del día** y escribe «Antes de repetir una instalación, comprueba que has escrito bien la carpeta en la dirección local».
3. Pulsa **Enviar a revisión** o la opción equivalente para dejarla pendiente y confirma. Si aparece Guardar como pendiente, úsala. Comprueba en Todas las entradas que el estado es Pendiente de revisión. Un borrador guardado aún no ha pasado a revisión.
4. Anota qué acción ofrece el editor y qué opciones faltan respecto al administrador. Abre el menú de tu usuario arriba a la derecha y pulsa Cerrar sesión.

### 5.3. Revisa como editor en C

1. Entra como **revision_lab**. Abre **Entradas → Todas las entradas → Pendientes**. Si no aparece ese filtro, busca Consejo del día y comprueba el estado.
2. Abre la entrada, cambia el título a **Consejo del día · Revisa la URL local** y pulsa Publicar. Confirma. Comprueba en la columna Autor que sigue figurando redaccion_lab o su nombre visible.
3. Visita Avisos. Ahora deben aparecer la primera entrada y el consejo publicado. «Cómo recargar una página» debe seguir como borrador.
4. Vuelve al escritorio del editor. En **Usuarios → Perfil** o Perfil busca Idioma, elige **English (United States)** y pulsa Actualizar perfil al final. Comprueba que ves *Posts* en C y que en A permanece Entradas.
5. En C entra en **Users → Profile → Language**. Elige Español o el idioma predeterminado del sitio si está en español y pulsa **Update Profile**. Cierra la sesión del editor para volver a usar C como visitante.

**Comprueba tu conclusión** en una instalación individual con los perfiles predeterminados.

| Acción | Colaborador | Editor | Administrador |
|---|---|---|---|
| Redactar una entrada propia | Sí | Sí | Sí |
| Publicar directamente una entrada propia | No | Sí | Sí |
| Publicar una entrada ajena pendiente | No | Sí | Sí |
| Instalar plugins | No | No | Sí |

Compara con un compañero qué opción habéis visto al enviar a revisión. Cada uno debe manejar sus propias cuentas.

## 6. Crea el formulario y revisa el mantenimiento · 90–105 min

### 6.1. Configura WPForms Lite

1. En A comprueba que eres administrador. Abre **Plugins → Añadir nuevo plugin**, busca **WPForms** y localiza [WPForms Lite](https://wordpress.org/plugins/wpforms-lite/) del autor WPForms. Pulsa Instalar ahora y Activar. Si aparece una bienvenida, vuelve al escritorio.
2. En **WPForms → Añadir nuevo** escribe **Solicitud de ayuda** en el nombre del formulario. Busca Formulario de contacto sencillo o *Simple Contact Form*. Pulsa Usar plantilla. Si no está disponible, utiliza un formulario en blanco.
3. En el constructor verás los campos y una vista previa. Si faltan campos, arrastra desde Añadir campos **Nombre**, **Correo electrónico** y **Texto de párrafo**. Evita duplicar los que ya trae la plantilla.
4. Pulsa el campo de texto largo, que puede llamarse Comentario o mensaje. En Opciones del campo → General cambia su etiqueta a **Mensaje** y activa **Obligatorio** (*Required*). Comprueba el asterisco junto al nombre. Guarda arriba a la derecha y cierra el constructor.
5. En **Páginas → Escríbenos → Editar**, pulsa +, busca WPForms y añade el bloque. Abre su desplegable y elige **Solicitud de ayuda**. Guarda la página. Guardar el formulario y guardar la página son dos acciones separadas.
6. Si no aparece el bloque, verifica que el plugin esté activo y recarga el editor después de guardar. Otra opción es copiar el código corto de WPForms → Todos los formularios y pegarlo en un bloque Shortcode o Código corto. Usa el identificador de tu propia instalación.

### 6.2. Provoca un error controlado

En C abre Escríbenos. Rellena todos los campos de nombre que aparezcan, por ejemplo Ana y Prueba. Escribe **ana@example.com** en el correo. Deja **Mensaje** completamente vacío y pulsa Enviar.

**Resultado esperado.** El formulario permanece en pantalla y se indica que el mensaje es obligatorio. Anota el aviso literal de tu instalación. Si el error aparece en otro campo, corrígelo y repite. Si permite enviar sin mensaje, revisa Obligatorio, guarda el formulario y confirma que la página usa el formulario correcto.

La prueba termina al observar la validación. No hace falta enviar un mensaje válido ni configurar correo en XAMPP.

### 6.3. Revisa sin actualizar

1. En A abre **Escritorio → Actualizaciones**. Anota la versión instalada y si hay avisos para temas, plugins o WordPress. No pulses los botones de actualización.
2. Abre **Herramientas → Salud del sitio → Estado**. Espera a que termine el análisis. Despliega una recomendación real y resume qué indica. Si no aparecen recomendaciones, registra el estado que ves.
3. Completa esta frase con tu caso. «He observado ____. Antes de actualizar guardaría una copia de ____ y de ____. Comprobaría que puedo recuperarlas mediante ____».
4. Para la próxima sesión recuerda los dos componentes de la copia en XAMPP. Necesitarás los archivos de la instalación y la base de datos correspondiente. La restauración de prueba se hará en un entorno separado.

## 7. Pasa la revisión final y prepara el portfolio · 105–120 min

### Prueba como visitante

Cierra sesión en C. Abre la raíz de tu instalación. Si aparece la barra superior de administración, revisa con qué cuenta sigues conectado.

- [ ] **Taller** muestra la llamada a la acción. Ver guía lleva a la página correcta.
- [ ] **Guías** muestra Ayuda del aula, tres pasos, captura y leyenda. El texto de la plantilla no aparece en Taller.
- [ ] **Avisos** muestra las dos publicaciones del ejercicio y oculta el borrador. La pregunta y la respuesta aparecen al abrir la primera entrada.
- [ ] **Escríbenos** impide enviar el formulario sin mensaje.
- [ ] Los cuatro enlaces aparecen en el mismo orden y funcionan desde más de una página.
- [ ] Los ajustes de comentarios se han restaurado y el editor vuelve a tener su escritorio en español.

### Prueba en pantalla estrecha

En Chrome o Edge, desde C, pulsa F12 y después Ctrl + Mayús + M para activar la barra de dispositivos. Si ya está activa, basta con elegir una anchura próxima a 390 píxeles. Recarga y abre el menú compacto si aparece. Visita Guías y Escríbenos. Comprueba que la imagen se adapta al ancho, que el botón se puede pulsar y que el formulario no obliga a desplazarse lateralmente. Pulsa F12 para cerrar las herramientas. También puedes usar la vista previa Móvil del editor.

### Deja preparados dos trabajos propios

Elige dos prácticas del ciclo y prepara una captura diferente para cada una. Usa imágenes distintas de panel.png y web.png. Recorta cualquier dato personal. Copia esta ficha dos veces en tus apuntes.

| Dato | Tu respuesta |
|---|---|
| Título de la práctica | |
| Problema que debías resolver, en una frase | |
| Intervención que realizaste, en una frase | |
| Resultado y prueba de que funcionó, en una frase | |
| Nombre del archivo de imagen | |

**Ejemplo de redacción.** «El cliente no abría la web local. Revisé XAMPP e inicié Apache. Al recargar la dirección de WordPress apareció la portada». Sustituye el ejemplo por lo ocurrido en tu práctica.

Conserva la URL de tu instalación y el acceso a las tres cuentas. Guarda las claves por separado. Deja la instalación lista para la siguiente sesión.

## Referencias de consulta

- [WordPress 7.1](https://wordpress.org/documentation/wordpress-version/version-7-1/) y [editor del sitio](https://wordpress.org/documentation/article/site-editor/).
- [Crear y cambiar plantillas en WordPress](https://wordpress.org/documentation/article/template-editor/).
- [Personalizar la cabecera y el pie de Ollie](https://olliewp.com/docs/design/customizing-your-header-and-footer/).
- [Perfiles y capacidades de WordPress](https://wordpress.org/documentation/article/roles-and-capabilities/).
- [Primer formulario con WPForms](https://wpforms.com/docs/how-to-take-the-wpforms-challenge/).


- [WordPress 7.2 · Cambios en el escritorio y nuevo tema predeterminado](https://wordpress.org/news/2026/12/vince/).
- [Ficha de Ollie](https://wordpress.org/themes/ollie/) y [compatibilidad publicada de WPForms Lite](https://wordpress.org/plugins/wpforms-lite/).
