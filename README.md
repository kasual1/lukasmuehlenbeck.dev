# lukasmuehlenbeck.dev

Source for [lukasmuehlenbeck.dev](https://lukasmuehlenbeck.dev), built with [Astro](https://astro.build). For now the site is a single page that shows its own name, centred.

The site is fully static. Pages ship no client-side JavaScript, use system fonts, and the CSS is small enough to be inlined into the HTML.

## Requirements

- Node.js `>=22.23.4` (see `.nvmrc`)
- npm

## Commands

All commands are run from the root of the project:

| Command           | Action                                                |
| :---------------- | :---------------------------------------------------- |
| `npm install`     | Install dependencies                                  |
| `npm run dev`     | Start the dev server at `http://localhost:4321`       |
| `npm run check`   | Type-check `.astro` and TypeScript files              |
| `npm run build`   | Type-check, then build the production site to `dist/` |
| `npm run preview` | Preview the production build locally                  |

## Project structure

```text
/
├── public/              # Static files served as-is (favicon, images, ...)
│   ├── _headers         # Cloudflare response headers (caching)
│   ├── favicon.ico      # Fallback for browsers without SVG favicons
│   ├── favicon.svg
│   └── robots.txt       # Lets all crawlers index the whole site
├── src/
│   ├── layouts/         # Page shells: <html>, <head>, metadata
│   │   └── BaseLayout.astro
│   ├── pages/           # File-based routing: each file is a route
│   │   ├── 404.astro
│   │   └── index.astro
│   └── styles/          # Global CSS, imported once by the layout
│       └── global.css
├── astro.config.mjs     # Astro configuration (site URL, build output)
├── package.json
└── tsconfig.json        # Strict TypeScript, extends Astro's preset
```

Reusable UI goes in `src/components/` once it is needed. Styles that belong to a single page or component live in that file's `<style>` block, which Astro scopes automatically.

## Deploy

Cloudflare, connected to this GitHub repository: build command `npm run build`, output
directory `dist`. Every push to `main` deploys to production; other branches get preview URLs.

- `public/_headers` is copied into the build. It lets browsers cache everything in `/_static/`
  (file names contain a content hash) for a year.
- `src/pages/404.astro` becomes `404.html`. Without it, Cloudflare answers requests for missing
  files with the home page and status 200, and that answer could be cached for a year.
- Pages are built as `about.html` rather than `about/index.html`, with `trailingSlash: 'never'`,
  so Cloudflare serves them at `/about` without a trailing slash.
- The Node.js version for the build comes from `.nvmrc`.
