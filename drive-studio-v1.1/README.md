# Drive Studio — v1.1 (Live Google Drive Sync)

Portal ejecutivo de **Google Drive** sincronizado con tu cuenta real de Google mediante OAuth 2.0, sin datos de ejemplo ni cuentas falsas precargadas.

## Novedades de la v1.1
- **Sin datos ni cuentas demo:** Al iniciar sesión con Google Drive, se carga tu perfil real (`userinfo`), tus carpetas, tus archivos compartidos y los archivos reales de Música (FLAC/Audio), Cine/Videos y Biblioteca.
- **Carpetas vinculadas reales:** Selecciona las carpetas de tu Google Drive que alimentan **Música**, **Cine y Videos** y **Biblioteca** (o muestra todos los archivos detectados de ese tipo si aún no marcas carpetas).
- **Reproducción y descarga directa desde Drive:** Reproduce audio y video o abre/descarga archivos directamente desde Google Drive usando tu token de sesión.
- **Margen inferior móvil corregido:** Holgura extra en móvil (`padding-bottom` con `safe-area-inset-bottom`) para que las listas no queden tapadas por el dock o el navegador.
