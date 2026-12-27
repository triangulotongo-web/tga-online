# Web de TGA Studios (tga-online.online)

HTML y CSS sin programas que instalar. Sin JavaScript, cookies ni nada de otras páginas.

- `index.html`: portada y lista de juegos.
- `juegos/<juego>/index.html`: una página por juego.
- `soporte/`, `privacidad/`, `404.html`.
- `estilo.css`: colores (arriba del todo) y diseño.
- `video/`: el tráiler de cada juego (MP4, 1080p, menos de 30 MB). La página que lleve vídeo necesita `media-src 'self'` en su línea de `Content-Security-Policy`.
- `img/`: cada captura en dos tamaños, `nombre.webp` (1600 × 900) y `nombre-800.webp` (800 × 450).

## Verla en este ordenador

    python -m http.server 5192

Desde esta carpeta, y abrir http://localhost:5192. Con doble clic en `index.html` no se ve bien.

## Añadir un juego

1. Copia `juegos/ceniza-de-toledo/` con el nombre del juego nuevo y cambia textos, imágenes, título, descripción y las direcciones de `canonical` y `og:url`.
2. En `index.html`, copia el `<li>` de Ceniza de Toledo dentro de «Juegos» y cámbialo.
3. Añade la dirección a `sitemap.xml`.
4. Si hace falta, añade sus preguntas a `soporte/index.html`.

El menú y el pie se repiten en todas las páginas: si cambias uno, cámbialo en todas.

## Cuando salga Ceniza de Toledo

Cambiar «Aún sin fecha», «previsto» y «Todavía no se puede descargar» en la portada, la página del juego y Soporte.

## Dominio

En IONOS, **no tocar los registros MX ni el TXT de SPF**: son los del correo.
