# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev       # Start dev server at localhost:4321
npm run build     # Build production site to ./dist/
npm run preview   # Preview built site locally
```

There are no test or lint scripts configured.

## Architecture

This is an [Astro](https://astro.build) static site for Raman Saini's personal portfolio, deployed to GitHub Pages via `.github/workflows/astro-deploy.yml` on pushes to `main`.

### Routing

Astro uses **file-based routing** — files in `src/pages/` map directly to URLs:
- `src/pages/index.astro` → `/`
- `src/pages/about.astro` → `/about`
- `src/pages/blog/index.astro` → `/blog`
- `src/pages/blog/[...slug].astro` → `/blog/<slug>` (dynamic, uses `getStaticPaths()`)
- `src/pages/rss.xml.js` → `/rss.xml`

### Content Collections

Blog posts live in `src/content/blog/` as `.md` or `.mdx` files. The schema is defined in `src/content.config.ts`:

```ts
{
  title: string,
  description: string,
  pubDate: Date,
  updatedDate?: Date,
  heroImage?: image(),
  tags?: string[],
}
```

To add a new blog post, create a markdown file in `src/content/blog/` with the required frontmatter fields.

### Key Files

- `src/consts.ts` — global site constants (`SITE_TITLE`, `SITE_DESCRIPTION`)
- `src/styles/global.css` — all base styles (Bear Blog-derived, uses CSS variables for theming)
- `src/components/BaseHead.astro` — SEO metadata, OG tags, fonts; included in every page
- `src/components/Header.astro` — nav with an interactive animated logo (mouse-tracking eyes, blink animation via JS)
- `src/layouts/BlogPost.astro` — wraps all blog post pages

### React Integration

React is available via `@astrojs/react`. Components using React must have `.tsx`/`.jsx` extensions and include the appropriate JSX import. Most components are `.astro` files (server-rendered, no client JS by default).

### Images & Assets

Static assets are in `src/assets/`. Images used in Astro components should be imported and passed through Astro's `<Image />` component (from `astro:assets`) for automatic optimization.
