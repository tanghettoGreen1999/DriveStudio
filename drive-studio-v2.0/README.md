# Drive Studio — v2.0

## Mejoras principales en v2.0
1. **Liquid Glass auténtico y sin bulto:** Tarjetas compactas, vidrio translúcido real con brillo especular (`backdrop-filter: blur(28px) saturate(180%)`), botones refinados y jerarquía visual limpia.
2. **Carátulas FLAC reales:** Extrae automáticamente la portada embebida (`METADATA_BLOCK_PICTURE`) leyendo únicamente los primeros KB del archivo FLAC en Drive, además de detectar carátulas locales (`cover.jpg`, `folder.jpg`, `front.png`) en la misma carpeta y mostrar especificaciones técnicas (`kHz` / `bit-depth`).
3. **Carpetas vinculadas con buscador e inclusión recursiva de subcarpetas:** Al marcar una carpeta en el selector con búsqueda instantánea, todas sus subcarpetas y niveles anidados quedan vinculados automáticamente.
4. **Descarga y modo Offline en IndexedDB:** Descarga carpetas completas o pistas individuales desde el menú de carpeta (`•••`) o desde **Configuración → Almacenamiento Offline** para reproducir música y abrir archivos sin internet.
5. **Sesión persistente:** Guarda el token activo y renueva silenciosamente (`prompt: ''`) sin obligarte a iniciar sesión cada vez que abres o actualizas la app, y mantiene el último catálogo sincronizado en caché local.
6. **Animaciones fluidas:** Transiciones suaves en el dock móvil colapsable, apertura de tarjetas, modales y cambio entre vistas.
