# Drive Studio — v3.3

## Mejoras de la v3.3
1. **Dock móvil expandible y reversible:** Al tocar el botón activo cuando el dock está comprimido junto al reproductor, se despliega el dock completo de pestañas y permite volver a cualquiera de ellas sin trabarse.
2. **Persistencia de sesión al actualizar:** Guarda perfil, estado de sesión y índice en `localStorage` + `IndexedDB`, y al recargar renueva silenciosamente (`prompt: ''`) sin perder tu cuenta visible.
3. **Auto-actualización e Historial de versiones:** En Configuración (`☰`) se incluye interruptor de *Auto-actualización* (comprueba y aplica `Service Worker` + resincronización periódica) y un *Historial de actualizaciones* que registra qué hizo cada versión instalada.
4. **Preparación / precarga real de carátulas FLAC:** Lee cabeceras FLAC (`METADATA_BLOCK_PICTURE` y `STREAMINFO`), imágenes locales (`cover.jpg`, `folder.jpg`, etc.) y un botón manual **Preparar carátulas** dentro de Música FLAC con contador de progreso en vivo.
5. **Lector interno de PDF y libros funcional:** Renderiza PDFs mediante `blob:` URL en `<embed>`/`<iframe>` o visor de páginas/texto, y extrae texto de `EPUB`, `TXT`, `MD` y `HTML` con temas *Noche / Sepia / Papel*, tamaño de fuente y descarga/eliminación *offline*.
6. **Ventanas flotantes estilo hoja ascendente (bottom-to-top) con dock comprimido:** Los visores y paneles se despliegan desde abajo hacia arriba manteniendo un dock comprimido de navegación rápida accesible en todo momento.
7. **Pestañas musicales ampliadas con selector de vista propio:** En Música FLAC ahora tienes **Canciones**, **Álbumes** (con alternador **Cuadrícula / Lista** propio), **Artistas / Carpetas** (con alternador **Cuadrícula / Lista**) y **Playlists**.
