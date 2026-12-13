# Drive Studio — v2.2

## Cambios en v2.2
- Se desactivó el zoom por doble toque / doble clic (`maximum-scale=1.0, user-scalable=no`, `touch-action: manipulation` y control de doble toque en JS) para que tocar botones o pestañas rápidamente en el teléfono no haga zoom accidental.
- Se actualizó el `Service Worker` a `drive-studio-v2.2.0` para evitar que quede cacheada la versión anterior.
