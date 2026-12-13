# Drive Studio — v2.5.1

Versión corregida y auditada:
- **Sintaxis JavaScript verificada:** Reparadas las expresiones regulares (`safeMediaUrl`, `parseLyricsLines`, `cleanMovieTitle`) que impedían ejecutar el `<script>` en la versión anterior.
- **Notificaciones visibles (`showToast`) en OAuth:** Muestra cualquier error o estado de Google Sign-In directamente en pantalla sin depender del cajón de Configuración.
- **Sanitización XSS (`escapeHtml` / `safeMediaUrl`)** en carpetas, archivos, pistas, breadcrumbs, perfiles y letras.
- **Exportación segura de configuración** sin exponer `accessToken` ni credenciales de sesión, e importación validada.
- **Reproducción por ID de pista** y gestión limpia de `ObjectURL` y Service Worker (`v2.5.1`).
