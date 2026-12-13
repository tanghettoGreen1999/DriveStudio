# Drive Studio — v3.5

## Novedades de la v3.5
1. **Legibilidad mejorada en modo claro:** Fondos claros definidos, textos secundarios de alto contraste (`#1f2937` / `#4b5563`) y superficies translúcidas con legibilidad garantizada en modo claro y oscuro.
2. **Reordenamiento directo en la fila sin botón Editar:** Mantén presionado o arrastra un ítem (`pointerdown` / `touchmove`) dentro de la fila para moverlo suavemente por la cola con animación fluida.
3. **Botón Aleatorio con animación y color activo:** Cambia de color al tono dinámico del álbum con brillo y escala elástica al activarse o desactivarse.
4. **Mayor compatibilidad de audio / FLAC:** Si el audio nativo del navegador rechaza un códec FLAC o formato de Drive, recurre automáticamente a decodificación Web Audio / streaming embebido de respaldo.
5. **Carpetas vinculadas persistentes y acceso directo minimalista:** Guarda `linkedFolders` en `localStorage` y en `IndexedDB` (`meta`), y coloca como primer ítem de las pestañas de Música/Álbumes/Colecciones un botón minimalista de carpeta con engrane (`📁⚙`) para vincular carpetas.
6. **Pestaña "Música", buscador más amplio y botón `X` para limpiar rápido:** Renombrada la pestaña a **Música**, ampliado el ancho del buscador y añadida una `X` rápida para borrar el texto al instante.
7. **Persistencia de carátulas en IndexedDB:** Guarda las carátulas extraídas y portadas en `IndexedDB` (`meta`) para que no se pierdan al actualizar.
8. **Gestos horizontales en el dock:** Desliza hacia la derecha sobre la zona inferior para expandir el dock de pestañas, o hacia la izquierda para retraerlo y mostrar la píldora de reproducción.
9. **Películas en cuadrícula de 4 columnas por defecto (configurable), portada editable, pausa automática al reproducir y botón `✕` flotante:** Muestra 4 columnas por defecto (con selector `4 col` / `2 col`), permite asignar portada/carátula a cada película, pausa la música al iniciar el video y ofrece un botón flotante `✕` visible para cerrar.
10. **Lectura en una sola vista limpia:** El lector muestra directamente el contenido en una única visualización limpia sin duplicar paneles.
