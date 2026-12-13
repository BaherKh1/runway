# Try the Look — Runway

An interactive, shoppable fashion runway built with plain HTML, CSS, and JavaScript — no frameworks, no build step.

Six looks, styled head to toe. Explore the runway, isolate a look, and tap a pin to see the piece.

## Features

- **Shoppable runway carousel** — browse six styled looks with swipe, arrow keys, or autoplay
- **Hotspot pins** — tap a pin on a look to reveal the individual product (sneakers, tees, hoodies, sweatshirts)
- **Look isolation** — zoom into any look to view the full styling
- **Styling bag** — add pieces to a cart and pick a size before adding
- **Responsive** — optimized image sizes (`srcset`/`sizes`) and adaptive layout for mobile and desktop
- **Accessible** — keyboard navigation, ARIA labels, live regions, and reduced-motion friendly controls

## Getting Started

No installation or build required. Either:

1. Open `index.html` directly in a browser, or
2. Serve the folder locally:

```bash
# Python
python -m http.server 8000

# Node
npx serve .
```

Then visit `http://localhost:8000`.

## Project Structure

```
.
├── index.html          # Main page — runway section markup
├── css/
│   └── style.css       # All styles
├── js/
│   └── script.js       # Carousel, pins, bag logic
└── assets/
    ├── fonts/          # Inter (woff2)
    ├── logos/          # Brand SVG logos
    └── images/         # Model photos and product shots (webp)
```

## Customization

The runway behavior is driven by data attributes on the `<runway-section>` element in `index.html`:

| Attribute | Description |
| --- | --- |
| `data-autoplay` / `data-speed` | Autoplay on/off and slide interval (ms) |
| `data-blur` / `data-mblur` | Background blur for inactive looks (desktop/mobile) |
| `data-height-mode` / `data-height-vh` | Stage height mode and value |
| `data-style` / `data-mstyle` | Pin style (ring/classic) for desktop/mobile |
| `data-msg-choose` / `data-msg-error` / `data-msg-soldout` | UI messages |

Product pins are defined per look with `data-rw-pin` buttons and their `data-tip` labels.

## License

No license specified — all rights reserved unless stated otherwise.