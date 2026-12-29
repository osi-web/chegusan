**Español** · [English](README.en.md)

# Chegusan

Demo de pedidos online para una sanguchería con varias sucursales: catálogo, carrito y un pedido que llega armado por WhatsApp al local elegido.

**[Abrir la demo](https://chegusan.vercel.app)**

![Portada de Chegusan](docs/portada.jpg)

> Chegusan es una marca ficticia. Los precios, teléfonos y sucursales son de ejemplo.

## Qué hace

- **Catálogo** agrupado por categoría.
- **Carrito** que se conserva al cerrar la página.
- **Pedido por WhatsApp:** valida los datos, arma el mensaje con productos, total y dirección, y lo dirige a la sucursal elegida.
- **Menú por sucursal** en `/local/[id]`, pensado para el código QR de cada local.
- **Mapa** con todas las sucursales.

## Decisiones técnicas

- **Lo justo de JavaScript.** Las páginas son Server Components; solo son de cliente las partes interactivas, como el carrito, el formulario y el mapa.
- **HTML nativo antes que librerías.** El carrito usa `<dialog>` y el formulario, la validación del navegador con `:user-invalid`.
- **Sin servidor para el pedido.** El enlace de WhatsApp se arma en el navegador, así que no hay API ni datos guardados.
- **Datos separados de la interfaz.** `src/lib/data.ts` expone funciones `async` con datos de ejemplo. Se pueden cambiar por una base de datos sin tocar los componentes.
- **Mapa sin clave.** Leaflet con OpenStreetMap.

## Tecnologías

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 y Leaflet. Publicada en Vercel.

## Correr en tu computadora

```bash
npm install
npm run dev
```

Abrí <http://localhost:3000>. No necesita variables de entorno.

## Estructura

```
src/
├─ app/            páginas: inicio, productos, checkout, locales y local/[id]
├─ components/     carrito, formulario, mapa, navegación y tarjetas
├─ context/        estado del carrito (useReducer + localStorage)
└─ lib/            tipos y datos de ejemplo
```

## Quién la hizo

[Osi](https://github.com/osi-web), desarrollador web full stack en Mar del Plata. Más trabajos en [osiweb.com.ar](https://osiweb.com.ar).

Mapa © [colaboradores de OpenStreetMap](https://www.openstreetmap.org/copyright).
