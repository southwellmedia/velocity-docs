<p align="center">
  <img src="src/assets/logomark.svg" alt="Velocity" width="60" />
</p>

<p align="center">
  <strong>Velocity Documentation</strong> — Official docs for Velocity, the Astro 7 starter kit, and Velocity UI, Velocity CMS and Velocity Premium.
</p>

<p align="center">
  <a href="https://docs.deployvelocity.com">Live Site</a> &middot;
  <a href="https://github.com/southwellmedia/velocity">Velocity Repo</a> &middot;
  <a href="https://github.com/southwellmedia/create-velocity-astro">CLI Tool</a>
</p>

---

## About

Documentation site for [Velocity](https://github.com/southwellmedia/velocity), built with [Starlight](https://starlight.astro.build) (Astro's documentation framework).

### Sections

| Section | Description |
|---------|-------------|
| **Getting Started** | Installation, prerequisites, project structure, scripts, AI coding agents and the agent-ready check |
| **Velocity UI** | The components installed into any Astro site with `npx @velocity-astro/ui`, and Velocity UI Pro |
| **Velocity Premium** | What Premium includes, getting access, starting a site from a template, the templates on Velocity CMS, the Premium Kit and keeping it updated |
| **Components** | 87 components: 56 UI, 12 patterns, 15 sections, breadcrumbs, 2 layout and 1 hero |
| **Design System** | Three-tier token architecture, colors, dark mode, Tailwind utilities |
| **Customization** | Brand colors, themes, adding components/routes/collections |
| **Configuration** | Site config, environment variables, routing |
| **Content Management** | Blog posts, authors, FAQs, pages |
| **Layouts** | Base, Page, Blog, and Landing layouts |
| **SEO** | Meta tags, OG images, structured data, sitemap |
| **CLI** | create-velocity-astro usage, flags, i18n |
| **Velocity CMS** | The open source CMS: install and deploy (Cloudflare Workers in one command), content types, showing content, sections, forms, CRM, people, plugins, AI agents, known limits |
| **API** | Contact and newsletter endpoints |
| **Deployment** | Vercel, Netlify, Cloudflare Workers, Node |
| **Reference** | Changelog, quick reference |
| **Upgrade Guides** | Step-by-step migration between releases |

## Development

```bash
pnpm install
pnpm dev
```

Visit `http://localhost:4321` to preview the docs locally.

## Commands

| Command | Action |
|---------|--------|
| `pnpm dev` | Start dev server at `localhost:4321` |
| `pnpm build` | Build production site to `dist/` |
| `pnpm preview` | Preview production build locally |

## Adding Documentation

Docs are `.mdx` files in `src/content/docs/`. Each file becomes a route based on its path. Starlight handles navigation, search (Pagefind), and theming automatically.

```
src/content/docs/
├── getting-started/
├── components/
├── design-system/
├── customization/
├── ...
└── index.mdx
```

## Tech Stack

- [Astro](https://astro.build) + [Starlight](https://starlight.astro.build) — Documentation framework
- [Vercel](https://vercel.com) — Hosting and deployment
- [Pagefind](https://pagefind.app) — Client-side search

## Related Repositories

- [velocity](https://github.com/southwellmedia/velocity) — The starterkit itself
- [create-velocity-astro](https://github.com/southwellmedia/create-velocity-astro) — CLI scaffolding tool

---

**Built & maintained by [Southwell Media](https://southwellmedia.com)**
