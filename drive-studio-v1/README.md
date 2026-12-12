# Drive Studio — v1.0 (Cloudflare Workers Static Assets)

Portal ejecutivo de **Google Drive** diseñado para gestionar carpetas compartidas de clientes de agencia y organizar tu biblioteca personal de **Música FLAC**, **Cine y Videos** y **Libros** en una interfaz editorial *Liquid Glass* optimizada para móvil y escritorio.

## Estructura lista para GitHub + Cloudflare (`npx wrangler deploy`)
Sube todos los archivos de este `.zip` **directamente a la raíz** de tu repositorio en GitHub (`tanghettoGreen1999/DriveStudio`):

- `wrangler.jsonc` — Configura el Worker `drivestudio` sirviendo los archivos estáticos desde la raíz (`.`) con soporte nativo para rutas SPA (`not_found_handling: "single-page-application"`).
- `index.html` — Aplicación completa v1.0.
- `logo.svg` — Isotipo de Drive Studio.
- `manifest.json` y `sw.js` — Configuración PWA y Service Worker.
- `_headers` — Cabeceras de seguridad y caché.

> Nota: Se eliminó `_redirects` porque `not_found_handling: "single-page-application"` en `wrangler.jsonc` resuelve las rutas de SPA sin provocar el bucle de redirección (`error 100324`).
