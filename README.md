# Portfolio

**Live:** https://itsmihir.me

## What is in it

- Hero, then three featured projects: SoleDrop, DevStash, StockWise
- Skills section
- About section
- Contact links: GitHub, LinkedIn, email

## Stack

- **Astro** - static site, single page in `src/pages/index.astro`
- **GSAP + Lenis** - scroll, cursor and entrance animations
- **Content collections** - project, skill and about text live in
  `src/content/`, not in the markup; projects are JSON, skills are YAML
- **Keystatic** - written content edits through a local admin UI
- **Deployed on Vercel**

## Run it

```bash
npm install
npm run dev       # http://localhost:4321
npm run build
npm run preview
```

## Where to edit

| What | Where |
|---|---|
| Featured projects | `src/content/projects/` |
| Skills | `src/content/skills/` |
| About text | `src/content/about/data.json` |
| Page structure | `src/pages/index.astro` |
| Nav | `src/components/navbar.astro` |
| Styles | `src/styles/` |
| Animations | `src/scripts/` - nine GSAP modules (hero trail, magnetic hover, cursor) |

Adding a project is a new file in `src/content/projects/` - no markup edit
needed.
