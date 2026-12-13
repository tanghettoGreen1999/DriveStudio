# Drive Studio — v1.2 (Root Drive ID & Full Sync Fix)

## Correcciones en v1.2
1. **Client ID configurado por defecto:** `615801039350-5u1921f6fitm1jrclp6nigj2ecg0eq53.apps.googleusercontent.com` ya viene precargado.
2. **Solución al bug de "Sin carpetas aquí (0)" en Mi Unidad:** En la API de Google Drive v3, la carpeta raíz (`root`) devuelve su ID real (por ejemplo `0AJx...`) en el campo `parents` de cada archivo/carpeta, **no** la cadena literal `"root"`. Ahora la app consulta `GET /drive/v3/files/root?fields=id` al iniciar sesión y mapea ese ID real hacia `'root'`, además de paginar (`nextPageToken`) hasta traer todos los archivos y carpetas de tu unidad y unidades compartidas (`includeItemsFromAllDrives=true&supportsAllDrives=true`).
3. **Diagnóstico visible de errores de API:** Si Google Drive API no está habilitada en Google Cloud o devuelve error 403/401, la interfaz muestra el mensaje exacto de Google en pantalla.
