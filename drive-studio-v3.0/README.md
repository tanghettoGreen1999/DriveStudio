# Drive Studio — v3.0 (OLED Dark & Spotify-Inspired Motion)

## Novedades de la v3.0
1. **Estética negro puro OLED (`#050505`) y filas limpias sin tarjetas pesadas:** Inspirada en la grabación de referencia (`video_1.mp4`), con filas compactas de 56px, separadores sutiles y halo ambiental dinámico derivado de la carátula activa.
2. **Reproductor de Música estilo Spotify con gestos:**
   - Cabecera estilo playlist con botón de descarga global (`⬇`), aleatorio (`🔀`) y Play circular verde/dorado.
   - Apertura a pantalla completa ocultando el dock inferior, con botón superior `⌄` y **gesto de arrastrar hacia abajo (`touchstart`/`touchmove`/`touchend`)** para minimizar suavemente al mini-player.
   - Deslizar horizontalmente la portada cambia de canción (`Siguiente` / `Anterior`) con animación de carrusel.
   - Tarjeta inferior de **Letra** expandible a pantalla completa con línea activa sincronizada, y hoja deslizable de **Fila de reproducción** con modo **Editar** (seleccionar múltiples pistas, mover hacia arriba o eliminar de la cola).
   - Botón `✓` verde en pistas descargadas offline con diálogo de confirmación **¿Eliminar de descargas?** para borrar de IndexedDB al instante.
3. **Lector interno real para PDF, EPUB, TXT y MD:**
   - Extrae y renderiza texto real de archivos `.epub` (descomprimiendo el ZIP interno con `DecompressionStream` nativo del navegador sin depender de librerías externas), `.txt` y `.md` con temas **Noche / Sepia / Papel** y ajuste de fuente.
   - Para **PDF**, renderiza con visor interno de doble modo (objeto/iframe PDF nativo + botón de descarga offline y eliminación directa de descarga desde el propio lector).
4. **Visor de Cine y Películas rápido y sin bloqueos:**
   - Evita descargar archivos de video de varios GB en RAM antes de reproducir: usa el reproductor embebido directo de Google Drive (`/preview`) para reproducción instantánea en streaming, o reproducción nativa `<video>` local instantánea si la película está descargada en modo Offline.
