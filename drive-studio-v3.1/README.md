# Drive Studio — v3.1

## Novedades de la v3.1
1. **Dock móvil doble con desplazamiento translúcido:** El dock de navegación se contrae al botón activo y desplaza suavemente para dar paso a la píldora del reproductor al lado, con cristal translúcido (`backdrop-filter: blur(28px) saturate(180%)`) que deja ver el contenido detrás.
2. **Colores dinámicos del álbum/portada y modo claro/oscuro legible:** Extrae el color dominante de la carátula activa (`--ambient-r, --ambient-g, --ambient-b`) para los acentos y resplandor de la app, con contraste corregido tanto en modo oscuro OLED como en modo claro.
3. **Reproductor de video integrado completo:** Pantalla completa (`requestFullscreen` / `webkitEnterFullscreen`), rotar/dar vuelta (`90°`), bloqueo táctil de pantalla con candado, adelantar y retroceder 10 segundos (`-10s` / `+10s`), y soporte offline.
4. **Lector de libros y PDF integrado:** Visor embebido para PDF, EPUB (extracción nativa de texto), TXT y MD con temas Noche/Sepia/Papel, tamaño de fuente y gestión de descarga offline (guardar y eliminar desde ahí mismo).
5. **Sesión persistente y gesto de retroceso controlado:** Mantiene perfil, tema y caché en `localStorage` / `IndexedDB` con renovación silenciosa, además de `history.pushState` / `popstate` y gesto horizontal desde el borde izquierdo para volver dentro de la app sin salir a otra página.
