# Drive Studio — v3.6

## Novedades de la v3.6
1. **Visibilidad fiable en Safari y detección amplia de audio:** Soporta más extensiones/MIME de audio y conserva el índice de archivos en `IndexedDB` para evitar que al abrir en Safari aparezca vacío antes de sincronizar.
2. **Controles de video integrados dentro del cuadro:** Los botones `-10s`, `+10s`, `Girar`, `Bloquear` y `Pantalla completa` se superponen dentro del propio recuadro del video.
3. **Dock inferior con animación suave al contraerse y sin contracción inmediata al tocar un ícono:** Al tocar una pestaña del dock se cambia de vista sin retraer de golpe; la contracción ocurre de forma animada (`max-width`, `width` y `opacity` escalonada) al pulsar el botón activo o deslizar.
4. **Lector de PDF integrado:** Visor PDF con barra de controles integrada (zoom, descarga/eliminación offline y apertura limpia).
5. **Velocidad de animación configurable:** En Configuración (`☰`) puedes elegir entre **Muy lenta**, **Lenta**, **Normal** y **Rápido**.
6. **Pestaña "Series" configurable en Películas:** Añadida la pestaña **Series** dentro de Películas con su propia vinculación de carpetas independiente (`state.linkedFolders.series`).
7. **Icono de app exportable a pantalla de inicio:** Configurado `manifest.json` (`any` + `maskable`) y `<link rel="apple-touch-icon">` para exportarse limpio desde Safari/Chrome a la pantalla de inicio.
8. **Botón flotante "Subir archivo" en Mi Unidad:** Botón flotante translúcido `+ Subir` en *Carpetas y archivos* para subir archivos sin depender de botones estáticos.
