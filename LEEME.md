# Web de Datos Alisios · guía rápida

Esta carpeta es la web completa. No hay que instalar nada: son archivos de texto.

| Archivo | Para qué sirve |
|---|---|
| `index.html` | Todos los textos de la web. Es el que se edita. |
| `styles.css` | El diseño (colores, tipos de letra, adaptación a móvil). Normalmente no se toca. |
| `aviso-legal.html`, `privacidad.html` | Páginas legales, en borrador, con datos por completar. |
| `CNAME` | Indica a GitHub que la web es datosalisios.com. No se toca. |

## 1. Publicar la web (una sola vez)

**a) Cuenta y repositorio en GitHub (gratis)**
1. Cree una cuenta en github.com con equipo@datosalisios.com. El usuario elegido es `Equipo-datos-alisios`.
2. Pulse **New repository**. Nombre: `web`. Márquelo como **Public** (con el plan gratuito, GitHub Pages solo funciona con repositorios públicos). Cree el repositorio.
3. Pulse **uploading an existing file**, arrastre todos los archivos de esta carpeta (no la carpeta, sino su contenido) y pulse **Commit changes**.

**b) Activar la web**
1. En el repositorio: **Settings → Pages**.
2. En **Source** elija **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarde.
3. En **Custom domain** escriba `datosalisios.com` y guarde.

**c) Apuntar el dominio desde OVH**
En OVH: **Dominios → datosalisios.com → Zona DNS**.
1. Elimine los registros `A` y `AAAA` del dominio principal y del `www` que OVH haya puesto por defecto (los de la página de aparcamiento).
2. **No toque** los registros `MX`, `TXT` ni los de nombre `_domainkey` o similares: son los del correo.
3. Añada cuatro registros de tipo `A` para el dominio principal (campo subdominio vacío), uno por cada IP:
   `185.199.108.153` · `185.199.109.153` · `185.199.110.153` · `185.199.111.153`
4. Añada un registro `CNAME` para `www` que apunte a `equipo-datos-alisios.github.io.` (es el usuario de GitHub en minúsculas, seguido de `.github.io.`; mantenga el punto final si OVH lo pide).
5. Espere. Los cambios de DNS pueden tardar hasta 24 horas.
6. Cuando GitHub reconozca el dominio, en **Settings → Pages** marque **Enforce HTTPS**.

**d) Que el formulario llegue a su correo**
1. Entre en web3forms.com, escriba equipo@datosalisios.com y pida una clave (le llega por correo).
2. En `index.html` busque `TU_CLAVE_DE_WEB3FORMS` y sustitúyalo por la clave.
3. Envíe un mensaje de prueba desde la web.

## 2. Cambiar los textos (cada vez)

1. Entre en el repositorio en GitHub y abra `index.html`.
2. Pulse el **lápiz** (Edit this file).
3. Use Ctrl+F para encontrar el texto. Cada sección empieza con un comentario `EDITAR AQUÍ`.
4. Cambie solo lo que está entre etiquetas, por ejemplo entre `<h3>` y `</h3>`. No borre los signos `<` y `>`.
5. Pulse **Commit changes**. En uno o dos minutos la web está actualizada.

Para **añadir** un servicio, proyecto o persona, copie un bloque completo y péguelo debajo. Para **deshacer** un error, abra el archivo, pulse **History** y restaure la versión anterior.

## 3. Subir archivos nuevos o cambiados (por ejemplo, desde esta carpeta)

1. Entre en el repositorio en GitHub y pulse **Add file → Upload files**.
2. Arrastre los archivos que han cambiado (no la carpeta). Si ya existe un archivo con el mismo nombre, GitHub lo sustituye.
3. Pulse **Commit changes**. En uno o dos minutos la web está actualizada. Si no ve el cambio, recargue con Ctrl+F5.

Para añadir una foto, súbala igual y use el nombre que haya puesto en `index.html`.

## 3 bis. Cambiar colores o tipo de letra

Los colores y la letra están en las primeras líneas de `styles.css`, en el bloque `:root`. Cambie el código de color (por ejemplo `#1F3A5F`) y suba el archivo como en el punto anterior.

Paleta actual: azul atlántico `#1F3A5F`, verde azulado `#2E8B8B`, arena `#C9A66B` y bruma `#CFE8E8`. Letra: Inter.

## 3 ter. Poner las imágenes de los proyectos

La sección «Proyectos» de la página principal es una fila de imágenes con flechas. Cada imagen enlaza con su proyecto en la página `proyectos.html`.

1. Prepare una imagen por proyecto (JPG o PNG, mejor horizontal, de unos 1200 × 900 píxeles y menos de 300 KB).
2. Llámela `proyecto-1.jpg`, `proyecto-2.jpg`... según el orden en que aparecen los proyectos.
3. En GitHub, dentro del repositorio, pulse **Add file → Create new file**, escriba `img/` en el nombre (se crea la carpeta) y súbalas con **Add file → Upload files** a esa carpeta `img`.
4. Mientras una imagen no exista, se ve un cuadro de color con el número del proyecto.

Si la imagen es un PNG, cambie `.jpg` por `.png` en `index.html` y en `proyectos.html` (busque `img/proyecto-`).

## 4. Antes de dar la web por terminada

- Confirmar con cada cliente qué proyectos se pueden mostrar y con qué nombre.
- Rellenar los datos entre corchetes del aviso legal y de la política de privacidad, y pedir a una gestoría que los revise.
- Añadir las fotos (instrucciones en el comentario de la sección Nosotros).
- La letra Inter se carga desde los servidores de Google. Más adelante conviene alojarla en la propia web, por privacidad.
