# Drive Studio — v2.5

Versión corregida y auditada:
- **Sanitización XSS (`escapeHtml` / `safeUrl`)** en carpetas, archivos, pistas, breadcrumbs, perfiles y letras.
- **Exportación segura de configuración** sin exponer `accessToken` ni credenciales de sesión, e importación validada.
- **Reproducción por ID de pista** (corrige desfase de índices con búsqueda activa o dentro de la pestaña Cola).
- **Gestión limpia de `ObjectURL`** en vistas previas de video/PDF y descarga de configuración.
- **Sin `e.preventDefault()` en `touchend`** para evitar bloqueos táctiles en móviles iOS/Android.
- **Service Worker actualizado (`v2.5.0`)** para forzar refresco limpio en Cloudflare/GitHub.
