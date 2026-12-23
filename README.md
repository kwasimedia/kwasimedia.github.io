# kwasimedia.github.io

The front door for **Kwasi Media Gaming** — one page, three doors:

- [House of Ishmael](https://kwasimedia.github.io/house-of-ishmael/) — first-person folk horror
- [Shinobi Ball](https://kwasimedia.github.io/shinobi_ball/) — 3v3 ninja basketball
- [Skeletal City](https://kwasimedia.github.io/skeletal-city/) — neon gothic action-platformer

**Live:** <https://kwasimedia.github.io/>

## How it is built

A single static page. No framework, no build step, no trackers.

| File | What it is |
|---|---|
| `index.html` | All page content, links and structured data |
| `styles.css` | Layout, type, colour and responsive rules |
| `main.js` | Mobile menu, scroll-spy navigation and reveal effects (optional — page works without JS) |
| `assets/img/` | Art pulled from the three game sites (list below) |
| `assets/fonts/` | Self-hosted OFL fonts, with licences |

### Art sources

- `house-of-ishmael-*.webp` — from [house-of-ishmael](https://github.com/kwasimedia/house-of-ishmael), `assets/images/`
- `shinobi-ball-*.webp` — from [shinobi_ball](https://github.com/kwasimedia/shinobi_ball), `cover.jpg` and `art/`
- `skeletal-city-*.webp` — from [skeletal-city](https://github.com/kwasimedia/skeletal-city), `site/public/images/`

The images were converted to WebP for the web. Original art is unchanged otherwise.

### Run it locally

```sh
python -m http.server 8080
```

Then open <http://localhost:8080>. Any static file server works.

### Deploy

The site is published by GitHub Pages from the `main` branch at the repository root.
Push to `main` and the root URL updates.

### Adding a fourth game

1. Copy `index.html`'s hero door block and add a new door + feature article.
2. Add the game's art to `assets/img/`.
3. Add the section link to the header (`data-nav-link`) and footer.
4. Update the `ItemList` JSON-LD in `<head>`, and trim the visible numbering if needed.

## Fonts

Barlow Condensed, Manrope, JetBrains Mono and IM Fell English (regular + SC) are
self-hosted under the SIL Open Font License 1.1. Licence texts live in
`assets/fonts/licenses/`.

## Licence

© 2026 Kwasi Media Gaming. All rights reserved. See [LICENSE](LICENSE).
