<p align="center">
  <img src="opengraph-image.png" alt="Depthy" width="600"/>
</p>

<h1 align="center">Depthy</h1>

<p align="center">
  <strong>The easiest way to turn SVGs into 3D</strong>
</p>

<p align="center">
  <a href="https://depthy.lol">depthy.lol</a>
</p>

---

## About

**Depthy** is a free web tool that converts any SVG into interactive 3D objects. Draw, type text, paste SVG code, or upload a file — then customize materials, lighting, animations, and export as a 4K image or video.

No account. No subscription. 100% free.

## Features

- **Draw** — sketch shapes directly on the canvas
- **Text** — render any text as a 3D object with custom fonts
- **SVG Code** — paste raw SVG markup
- **Upload** — import `.svg` files
- **3D Controls** — depth, smoothness, zoom, color, materials, textures
- **Lighting** — HDRI environment maps for realistic reflections
- **Animation** — built-in animation presets
- **Export** — download as 4K image or video
- **Embed** — generate embed code for your website

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js (static export) |
| 3D Engine | Three.js / WebGL |
| UI | React, Tailwind CSS |
| Fonts | Google Fonts (DM Sans, Bebas Neue, Rubik Mono One, etc.) |
| HDRI | Poly Haven environment maps |

## Project Structure

```
depthy/
├── index.html              # Main entry point
├── icon.svg                # Favicon
├── logo.svg                # App logo
├── opengraph-image.png     # Social preview / banner
├── robots.txt
├── sitemap.xml
├── _next/                  # Next.js static build assets
├── assets/
│   └── hdri/               # Environment lighting maps (.hdr)
└── _external/              # Cached external resources (fonts, APIs)
```

## Local Development

This repo contains the **production static build** served at [depthy.lol](https://depthy.lol).

To run locally:

```bash
# Option 1: Python
python3 -m http.server 8080

# Option 2: Node.js
npx serve .

# Option 3: PHP
php -S localhost:8080
```

Open [http://localhost:8080](http://localhost:8080)

## Deployment

The site is deployed as a static site. Any static file host works:

- **Nginx** — point `root` to this directory
- **Cloudflare Pages** — connect this repo, no build step needed
- **GitHub Pages** — enable Pages from `main` branch
- **Vercel / Netlify** — deploy as static site

### Nginx example

```nginx
server {
    listen 80;
    server_name depthy.lol;
    root /var/www/depthy;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

## SEO

- `robots.txt` — allows all crawlers
- `sitemap.xml` — single-page sitemap at `https://depthy.lol/`
- Open Graph & Twitter Card meta tags included in `index.html`

## License

All rights reserved.
