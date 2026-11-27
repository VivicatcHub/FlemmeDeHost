# Flemme de Host

[![Live](https://img.shields.io/badge/live-fdh.lol-704ec0)](https://fdh.lol)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs)](https://nextjs.org)
[![Deployed on Vercel](https://img.shields.io/badge/deployed%20on-Vercel-000000?logo=vercel)](https://vercel.com)
[![License](https://img.shields.io/badge/license-attribution-blue)](LICENSE.md)

One page listing my personal projects hosted elsewhere: each card shows the project's logo (or its initials), a short description and its address. Search with <kbd>/</kbd>, open the first match with <kbd>Enter</kbd>, and install it on your phone as a PWA.

👉 **[fdh.lol](https://fdh.lol)**

| Light | Dark |
| ----- | ---- |
| ![Home page, light theme](docs/screenshot-light.png) | ![Home page, dark theme](docs/screenshot-dark.png) |

## Run locally

> [!NOTE]
> Requires Node.js 20.9+.

```bash
npm install
npm run dev        # http://localhost:3000
```

Production build:

```bash
npm run build && npm start
```

Or just import the repo on Vercel.

## Add a project

Add an entry to [projects.json](projects.json). The page is rebuilt with it:

```json
{
  "name": "Project Name",
  "url": "https://example.com",
  "desc": "Short description (optional)"
}
```

### Project logos

- Drop a square image in [public/logos/](public/logos/).
- Name it after the project's slug: lowercase, no accents or apostrophes, spaces → `-` (`MCU's Order` → `mcus-order.png`).
- Accepted formats: `.svg`, `.png`, `.webp`, `.jpg`, `.jpeg` (picked up at build time).
- No logo? The card shows the project's initials.

> [!TIP]
> To use another file, set `"logo": "/logos/whatever.png"` on the entry.

## Contributing

Contributions are welcome via Pull Requests.

## License

Free to use for any purpose, as long as you credit **Vivicaty**. See [LICENSE.md](LICENSE.md).
