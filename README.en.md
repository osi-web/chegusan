[Español](README.md) · **English**

# Chegusan

Online ordering demo for a sandwich shop with several branches: catalog, cart, and an order that reaches the chosen branch through WhatsApp, already written out.

**[Open the demo](https://chegusan.vercel.app)** (interface in Spanish)

![Chegusan home page](docs/portada.jpg)

> Chegusan is a fictional brand. Prices, phone numbers and branches are sample data.

## What it does

- **Catalog** grouped by category.
- **Cart** that survives closing the page.
- **WhatsApp ordering:** validates the details, writes the message with items, total and address, and addresses it to the chosen branch.
- **Menu per branch** at `/local/[id]`, meant for each shop's QR code.
- **Map** with every branch.

## Technical decisions

- **Only the JavaScript it needs.** Pages are Server Components; only the interactive parts, such as the cart, form and map, run on the client.
- **Native HTML before libraries.** The cart uses `<dialog>`, and the form relies on browser validation with `:user-invalid`.
- **No server for orders.** The WhatsApp link is built in the browser, so there is no API and no stored data.
- **Data kept apart from the UI.** `src/lib/data.ts` exposes `async` functions with sample data. They can be swapped for a database without touching the components.
- **Map without an API key.** Leaflet with OpenStreetMap.

## Stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 and Leaflet. Deployed on Vercel.

## Run it locally

```bash
npm install
npm run dev
```

Open <http://localhost:3000>. No environment variables needed.

## Structure

```
src/
├─ app/            pages: home, products, checkout, branches and local/[id]
├─ components/     cart, form, map, navigation and cards
├─ context/        cart state (useReducer + localStorage)
└─ lib/            types and sample data
```

## Author

[Osi](https://github.com/osi-web), full stack web developer in Mar del Plata, Argentina. More work at [osiweb.com.ar](https://osiweb.com.ar).

Map © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).
