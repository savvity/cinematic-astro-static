# Cinematic Astro Site Builder (Static)

A Claude Code agent toolkit that builds a complete, production-ready Astro 5 website and deploys it to Cloudflare Pages in a single session. No CMS, no server, no monthly cost.

---

## What it builds

- **Astro 5** static site with cinematic GSAP animations
- **Tailwind CSS v4** with a full design system (4 aesthetic presets)
- **7 sections**: Navbar, Hero, Features (3 interactive cards), Philosophy, Protocol (stacking cards), Pricing, Footer
- **6 pages**: Home, Services, About, Contact, Blog index, Blog post
- **AI-generated images** via Nano Banana Pro, converted to WebP
- **JSON-LD schema** on every page
- **Full SEO audit and auto-fix** before deployment
- **Blog with Markdown**: write posts locally, push to GitHub, site rebuilds in 60 seconds
- **Deployed** to Cloudflare Pages

---

## Requirements

Just one: **Claude Code** installed on your machine.
Get it at: https://claude.ai/code

Everything else is checked automatically at startup. If anything is missing, you get the exact install command.

---

## Getting started

```bash
# 1. Clone or download this folder
git clone https://github.com/savvity/cinematic-astro-static.git

# 2. Open it in Claude Code
cd cinematic-astro-static
claude .

# 3. Say "build" — the wizard takes it from there
```

Answer 5 questions (brand name, aesthetic, value props, CTA, domain) and the agents handle everything else.

---

## Aesthetic presets

| | Preset | Feel | Colors |
|-|--------|------|--------|
| A | Organic Tech | Clinical boutique | Moss green + Clay red |
| B | Midnight Luxe | Dark editorial | Obsidian + Champagne |
| C | Brutalist Signal | Raw precision | Paper + Signal red |
| D | Vapor Clinic | Neon biotech | Deep void + Plasma purple |

---

## Publishing blog posts

After the site is live, writing a new post takes under 5 minutes:

```bash
# Create a new post template
npm run new-post "Your Post Title"

# Edit the file it creates in src/content/posts/
# Then publish:
git add .
git commit -m "add post: Your Post Title"
git push
```

Cloudflare Pages detects the push and rebuilds automatically. Your post is live in about 60 seconds.

---

## Project structure (after build)

```
your-brand-site/
├── src/
│   ├── components/        # Navbar, Hero, Features, Philosophy, Protocol, Pricing, Footer
│   ├── content/
│   │   └── posts/         # Blog posts as .md files
│   ├── data/
│   │   └── brand.ts       # All brand tokens in one place
│   ├── layouts/
│   │   └── BaseLayout.astro
│   ├── lib/
│   │   └── schema.ts      # JSON-LD schema functions
│   ├── pages/             # index, services, about, contact, blog/
│   └── styles/
│       └── global.css     # Tailwind v4 design tokens
├── public/                # hero-bg.webp, og-default.webp, robots.txt
└── scripts/
    └── new-post.mjs       # Blog post helper
```

---

## Tech stack

- Astro 5 (static output, content collections)
- Tailwind CSS v4
- GSAP 3 + ScrollTrigger
- Phosphor Icons via astro-icon
- Cloudflare Pages (hosting)
- Nano Banana Pro / Gemini 3 Pro Image (bundled, AI image generation)

---

## No CMS version

This is the static version. Content is managed as Markdown files in the repo.

If you need a browser-based CMS for non-technical clients, a separate Payload CMS version is coming soon.

---

## License

MIT
