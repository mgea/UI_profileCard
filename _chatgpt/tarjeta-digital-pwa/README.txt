TARJETA DIGITAL PWA

Archivos:
- index.html: SPA (HTML, CSS y JavaScript).
- autoload.json: datos de ejemplo cargados automáticamente.
- manifest.webmanifest: configuración PWA.
- sw.js: Service Worker y caché básica.
- icon.svg: icono de la aplicación.

Ejecución:
1. Descomprime la carpeta en tu servidor web.
2. Sirve la carpeta desde HTTPS (o localhost durante desarrollo).
3. Abre index.html desde la URL del servidor.
4. Edita autoload.json para personalizar el perfil.

Importante:
- fetch('./autoload.json') y los Service Workers no funcionan correctamente al abrir
  el archivo con file://. Usa un servidor local, por ejemplo:
      python -m http.server 8000
  y visita http://localhost:8000
- La instalación PWA requiere HTTPS o localhost.
- Font Awesome e Inter se cargan desde CDN; requieren conexión a Internet.
- Sustituye las URLs de ejemplo (example.com) por tus enlaces reales.
