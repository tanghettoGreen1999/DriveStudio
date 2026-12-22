# Drive Studio — v3.7

## Novedades de la v3.7
1. **Estabilidad en Safari tras actualizar:** Respalda también el índice de archivos (`driveIndexBackup`) en `localStorage` además de `IndexedDB` para que Safari no muestre las pestañas vacías al recargar o actualizar.
2. **Visor de PDF integrado sin descarga forzada:** En Safari/iOS evita forzar la descarga externa y muestra el PDF en visor integrado (`https://drive.google.com/file/d/<id>/preview` o vista de texto/páginas limpia dentro del modal) en lugar de disparar descargas externas.
3. **Animaciones al intercambiar de pestañas en el dock:** Cada botón del dock inferior anima su escala, rebote y brillo al activarse (`dockTabPop`).
4. **Sin botón flotante de música:** Eliminado el botón flotante de música de las vistas de video/lector para mantener limpia la pantalla.
5. **Pestaña "Archivos sin conexión" en Mi Unidad:** Añadida la pestaña **Archivos sin conexión** en la barra superior de *Mi Unidad* para ver y administrar los archivos guardados en `IndexedDB`.
