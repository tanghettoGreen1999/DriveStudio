# Drive Studio — v1.0

Portal ejecutivo de **Google Drive** diseñado para gestionar carpetas compartidas de clientes de agencia y organizar tu biblioteca personal de **Música FLAC**, **Cine y Videos** y **Libros** en una interfaz editorial *Liquid Glass* optimizada para móvil y escritorio.

## Características principales (v1.0)
- **Cabecera limpia + Panel de Configuración (`☰`):** Control de modo Oscuro/Claro, densidad (Cuadrícula/Lista), opacidad *Liquid Glass*, calidad de audio, conexión con Google Drive y respaldo JSON.
- **Inicio con Carrusel de Carpetas Compartidas:** Fila desplazable con portadas personalizables por carpeta (subiendo foto local, pegando URL o usando fondos predefinidos).
- **Mi Unidad completa:** Navegación jerárquica real por carpetas y subcarpetas con *breadcrumbs* interactivos y vista plana de todos los archivos.
- **Módulos especializados con Carpetas Vinculadas:**
  - **Agencia / Compartidos:** Vista por cliente y enlaces activos listos para compartir.
  - **Música (FLAC):** Álbumes, playlists, pistas, cola interactiva, reproductor inmersivo y ficha técnica (`kHz`, `bit-depth`, `bitrate`).
  - **Cine y Videos:** Catálogo visual con *Spotlight* para continuar viendo y reproductor integrado.
  - **Biblioteca:** Estantería digital con lector integrado (temas Noche, Sepia y Papel).
- **Dock móvil reactivo al scroll:** Se contrae suavemente al bajar y se integra en una sola línea con la píldora de reproducción activa.

## Despliegue rápido en GitHub + Cloudflare Pages
1. Crea un repositorio nuevo en **GitHub** (por ejemplo, `drive-studio`) y sube todos los archivos de esta carpeta.
2. En **Cloudflare Pages**, selecciona **Create a project → Connect to Git** y elige tu repositorio.
3. Configuración de compilación:
   - **Framework preset:** `None`
   - **Build command:** *(dejar vacío)*
   - **Build output directory:** `/`
4. Haz clic en **Save and Deploy**.

## Conectar tu cuenta real de Google Drive
1. Entra a [Google Cloud Console](https://console.cloud.google.com/) y crea un proyecto (o usa uno existente).
2. Habilita **Google Drive API** en *APIs & Services → Library*.
3. Crea credenciales **OAuth 2.0 Client ID** (tipo *Web application*):
   - Agrega tu dominio de Cloudflare Pages (ej. `https://drive-studio.pages.dev`) y `http://localhost:8080` en **Authorized JavaScript origins**.
4. Abre **Drive Studio**, pulsa el botón **`☰` (arriba a la izquierda)**, pega tu **Google OAuth Client ID** en la sección *Conexión Google Drive* y pulsa **Conectar Google Drive**.
