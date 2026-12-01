# Guía de Administración en Joomla 5.4.10

Detalle completo de cada una de las pantallas y submenús de las secciones de administración:

---

# Sección: Content (Contenido)
![alt text](image-27.png)
## 1. Articles (Artículos)
- **Para qué sirve:** Es el gestor principal donde se crean, editan y administran todas las páginas de texto, noticias o entradas de blog del sitio web.
- **Cómo se usa:** 
  - Al entrar por primera vez aparece vacío con el botón azul **"Add your first article"** (o el botón **`+ New`** arriba a la izquierda).
  - Al hacer clic, se abre un editor visual (similar a Word) donde escribes el título, redactas el contenido, insertas imágenes, eliges una categoría y haces clic en 
  
  **Save & Close** (Guardar y cerrar) para publicarlo.
  ![alt text](image.png)

---

## 2. Categories (Categorías)
- **Para qué sirve:** Sirve para organizar y clasificar tus artículos por temas o secciones (por ejemplo: *Noticias*, *Productos*, *Servicios*), evitando que todo quede mezclado en un solo lugar.
- **Cómo se usa:**
  - Por defecto viene creada una categoría llamada **"Uncategorised"** (Sin categorizar, con ID 2).
  - Para crear nuevas, haces clic en **`+ New`**, le pones un nombre y guardas.
  - Desde esta tabla puedes ver cuántos artículos tiene cada categoría en estado **Published** (publicados), **Unpublished** (despublicados), **Archived** (archivados) o **Trashed** (en la papelera), y controlar su nivel de acceso (**Access:** Public).
![alt text](image-1.png)
---

## 3. Featured Articles (Artículos destacados)
- **Para qué sirve:** Filtra y muestra únicamente los artículos que has marcado con una estrella como "destacados". Generalmente, Joomla usa esta lista para mostrar las publicaciones más importantes en la página de inicio (Home).
- **Cómo se usa:**
  - Puedes crear un artículo nuevo directamente aquí con **`+ New`**, o ir al listado general de *Articles* y hacer clic en el ícono de la estrella junto a cualquier artículo existente para que aparezca automáticamente en esta vista.
  ![alt text](image-2.png)

---

## 4. Fields (Campos personalizados)
- **Para qué sirve:** Permite añadir datos estructurados extra a tus artículos más allá del título y el texto normal (por ejemplo: agregar un campo obligatorio para *Precio*, *Fecha de evento*, *Autor externo* o *Calificación*).
- **Cómo se usa:**
  - Haces clic en **`+ New`**, eliges el tipo de campo (texto, lista desplegable, calendario, color, imagen, etc.) y lo guardas.
  - Una vez creado, ese campo aparecerá como una pestaña nueva cada vez que redactes un artículo para que rellenes el dato fácilmente.
![alt text](image-4.png)
---

## 5. Field Groups (Grupos de campos)
- **Para qué sirve:** Sirve para agrupar varios *Campos personalizados (Fields)* bajo una misma pestaña o sección dentro del editor de artículos, manteniendo el orden cuando tienes muchos campos extra.
- **Cómo se usa:**
  - Creas un grupo con **`+ New`** (por ejemplo, *"Ficha Técnica"*), y luego, al crear o editar tus campos en *Fields*, los asignas a ese grupo para que aparezcan todos juntos en el editor.
![alt text](image-5.png)
---

## 6. Media (Medios)
- **Para qué sirve:** Es el gestor central de archivos multimedia (imágenes, logos, banners, PDFs o documentos) almacenados en tu servidor.
- **Cómo se usa:**
  - **Upload (Subir):** Abre el explorador de tu computadora para subir archivos al sitio.
  - **Create New Folder (Crear nueva carpeta):** Permite crear subcarpetas dentro de `images` (como las que ya vienen por defecto: `banners`, `headers`, `sampledata`) para mantener tus archivos ordenados.
  - **Delete (Eliminar):** Borra archivos seleccionados.
  - En la barra lateral derecha de esta vista puedes buscar archivos por nombre, cambiar entre vista de cuadrícula o lista, y hacer zoom en las miniaturas.
![alt text](image-6.png)
---

## 7. Site Modules (Módulos del sitio)
- **Para qué sirve:** Administra los bloques visuales pequeños que rodean al contenido principal en la página pública que ven los visitantes (menús, formularios de inicio de sesión, buscadores, pies de página).
- **Cómo se usa:**
  - Por defecto vienen 3 activos: **Breadcrumbs** (ruta de navegación en posición `breadcrumbs`), **Main Menu** (menú principal en `sidebar-right`) y **Login Form** (formulario de acceso en `sidebar-right`).
  - Para agregar otro bloque, haces clic en **`+ New`**, eliges el tipo de módulo, le asignas una **Position** (posición dentro de tu plantilla) y defines en qué páginas (**Pages**) debe mostrarse.
  ![alt text](image-7.png)

---

## 8. Administrator Modules (Módulos del administrador)
- **Para qué sirve:** Es exactamente igual que *Site Modules*, pero controla los bloques y paneles internos que ves dentro del área privada de administración (los cuadros que aparecen en el *Home Dashboard*).
- **Cómo se usa:**
  - Aquí se listan los widgets del panel principal como *Sample Data*, *Logged-in Users*, *Latest Actions*, *Recently Added Articles*, *Privacy Dashboard* y *Popular Articles*, ubicados en la posición `cpanel`.
  - Puedes despublicarlos haciendo clic en el círculo verde con check (**Status**), cambiar su orden o crear nuevos paneles internos con **`+ New`**.
![alt text](image-8.png)
---

# Sección: Menus (Menús)

## 9. Manage (Gestionar menús)
- **Para qué sirve:** Permite crear y administrar los diferentes contenedores de menús que tendrá tu sitio web (por ejemplo: un menú superior, un menú lateral o un menú en el pie de página).
- **Cómo se usa:**
  - Por defecto viene creado el **Main Menu** (el menú principal del sitio, con ID 1).
  - Desde esta tabla puedes ver cuántos enlaces tiene cada menú en estado **Published**, **Unpublished** o **Trashed**, y desde el botón **Modules** (**Linked Modules**) puedes vincularlo rápidamente a un módulo para hacerlo visible en una posición de tu plantilla.
![alt text](image-9.png)
---

## 10. All Menu Items (Todos los elementos de menú)
- **Para qué sirve:** Muestra en un solo listado global todos los enlaces o botones de navegación creados en todos los menús del sitio, permitiendo buscar o editar cualquier página sin entrar menú por menú.
- **Cómo se usa:**
  - Usa los filtros superiores (`- Select Menu -` o `Filter Options`) para encontrar un enlace específico.
  - Con el botón **Rebuild** (Reconstruir) arriba, puedes reparar la estructura jerárquica de los submenús si algún enlace falla o se desordena.
![alt text](image-10.png)
---

## 11. Main Menu (Menú principal)
- **Para qué sirve:** Es el menú de navegación principal de tu página pública. Contiene los botones visibles que los visitantes usan para moverse por tu sitio.
- **Cómo se usa:**
  - Por defecto incluye el enlace **Home** (ID 101, marcado con el ícono de casa dorada en la columna *Home*), que apunta a *Articles » Featured Articles* y define cuál es la portada oficial de tu web.
  - Para agregar más secciones a la barra de navegación (como *Nosotros*, *Blog* o *Contacto*), haz clic en **`+ New`** (o en el **`+`** junto a *Main Menu* en la barra lateral), elige el **Menu Item Type** (qué quieres mostrar, ej. un artículo único o una categoría) y guarda.
![alt text](image-11.png)
---

# Sección: Components > Banners (Componentes > Banners)

## 12. Banners (Anuncios)
- **Para qué sirve:** Permite crear, programar y gestionar bloques publicitarios o promocionales (imágenes con enlaces o código HTML) dentro de tu sitio web, llevando un conteo de cuántas veces se muestran y reciben clics.
- **Cómo se usa:**
  - Haz clic en **"Add your first banner"** o **`+ New`**.
  - Sube la imagen del anuncio, pega la URL de destino a donde irá el usuario al hacer clic, asígnale una categoría o cliente y publícalo. Luego deberás activar un módulo de tipo *Banners* para mostrarlo en la web.
![alt text](image-12.png)
---

## 13. Banners: Categories (Categorías de banners)
- **Para qué sirve:** Sirve para agrupar tus anuncios por campañas, ubicaciones o temáticas (por ejemplo: *Promociones Verano*, *Banners Laterales*), facilitando mostrar solo un grupo específico en cada módulo.
- **Cómo se usa:**
  - Al igual que en los artículos, viene con la categoría **"Uncategorised"** por defecto (ID 3).
  - Crea nuevas categorías con **`+ New`** y asígnalas cuando configures cada banner para mantener tus campañas organizadas.
![alt text](image-13.png)
---

## 14. Banners: Clients (Clientes)
- **Para qué sirve:** Permite registrar los datos de las empresas, patrocinadores o anunciantes dueños de los banners que publicas en tu web, además de configurar sus preferencias de seguimiento.
- **Cómo se usa:**
  - Haz clic en **"Add your first client"** o **`+ New`**.
  - Ingresa el nombre del cliente, correo de contacto y define si se registrarán las impresiones (vistas) y clics de sus anuncios. Después podrás vincular cada banner a su cliente correspondiente.
![alt text](image-14.png)
---

## 15. Banners: Tracks (Seguimiento / Estadísticas)
- **Para qué sirve:** Es el panel de reportes estadísticos donde se registran y consultan las métricas de rendimiento de tus banners (cuántas veces se imprimió/mostró un anuncio y cuántos clics recibió por fecha).
- **Cómo se usa:**
  - Una vez que tengas banners activos con el seguimiento (*Tracking*) habilitado en la configuración del banner o cliente, los datos aparecerán automáticamente aquí y podrás exportarlos para entregar reportes a tus anunciantes.
![alt text](image-15.png)
---

# Sección: Components > Contacts (Componentes > Contactos)

## 16. Contacts (Contactos)
- **Para qué sirve:** Permite crear páginas de contacto profesionales o directorios de personal/departamentos, incluyendo información (teléfono, dirección, cargo, redes sociales) y un formulario integrado para que los visitantes envíen correos electrónicos.
- **Cómo se usa:**
  - Haz clic en **`+ New`**, rellena los datos de contacto, vincúlalo opcionalmente a un usuario registrado de Joomla y publícalo. Después puedes enlazarlo desde un ítem de menú para mostrar el formulario en la web.
![alt text](image-16.png)
---

## 17. Contacts: Categories (Categorías de contactos)
- **Para qué sirve:** Organiza tus contactos por departamentos, sucursales o áreas (por ejemplo: *Ventas*, *Soporte Técnico*, *Dirección*), permitiendo mostrar listados separados en el sitio.
- **Cómo se usa:**
  - Crea las áreas con **`+ New`** y selecciona la categoría correspondiente al crear cada ficha de contacto.
![alt text](image-17.png)
---

## 18. Contacts: Fields (Campos personalizados de contactos)
- **Para qué sirve:** Añade información extra personalizada a las fichas de tus contactos más allá de los datos estándar (por ejemplo: *Horario de atención*, *Extensión interna*, *Enlace a LinkedIn* o *Ubicación en mapa*).
- **Cómo se usa:**
  - Haz clic en **`+ New`**, selecciona el tipo de campo y guárdalo para que aparezca disponible al editar cualquier contacto.
![alt text](image-18.png)
---

## 19. Contacts: Field Groups (Grupos de campos de contactos)
- **Para qué sirve:** Agrupa varios campos personalizados de contactos bajo una misma pestaña dentro del editor para mantener ordenada la ficha cuando agregas múltiples datos extra.
- **Cómo se usa:**
  - Crea un grupo con **`+ New`** y asígnalo dentro de la configuración de cada campo en *Contacts: Fields*.
![alt text](image-19.png)
---

# Sección: Components > News Feeds (Componentes > Canales de noticias RSS)

## 20. Feeds (Canales RSS)
- **Para qué sirve:** Permite importar y mostrar automáticamente en tu página web noticias, artículos o actualizaciones provenientes de otros sitios externos mediante sus enlaces RSS/Atom.
- **Cómo se usa:**
  - Haz clic en **`+ New`**, pega la dirección URL del feed RSS de la fuente externa, define cuántos artículos mostrar y publícalo para enlazarlo luego en un menú o módulo.
![alt text](image-20.png)
---

## 21. News Feeds: Categories (Categorías de canales)
- **Para qué sirve:** Clasifica las fuentes RSS externas por temáticas (por ejemplo: *Tecnología*, *Economía*, *Noticias Internacionales*) para mostrarlas ordenadas por secciones.
- **Cómo se usa:**
  - Crea las categorías con **`+ New`** y asígnalas al registrar cada enlace RSS en *Feeds*.
![alt text](image-21.png)
---

# Sección: Components > Smart Search (Componentes > Búsqueda inteligente)

## 22. Index (Índice de búsqueda)
- **Para qué sirve:** Es el motor que analiza y almacena todo el contenido de tu sitio (artículos, categorías, contactos) para ofrecer un buscador interno rápido con autocompletado y sugerencias.
- **Cómo se usa:**
  - Haz clic en el botón superior **Index** (Indexar) para que Joomla escanee todo tu contenido publicado y actualice la base de datos de búsqueda. Desde aquí también puedes limpiar o purgar el índice si borras mucho contenido.
![alt text](image-22.png)
---

## 23. Content Maps (Mapas de contenido)
- **Para qué sirve:** Muestra cómo el buscador inteligente ha clasificado automáticamente tu contenido según su tipo (Artículos, Categorías, Autores, Etiquetas), permitiéndote activar o desactivar ramas enteras en los resultados de búsqueda.
- **Cómo se usa:**
  - Revisa las ramas indexadas y cambia su estado (publicado/despublicado) si deseas excluir, por ejemplo, que los autores o ciertas categorías aparezcan cuando alguien busca en la web.
![alt text](image-23.png)
---

## 24. Filters (Filtros de búsqueda)
- **Para qué sirve:** Permite crear búsquedas personalizadas limitadas solo a ciertas categorías, autores o tipos de contenido (por ejemplo: un buscador exclusivo para la sección de *Blog* o de *Productos*).
- **Cómo se usa:**
  - Haz clic en **`+ New`**, marca las casillas de las categorías o tipos de contenido que deseas incluir y luego vincula ese filtro a un módulo o menú de *Smart Search*.
![alt text](image-24.png)
---

## 25. Search Terms (Términos de búsqueda)
- **Para qué sirve:** Funciona como una herramienta de analítica que registra qué palabras clave escriben los visitantes en el buscador de tu web y cuántos resultados obtuvieron.
- **Cómo se usa:**
  - Primero debes habilitar la recopilación de estadísticas en las opciones (*Options*) de *Smart Search*. Una vez activa, entra aquí para descubrir qué buscan tus usuarios y detectar qué contenido te falta crear.
![alt text](image-25.png)
---

# Sección: Components > Tags (Componentes > Etiquetas)

## 26. Tags (Etiquetas)
- **Para qué sirve:** Permite etiquetar artículos, contactos o categorías con palabras clave transversales (por ejemplo: *#Tutorial*, *#Oferta*, *#2026*) para relacionar contenido de distintas categorías entre sí.
- **Cómo se usa:**
  - Puedes crear las etiquetas previamente aquí con **`+ New`** o escribirlas directamente en el campo *Tags* mientras redactas un artículo; Joomla generará automáticamente páginas que agrupan todo el contenido que comparte la misma etiqueta.
  ![L](image-26.png)