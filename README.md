# Landing · El Jardín de Moni

Página estática: HTML y CSS, sin librerías ni proceso de build. Lo que hay en esta carpeta es lo que se publica.

## Contenido

| Archivo o carpeta | Qué es |
|---|---|
| `index.html` | Redirige a `familias/` |
| `familias/index.html` | La landing |
| `img/` | Logo (SVG) y fotos de las salas |
| `video/` | Videos comprimidos para web y sus portadas (`.jpg`) |
| `vercel.json` | Solo se usa si algún día se publica en Vercel. En GitHub Pages no tiene efecto |

Todas las rutas son relativas (`../img/...`). Por eso la landing funciona igual en un dominio propio que en `usuario.github.io/repo/`.

## Publicar en GitHub Pages
1. Crear un **repo nuevo** y subir el contenido de esta carpeta a la raíz.
   **No usar el repo de `info.eljardindemoni.com.ar`.**
2. En el repo nuevo, ir a Settings → Pages → Branch `main` / carpeta `/root`.
3. La URL queda así: `https://<usuario>.github.io/<repo>/familias/`

## Antes de pautar
- Completar `MEDICION.PIXEL_ID` y `MEDICION.API` arriba de todo en `familias/index.html` (ver `../panel/README.md`).
- El WhatsApp ya está cargado: `WA_NUMERO = 5491165363625`.
- Cambiar `og:image` por la URL absoluta de la imagen, para que se vea la vista previa al compartir el link.
- Sacar `noindex` cuando la landing esté aprobada.
- La base de leads, CAPI y el panel van en el proyecto `../panel` en Vercel, porque GitHub Pages no corre código de servidor.
- `privacidad/` es la página de privacidad. Está enlazada desde el formulario y desde el footer.
