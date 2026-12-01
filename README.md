# Posterizador carta

PWA que divide una imagen en varias hojas tamaño carta (con margen y solape para pegar) y la exporta a Word (.docx).

Archivos: `index.html` (toda la app), `manifest.webmanifest`, `sw.js` (funciona sin internet), `icons/`.
Sin dependencias ni build: se sube tal cual a GitHub y Vercel lo publica como sitio estático.
Al cambiar `index.html`, sube también `sw.js` cambiando `posterizador-vN. al siguiente número` para que los teléfonos tomen la versión nueva.
