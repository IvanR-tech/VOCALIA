# Vocalia — Karaoke • Bar & Lounge

Sitio estático (HTML + Tailwind CDN) que funciona como vitrina de un proyecto de IA.
Páginas internas: Inicio, Nosotros, Menú, Servicios y Reservar (navegación por `#hash`).

## Estructura
- `index.html` — página completa (estilos y scripts incluidos)
- `assets/img/` — fotos y animaciones (WebP/JPG)
- `vercel.json` — caché de assets y cabeceras básicas

## Local
Abre `index.html` en el navegador, o ejecuta `npx serve .`

## Despliegue
Vercel detecta el proyecto como sitio estático: Framework "Other", sin comando de build y directorio de salida vacío (raíz).

## Pendiente antes de producción
Datos de contacto y WhatsApp son de ejemplo; formularios aún no guardan datos (solo abren WhatsApp).
