# Drive Studio — v3.4

## Mejoras de la v3.4
1. **Visor de video, PDF y libros a pantalla completa (como el reproductor de música):** Al abrir un video, PDF o libro desde el primer clic, ocupa la pantalla completa con gesto de arrastrar hacia abajo para cerrar, manteniendo el dock comprimido accesible.
2. **Pausa automática de música al entrar a lectura:** Al abrir un PDF o libro en modo lectura, si había música sonando se pausa automáticamente y el dock de reproducción musical se oculta mientras lees; al cerrar el lector, puedes retomar cuando quieras.
3. **Icono de Google Drive en Mi Unidad y subida directa de archivos:** Se reemplazó el ícono genérico de archivo por el triángulo de Google Drive y se añadió el botón **+ Subir archivo** en *Carpetas y archivos* (`drive.file` scope + subida multipart a Google Drive).
4. **Persistencia real de descargas en IndexedDB:** Se unificó la base de datos `DriveStudioOfflineDB` entre versiones para que las descargas offline no desaparezcan al actualizar la app.
5. **Sin límite artificial de 99 pistas en Música:** Se amplió el renderizado y paginación hasta 1,000 archivos en Drive y hasta 500 pistas visibles en Música FLAC.
6. **Icono centrado en el dock reducido:** Se corrigió la geometría (`padding: 0`, `width: 44px`, `height: 44px`, `justify-content: center`) de `.mobile-dock.with-player` para que el ícono activo quede perfectamente centrado.
