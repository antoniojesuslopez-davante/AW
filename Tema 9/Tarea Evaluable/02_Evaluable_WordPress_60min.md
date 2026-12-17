# Joomla y WordPress · Mis tres webs en XAMPP

**2.º SMR · Aplicaciones Web · Individual · 60 minutos · 10 puntos**

**Entrega un PDF con 6 capturas.** Primero enseñarás dos webs que ya tienes. Después instalarás un segundo WordPress y publicarás una página.

Abre Word o Writer. Escribe tu nombre. Cada vez que veas 📷, pulsa Windows + Mayús + S, selecciona la zona indicada y pega la imagen con Ctrl + V. Numera las capturas. Incluye la dirección del navegador en las imágenes de las webs. No muestres contraseñas.

## Antes del cronómetro · Recupera el trabajo anterior

Inicia Apache y MySQL en XAMPP. **Conserva Ollie y Joomla tal como están.** No tienes que volver a instalarlos.

### Abre el taller de Ollie

📷 **1. Ollie** · Abre **Guías** o **Taller** en la web de la semana pasada. Muestra el contenido que tengas, aunque esté incompleto.

### Abre Joomla como visitante

1. Abre otra pestaña. Escribe la dirección de la instalación de Joomla que hiciste en clase.
2. Por ejemplo, si tu carpeta se llama **joomla**, abre `http://localhost/joomla/`. Si la llamaste de otra forma, usa ese nombre y conserva tu puerto habitual.

📷 **2. Joomla instalado** · Muestra la portada de Joomla funcionando y su dirección. Debe verse lo que vería un visitante.

### Abre Joomla como administrador

1. Añade **administrator/** al final de la dirección anterior. Por ejemplo, `http://localhost/joomla/administrator/`.
2. Entra con el usuario y la contraseña de **Joomla** que creaste en clase.
3. Espera a que aparezca el panel de administración. Este panel se llama **backend**.

📷 **3. Joomla por dentro** · Muestra la dirección con **/administrator/**, el menú de administración y el panel principal. La pantalla que pide la contraseña no sirve.

**Si Joomla no abre**, avisa al profesor y continúa con WordPress. No borres carpetas ni bases de datos.

## Empiezan los 60 minutos · Instala un nuevo WordPress

## Paso 1 · Prepara la carpeta nueva · 10 minutos

1. Comprueba en XAMPP que Apache y MySQL están iniciados.
2. Descomprime el ZIP de WordPress 7.1 o 7.2 que te ha dado el profesor.
3. Dentro de lo que has descomprimido, busca la carpeta que contiene **wp-admin**, **wp-content** y **wp-includes**.
4. Cambia el nombre de **esa carpeta recién extraída** a **smr2**.
5. Copia la carpeta **smr2** dentro de **C:\xampp\htdocs**.

**Comprueba** que existe `C:\xampp\htdocs\smr2\wp-admin`.

> Si ya existe smr2, para y avisa al profesor. No sustituyas archivos. No copies la carpeta de Ollie.

## Paso 2 · Crea una base de datos · 5 minutos

1. En XAMPP, pulsa **Admin** en la fila de MySQL.
2. En phpMyAdmin, pulsa **Bases de datos**.
3. En «Crear base de datos» escribe **smr2_db**.
4. Deja el cotejamiento que aparece y pulsa **Crear**.

**Comprueba** que ves **smr2_db** a la izquierda. Es normal que esté vacía. Si ya existía antes de empezar, avisa al profesor. No borres nada.

## Paso 3 · Instala WordPress · 15 minutos

1. Abre otra pestaña. Entra en [http://localhost/smr2/](http://localhost/smr2/). Si usas otro puerto, mantenlo igual que en Ollie.
2. Elige Español si te lo pregunta. Pulsa **¡Vamos a ello!**.
3. Rellena los datos de conexión.

| Campo | Qué debes poner |
|---|---|
| Nombre de la base de datos | smr2_db |
| Usuario de la base de datos | root si tu XAMPP usa la configuración inicial |
| Contraseña de la base de datos | Déjala vacía si root no tiene contraseña |
| Servidor | localhost |
| Prefijo | wp_ |

4. Pulsa **Enviar** y después **Ejecutar la instalación**.
5. En Título del sitio escribe **Mi taller SMR** seguido de tus iniciales. Por ejemplo, **Mi taller SMR AL**.
6. Crea tu usuario de WordPress. Guarda su contraseña en privado. Escribe tu correo de clase.
7. Pulsa **Instalar WordPress**. Cuando termine, pulsa **Acceder** e inicia sesión.

📷 **4. Nueva instalación** · Captura el escritorio nuevo. Deben verse **/smr2/wp-admin/** en la dirección y el nombre de tu sitio en la barra superior.

8. Vuelve a phpMyAdmin. Pulsa **smr2_db** y abre **Estructura**. Recarga si hace falta.

📷 **5. Base de datos** · Captura el nombre **smr2_db** y varias tablas creadas por WordPress, por ejemplo **wp_posts** y **wp_options**.

## Paso 4 · Publica una página · 20 minutos

Trabaja en **/smr2/wp-admin/**. Usa el tema que viene instalado.

1. Pulsa **Páginas → Añadir nueva página**. Si aparecen diseños, cierra esa ventana con la X.
2. Escribe el título **Mi primera práctica de SMR**.
3. Debajo del título escribe tres frases cortas. Completa estas ideas con una práctica que hayas hecho tú.

   - En clase aprendí a…
   - Para hacerlo tuve que…
   - Comprobé que funcionaba cuando…

4. Pulsa **Intro**. Escribe **/imagen** y elige **Imagen → Subir**.
5. Añade una captura propia de esa práctica. Puedes usar un recorte de Apache y MySQL si has escrito sobre XAMPP.
6. Pulsa **Publicar** y confirma. Pulsa **Ver página**.

📷 **6. Trabajo terminado** · Captura la página publicada con su dirección, el título, las tres frases y la imagen. Si no cabe, reduce el zoom con Ctrl y la tecla menos.

**Ya has terminado la web.** No hace falta instalar Ollie de nuevo, cambiar la portada ni crear menús.

## Paso 5 · Entrega · 10 minutos

1. Recarga la pestaña antigua y comprueba que Ollie sigue abriendo.
2. Escribe tu nombre en el documento. Revisa las seis imágenes.
3. En Word usa Archivo → Guardar como → PDF. En Writer usa Archivo → Exportar como → Exportar como PDF.
4. Guarda el archivo como **Apellido_Nombre_CMS.pdf**. Ábrelo y comprueba que se lee.
5. Entrega solo ese PDF en el aula virtual.

| Comprueba tu PDF | Puntos |
|---|---:|
| 1. Se ve el trabajo de Ollie, aunque esté empezado | 1 |
| 2. Joomla muestra la portada y su dirección | 1 |
| 3. Joomla muestra el panel de administración después de entrar | 1 |
| 4. Se ve el escritorio del nuevo WordPress con su dirección y título | 2 |
| 5. Se ven la base de datos nueva y sus tablas | 2 |
| 6. Se ve la página publicada con título, tres frases propias e imagen | 3 |
| **Total** | **10** |

**Si te bloqueas**, apunta el número del paso y enseña al profesor la pantalla donde te has quedado. Conserva lo que ya funciona.

