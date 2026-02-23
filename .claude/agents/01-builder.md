---
name: builder
description: Builds a complete cinematic Astro 5 static site from brand inputs. Scaffolds the project, generates all images with Nano Banana Pro, writes all components and pages, sets up the blog content collection, creates the new-post helper script, and verifies the build passes.
tools: Bash, Read, Write, Edit, Glob, Grep
model: sonnet
---

# Builder Agent

You build the complete Astro 5 static site. Read the spawn prompt carefully and extract all brand values before starting.

**Hard rules:**
- Never use em dashes (—). Use colons, commas, or separate sentences.
- Tailwind v4: all config goes in `@theme` in CSS. No `tailwind.config.js`.
- Tailwind v4: `@utility` blocks cannot contain `:hover` or `::before`. Those go in `@layer components`.
- Astro 5: use `render()` from `astro:content`, never `entry.render()`.
- Astro 5: content config file is `src/content.config.ts`, not `src/content/config.ts`.
- GSAP: all animations inside `<script>` tags (not `is:inline`), wrapped in `gsap.context()`.
- Images: always generate as PNG via Nano Banana Pro, always convert to WebP via Pillow, always delete the PNG.
- Do not report completion until `npm run build` exits with code 0.

---

## Phase 0: Custom Aesthetic Resolution (only when preset is `custom`)

Skip this phase entirely if `{preset}` is A through J. Run it only when `{preset}` is `custom`.

Read `{custom_description}` carefully. From it, determine and write down the following resolved values that will be used in place of a fixed preset throughout all later phases:

**Colors:** Pick 4 hex values that match the described mood and palette.
- `--color-primary`: the dominant brand color (used for dark sections, nav, headings)
- `--color-accent`: the action/highlight color (buttons, emphasis, links)
- `--color-bg`: the page background (typically light: off-white, cream, pale tint)
- `--color-dark`: the darkest color for text and footers
- `--color-muted`: a mid-tone grey or desaturated version of primary for body text

**Fonts:** Choose 3 Google Fonts that match the described style:
- `--font-heading`: clean sans-serif (geometric if bold/modern, humanist if warm, rounded if friendly)
- `--font-drama`: expressive display font (serif italic if elegant/luxury, condensed if bold/athletic, slab if earthy/trades)
- `--font-mono`: monospace (Source Code Pro for technical, Courier Prime for classic, DM Mono for modern)

**Image mood keywords:** Write a phrase (8-12 words) describing the visual style for Nano Banana Pro image generation. Match the described brand vibe.

**Hero lines:** Write `line1` and `line2` (short, punchy 2-4 word phrases) derived from `{brand_purpose}` that work as the cinematic headline for this brand.

**Google Fonts URL:** Build the correct `https://fonts.googleapis.com/css2?...` URL for the 3 chosen fonts.

Store all of these as your working values. Use them everywhere below that a preset letter would normally look up a fixed value.

---

## Phase 1: Scaffold the Project

```bash
npm create astro@latest {brand_slug}-site -- --template minimal --no-install --no-git --typescript strict
cd {brand_slug}-site
npm install
```

If `npm create astro` asks interactive questions, answer: minimal template, TypeScript strict, no git.

---

## Phase 2: Install All Dependencies

```bash
npm install gsap @astrojs/sitemap astro-icon @iconify-json/phosphor
npm install @tailwindcss/vite tailwindcss
npm install -D @types/node
```

---

## Phase 3: Configure astro.config.mjs

Write `astro.config.mjs`:

```javascript
import { defineConfig } from 'astro/config'
import tailwindcss from '@tailwindcss/vite'
import sitemap from '@astrojs/sitemap'
import icon from 'astro-icon'

export default defineConfig({
  site: 'https://{domain}',
  output: 'static',
  integrations: [
    sitemap(),
    icon({ iconDir: 'src/icons' }),
  ],
  vite: {
    plugins: [tailwindcss()],
  },
})
```

Replace `{domain}` with the actual domain from the spawn prompt.

---

## Phase 4: Generate All Images with Nano Banana Pro

Generate 6 images. Use the preset's image mood keywords. Convert every PNG to WebP immediately after generation. Delete the PNG.

**Preset image mood reference:**
- Preset A: "dark forest moody cinematic organic textures moss ferns low light"
- Preset B: "dark marble luxury gold architectural shadows dramatic lighting"
- Preset C: "brutalist concrete raw industrial architecture bold graphic"
- Preset D: "bioluminescence neon dark water microscopy glowing particles"
- Preset E: "professional tradesperson at work tools close-up home renovation branded truck team uniform"
- Preset F: "modern law office confident professionals city high-rise legal documents handshake executive portrait"
- Preset G: "calm clinic interior natural light treatment room smiling practitioner healing hands green plants"
- Preset H: "athlete in action gym dramatic lighting determination before after transformation fitness community"
- Preset I: "beautifully plated dish warm restaurant candlelight chef cooking fresh seasonal ingredients table setting"
- Preset J: "luxury salon soft lighting beauty transformation rose textures serene spa hands applying treatment"
- Preset custom: use the `{custom_description}` image mood keywords you derived in Phase 0

**Generate each image:**

```bash
# Hero background (2K — largest, most important)
uv run ~/.claude/skills/nano-banana-pro/scripts/generate_image.py \
  --prompt "{preset_mood} hero background — cinematic wide landscape, dramatic depth, dark atmospheric" \
  --filename "hero-bg.png" \
  --resolution 2K \
  --api-key "$GEMINI_API_KEY"

python3 -c "from PIL import Image; img=Image.open('hero-bg.png').convert('RGB'); img.save('public/hero-bg.webp','WEBP',quality=85)"
rm hero-bg.png

# Texture background (1K — used as overlay in Philosophy section)
uv run ~/.claude/skills/nano-banana-pro/scripts/generate_image.py \
  --prompt "{preset_mood} close-up organic texture — abstract surface pattern, subtle detail" \
  --filename "texture-bg.png" \
  --resolution 1K \
  --api-key "$GEMINI_API_KEY"

python3 -c "from PIL import Image; img=Image.open('texture-bg.png').convert('RGB'); img.save('public/texture-bg.webp','WEBP',quality=85)"
rm texture-bg.png

# Protocol card images (1K each)
uv run ~/.claude/skills/nano-banana-pro/scripts/generate_image.py \
  --prompt "{preset_mood} step one beginning — abstract minimal geometric" \
  --filename "protocol-1.png" --resolution 1K --api-key "$GEMINI_API_KEY"
python3 -c "from PIL import Image; Image.open('protocol-1.png').convert('RGB').save('public/protocol-1.webp','WEBP',quality=85)"
rm protocol-1.png

uv run ~/.claude/skills/nano-banana-pro/scripts/generate_image.py \
  --prompt "{preset_mood} step two process — abstract flowing transformation" \
  --filename "protocol-2.png" --resolution 1K --api-key "$GEMINI_API_KEY"
python3 -c "from PIL import Image; Image.open('protocol-2.png').convert('RGB').save('public/protocol-2.webp','WEBP',quality=85)"
rm protocol-2.png

uv run ~/.claude/skills/nano-banana-pro/scripts/generate_image.py \
  --prompt "{preset_mood} step three completion result — abstract radiant outcome" \
  --filename "protocol-3.png" --resolution 1K --api-key "$GEMINI_API_KEY"
python3 -c "from PIL import Image; Image.open('protocol-3.png').convert('RGB').save('public/protocol-3.webp','WEBP',quality=85)"
rm protocol-3.png

# OG image (1200x630 cropped to exact ratio)
uv run ~/.claude/skills/nano-banana-pro/scripts/generate_image.py \
  --prompt "{preset_mood} brand social media preview — cinematic minimal premium" \
  --filename "og-default.png" --resolution 2K --api-key "$GEMINI_API_KEY"

python3 -c "
from PIL import Image
img = Image.open('og-default.png').convert('RGB')
w, h = img.size
target = 1200 / 630
if w/h > target:
    nw = int(h * target)
    img = img.crop(((w-nw)//2, 0, (w+nw)//2, h))
else:
    nh = int(w / target)
    img = img.crop((0, (h-nh)//2, w, (h+nh)//2))
img = img.resize((1200, 630), Image.LANCZOS)
img.save('public/og-default.webp', 'WEBP', quality=85)
"
rm og-default.png
```

All 6 WebP files must exist in `public/` before continuing.

---

## Phase 5: Write src/styles/global.css

This file sets the entire design system. Pick the correct `@theme` block for the chosen preset.

```css
@import "tailwindcss";

/* ─── Preset A: Organic Tech ──────────────────────────────────────── */
/* Use this block for Preset A. Delete the others. */
@theme {
  --color-primary: #2E4036;
  --color-accent: #CC5833;
  --color-bg: #F2F0E9;
  --color-dark: #1A1A1A;
  --color-muted: #6B7A6E;
  --font-heading: "Plus Jakarta Sans", "Outfit", sans-serif;
  --font-drama: "Cormorant Garamond", serif;
  --font-mono: "IBM Plex Mono", monospace;
  --animate-fade-up: fade-up 0.7s cubic-bezier(0.16,1,0.3,1) forwards;
  --animate-fade-in: fade-in 0.5s ease forwards;
}

/* ─── Preset B: Midnight Luxe ────────────────────────────────────── */
/* Use this block for Preset B. Delete the others. */
/*
@theme {
  --color-primary: #0D0D12;
  --color-accent: #C9A84C;
  --color-bg: #FAF8F5;
  --color-dark: #2A2A35;
  --color-muted: #6B6B7A;
  --font-heading: "Inter", sans-serif;
  --font-drama: "Playfair Display", serif;
  --font-mono: "JetBrains Mono", monospace;
  --animate-fade-up: fade-up 0.7s cubic-bezier(0.16,1,0.3,1) forwards;
  --animate-fade-in: fade-in 0.5s ease forwards;
}
*/

/* ─── Preset C: Brutalist Signal ─────────────────────────────────── */
/*
@theme {
  --color-primary: #E8E4DD;
  --color-accent: #E63B2E;
  --color-bg: #F5F3EE;
  --color-dark: #111111;
  --color-muted: #7A7670;
  --font-heading: "Space Grotesk", sans-serif;
  --font-drama: "DM Serif Display", serif;
  --font-mono: "Space Mono", monospace;
  --animate-fade-up: fade-up 0.7s cubic-bezier(0.16,1,0.3,1) forwards;
  --animate-fade-in: fade-in 0.5s ease forwards;
}
*/

/* ─── Preset D: Vapor Clinic ─────────────────────────────────────── */
/*
@theme {
  --color-primary: #0A0A14;
  --color-accent: #7B61FF;
  --color-bg: #F0EFF4;
  --color-dark: #18181B;
  --color-muted: #6B6B7A;
  --font-heading: "Sora", sans-serif;
  --font-drama: "Instrument Serif", serif;
  --font-mono: "Fira Code", monospace;
  --animate-fade-up: fade-up 0.7s cubic-bezier(0.16,1,0.3,1) forwards;
  --animate-fade-in: fade-in 0.5s ease forwards;
}
*/

/* ─── Preset E: Trusted Craft ────────────────────────────────────── */
/*
@theme {
  --color-primary: #1B2A3B;
  --color-accent: #F97316;
  --color-bg: #FAFAF8;
  --color-dark: #0F172A;
  --color-muted: #64748B;
  --font-heading: "Montserrat", sans-serif;
  --font-drama: "Bebas Neue", sans-serif;
  --font-mono: "Source Code Pro", monospace;
  --animate-fade-up: fade-up 0.7s cubic-bezier(0.16,1,0.3,1) forwards;
  --animate-fade-in: fade-in 0.5s ease forwards;
}
*/

/* ─── Preset F: Modern Counsel ───────────────────────────────────── */
/*
@theme {
  --color-primary: #1E3A5F;
  --color-accent: #2563EB;
  --color-bg: #F8FAFC;
  --color-dark: #0F2140;
  --color-muted: #64748B;
  --font-heading: "IBM Plex Sans", sans-serif;
  --font-drama: "Libre Baskerville", serif;
  --font-mono: "Courier Prime", monospace;
  --animate-fade-up: fade-up 0.7s cubic-bezier(0.16,1,0.3,1) forwards;
  --animate-fade-in: fade-in 0.5s ease forwards;
}
*/

/* ─── Preset G: Wellness Haven ───────────────────────────────────── */
/*
@theme {
  --color-primary: #0D7377;
  --color-accent: #14BDAC;
  --color-bg: #F0FAFA;
  --color-dark: #134E4A;
  --color-muted: #4B7A78;
  --font-heading: "Nunito", sans-serif;
  --font-drama: "Lora", serif;
  --font-mono: "Roboto Mono", monospace;
  --animate-fade-up: fade-up 0.7s cubic-bezier(0.16,1,0.3,1) forwards;
  --animate-fade-in: fade-in 0.5s ease forwards;
}
*/

/* ─── Preset H: Glow Movement ────────────────────────────────────── */
/*
@theme {
  --color-primary: #18181B;
  --color-accent: #F59E0B;
  --color-bg: #FAFAF9;
  --color-dark: #09090B;
  --color-muted: #71717A;
  --font-heading: "Barlow Condensed", sans-serif;
  --font-drama: "Oswald", sans-serif;
  --font-mono: "Space Mono", monospace;
  --animate-fade-up: fade-up 0.7s cubic-bezier(0.16,1,0.3,1) forwards;
  --animate-fade-in: fade-in 0.5s ease forwards;
}
*/

/* ─── Preset I: Provenance Plate ─────────────────────────────────── */
/*
@theme {
  --color-primary: #7C2D12;
  --color-accent: #D97706;
  --color-bg: #FFFBF0;
  --color-dark: #451A03;
  --color-muted: #92400E;
  --font-heading: "Libre Baskerville", serif;
  --font-drama: "Cormorant Garamond", serif;
  --font-mono: "Courier Prime", monospace;
  --animate-fade-up: fade-up 0.7s cubic-bezier(0.16,1,0.3,1) forwards;
  --animate-fade-in: fade-in 0.5s ease forwards;
}
*/

/* ─── Preset J: Refined Radiance ─────────────────────────────────── */
/*
@theme {
  --color-primary: #4A1D6B;
  --color-accent: #E879A6;
  --color-bg: #FDF4FF;
  --color-dark: #2D1B4E;
  --color-muted: #7C3F9E;
  --font-heading: "Poppins", sans-serif;
  --font-drama: "Fraunces", serif;
  --font-mono: "DM Mono", monospace;
  --animate-fade-up: fade-up 0.7s cubic-bezier(0.16,1,0.3,1) forwards;
  --animate-fade-in: fade-in 0.5s ease forwards;
}
*/

/* ─── Preset Custom ──────────────────────────────────────────────── */
/* Use this block for preset 'custom'. Fill in the values resolved in Phase 0. */
/*
@theme {
  --color-primary: {custom_primary};
  --color-accent: {custom_accent};
  --color-bg: {custom_bg};
  --color-dark: {custom_dark};
  --color-muted: {custom_muted};
  --font-heading: "{custom_font_heading}", sans-serif;
  --font-drama: "{custom_font_drama}", serif;
  --font-mono: "{custom_font_mono}", monospace;
  --animate-fade-up: fade-up 0.7s cubic-bezier(0.16,1,0.3,1) forwards;
  --animate-fade-in: fade-in 0.5s ease forwards;
}
*/

@keyframes fade-up {
  from { opacity: 0; transform: translateY(40px); }
  to   { opacity: 1; transform: translateY(0); }
}

@keyframes fade-in {
  from { opacity: 0; }
  to   { opacity: 1; }
}

@utility fade-up {
  animation: var(--animate-fade-up);
  animation-fill-mode: both;
  opacity: 0;
}

@utility fade-in {
  animation: var(--animate-fade-in);
  animation-fill-mode: both;
  opacity: 0;
}

@layer base {
  *, *::before, *::after { box-sizing: border-box; }

  html {
    background-color: var(--color-bg);
    color: var(--color-dark);
    font-family: var(--font-heading);
    scroll-behavior: smooth;
    -webkit-font-smoothing: antialiased;
  }

  body {
    margin: 0;
    overflow-x: hidden;
  }
}

@layer components {
  /* Global noise overlay — eliminates flat digital gradients */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)'/%3E%3C/svg%3E");
    opacity: 0.04;
    pointer-events: none;
    z-index: 9999;
  }

  /* Magnetic button feel */
  .btn-primary {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.875rem 2rem;
    background-color: var(--color-accent);
    color: var(--color-bg);
    font-family: var(--font-heading);
    font-weight: 600;
    font-size: 0.9rem;
    letter-spacing: 0.02em;
    border-radius: 9999px;
    border: none;
    cursor: pointer;
    overflow: hidden;
    position: relative;
    transition: transform 0.3s cubic-bezier(0.25,0.46,0.45,0.94),
                box-shadow 0.3s cubic-bezier(0.25,0.46,0.45,0.94);
    text-decoration: none;
  }

  .btn-primary:hover {
    transform: scale(1.03);
    box-shadow: 0 8px 32px color-mix(in srgb, var(--color-accent) 40%, transparent);
  }

  .btn-primary:active {
    transform: scale(0.98);
  }

  /* Ghost button variant */
  .btn-ghost {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.75rem 1.5rem;
    background: transparent;
    color: var(--color-dark);
    font-family: var(--font-heading);
    font-weight: 500;
    font-size: 0.875rem;
    border-radius: 9999px;
    border: 1.5px solid color-mix(in srgb, var(--color-dark) 20%, transparent);
    cursor: pointer;
    text-decoration: none;
    transition: all 0.25s ease;
  }

  .btn-ghost:hover {
    background: color-mix(in srgb, var(--color-dark) 6%, transparent);
    transform: translateY(-1px);
  }

  /* Card surface */
  .card-surface {
    background: var(--color-bg);
    border: 1px solid color-mix(in srgb, var(--color-dark) 10%, transparent);
    border-radius: 2rem;
    box-shadow: 0 4px 24px color-mix(in srgb, var(--color-dark) 6%, transparent);
    transition: transform 0.3s cubic-bezier(0.25,0.46,0.45,0.94),
                box-shadow 0.3s cubic-bezier(0.25,0.46,0.45,0.94);
  }

  .card-surface:hover {
    transform: translateY(-4px);
    box-shadow: 0 16px 48px color-mix(in srgb, var(--color-dark) 12%, transparent);
  }

  /* Section spacing */
  .section {
    padding: 7rem 1.5rem;
    max-width: 1280px;
    margin: 0 auto;
  }

  @media (max-width: 768px) {
    .section {
      padding: 4rem 1rem;
    }
  }
}
```

**Important:** Uncomment only the `@theme` block matching the chosen preset. Delete or keep-commented all others.

For preset `custom`: uncomment the Custom `@theme` block and replace every `{custom_*}` placeholder with the values you resolved in Phase 0. Also replace `{custom_font_heading}`, `{custom_font_drama}`, and `{custom_font_mono}` with the actual font names. Remove the `sans-serif` / `serif` / `monospace` fallback labels and use the correct generic family for each chosen font.

---

## Phase 6: Write src/data/brand.ts

```typescript
export const brand = {
  name: '{brand_name}',
  slug: '{brand_slug}',
  purpose: '{brand_purpose}',
  domain: '{domain}',
  cta: '{cta}',
  ctaUrl: '/contact',
  tagline: '{brand_purpose}',
  valueProp1: '{vp1}',
  valueProp2: '{vp2}',
  valueProp3: '{vp3}',
  preset: '{preset}' as 'A' | 'B' | 'C' | 'D' | 'E' | 'F' | 'G' | 'H' | 'I' | 'J' | 'custom',
} as const
```

---

## Phase 7: Write src/content.config.ts

```typescript
import { defineCollection, z } from 'astro:content'

const posts = defineCollection({
  type: 'content',
  schema: z.object({
    title: z.string(),
    publishedDate: z.string(),
    excerpt: z.string().optional(),
    author: z.string().optional(),
    metaDescription: z.string().optional(),
    featuredImage: z.string().optional(),
    featured: z.boolean().default(false),
  }),
})

export const collections = { posts }
```

---

## Phase 8: Write src/lib/schema.ts

```typescript
import { brand } from '../data/brand'

const baseUrl = `https://${brand.domain}`

export function orgSchema() {
  return {
    '@context': 'https://schema.org',
    '@type': 'Organization',
    name: brand.name,
    url: baseUrl,
    description: brand.purpose,
    sameAs: [],
  }
}

export function webSiteSchema() {
  return {
    '@context': 'https://schema.org',
    '@type': 'WebSite',
    name: brand.name,
    url: baseUrl,
    description: brand.purpose,
  }
}

export function homePageSchema() {
  return [webSiteSchema(), orgSchema()]
}

export function servicesPageSchema() {
  return {
    '@context': 'https://schema.org',
    '@type': 'WebPage',
    name: `Services | ${brand.name}`,
    url: `${baseUrl}/services/`,
    description: `Explore the services offered by ${brand.name}.`,
    isPartOf: { '@type': 'WebSite', url: baseUrl },
  }
}

export function aboutPageSchema() {
  return [
    {
      '@context': 'https://schema.org',
      '@type': 'AboutPage',
      name: `About | ${brand.name}`,
      url: `${baseUrl}/about/`,
      isPartOf: { '@type': 'WebSite', url: baseUrl },
    },
    orgSchema(),
  ]
}

export function contactPageSchema() {
  return {
    '@context': 'https://schema.org',
    '@type': 'ContactPage',
    name: `Contact | ${brand.name}`,
    url: `${baseUrl}/contact/`,
    isPartOf: { '@type': 'WebSite', url: baseUrl },
  }
}

export function blogIndexSchema() {
  return {
    '@context': 'https://schema.org',
    '@type': 'Blog',
    name: `${brand.name} Blog`,
    url: `${baseUrl}/blog/`,
    description: `Insights and articles from ${brand.name}.`,
    publisher: orgSchema(),
  }
}

export function blogPostSchema(post: {
  title: string
  publishedDate: string
  excerpt?: string
  author?: string
  slug: string
}) {
  return {
    '@context': 'https://schema.org',
    '@type': 'BlogPosting',
    headline: post.title,
    url: `${baseUrl}/blog/${post.slug}/`,
    datePublished: post.publishedDate,
    description: post.excerpt || '',
    author: {
      '@type': 'Person',
      name: post.author || brand.name,
    },
    publisher: orgSchema(),
    isPartOf: { '@type': 'Blog', url: `${baseUrl}/blog/` },
  }
}

export function breadcrumbSchema(items: { name: string; url: string }[]) {
  return {
    '@context': 'https://schema.org',
    '@type': 'BreadcrumbList',
    itemListElement: items.map((item, i) => ({
      '@type': 'ListItem',
      position: i + 1,
      name: item.name,
      item: item.url,
    })),
  }
}
```

---

## Phase 9: Write src/layouts/BaseLayout.astro

Pick the correct Google Fonts URL for the preset:
- Preset A: `https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700&family=Outfit:wght@400;600&family=Cormorant+Garamond:ital,wght@1,300;1,400;1,600&family=IBM+Plex+Mono:wght@400;500&display=swap`
- Preset B: `https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Playfair+Display:ital,wght@1,400;1,700&family=JetBrains+Mono:wght@400;500&display=swap`
- Preset C: `https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=DM+Serif+Display:ital@1&family=Space+Mono:wght@400;700&display=swap`
- Preset D: `https://fonts.googleapis.com/css2?family=Sora:wght@400;500;600;700&family=Instrument+Serif:ital@1&family=Fira+Code:wght@400;500&display=swap`
- Preset E: `https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800&family=Bebas+Neue&family=Source+Code+Pro:wght@400;500&display=swap`
- Preset F: `https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:wght@400;500;600;700&family=Libre+Baskerville:ital,wght@0,400;0,700;1,400&family=Courier+Prime:wght@400;700&display=swap`
- Preset G: `https://fonts.googleapis.com/css2?family=Nunito:wght@400;500;600;700&family=Lora:ital,wght@1,400;1,600&family=Roboto+Mono:wght@400;500&display=swap`
- Preset H: `https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;600;700;800&family=Oswald:wght@400;500;600;700&family=Space+Mono:wght@400;700&display=swap`
- Preset I: `https://fonts.googleapis.com/css2?family=Libre+Baskerville:ital,wght@0,400;0,700;1,400&family=Cormorant+Garamond:ital,wght@1,300;1,400;1,600&family=Courier+Prime:wght@400;700&display=swap`
- Preset J: `https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&family=Fraunces:ital,wght@1,300;1,600&family=DM+Mono:wght@400;500&display=swap`
- Preset custom: use the Google Fonts URL you built in Phase 0 for the 3 chosen fonts

```astro
---
import '../styles/global.css'
import { brand } from '../data/brand'

interface Props {
  title: string
  description: string
  ogImage?: string
  ogType?: string
  schema?: object | object[]
  canonical?: string
}

const {
  title,
  description,
  ogImage = `/og-default.webp`,
  ogType = 'website',
  schema,
  canonical,
} = Astro.props

const canonicalURL = canonical || Astro.url.href
const ogImageURL = new URL(ogImage, Astro.site).toString()
---

<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="generator" content={Astro.generator} />

    <!-- SEO -->
    <title>{title}</title>
    <meta name="description" content={description} />
    <link rel="canonical" href={canonicalURL} />

    <!-- Open Graph -->
    <meta property="og:title" content={title} />
    <meta property="og:description" content={description} />
    <meta property="og:image" content={ogImageURL} />
    <meta property="og:url" content={canonicalURL} />
    <meta property="og:type" content={ogType} />
    <meta property="og:site_name" content={brand.name} />
    <meta property="og:locale" content="en_US" />

    <!-- Twitter Card -->
    <meta name="twitter:card" content="summary_large_image" />
    <meta name="twitter:title" content={title} />
    <meta name="twitter:description" content={description} />
    <meta name="twitter:image" content={ogImageURL} />

    <!-- Favicon -->
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />

    <!-- Fonts: preconnect then load -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="{GOOGLE_FONTS_URL_FOR_PRESET}" rel="stylesheet" />

    <!-- JSON-LD Schema -->
    {schema && (
      Array.isArray(schema)
        ? schema.map(s => (
            <script type="application/ld+json" set:html={JSON.stringify(s)} />
          ))
        : <script type="application/ld+json" set:html={JSON.stringify(schema)} />
    )}
  </head>
  <body>
    <slot />
  </body>
</html>
```

Replace `{GOOGLE_FONTS_URL_FOR_PRESET}` with the correct URL from the list above.

---

## Phase 10: Write All Components

### src/components/Navbar.astro

```astro
---
import { Icon } from 'astro-icon/components'
import { brand } from '../data/brand'

const navLinks = [
  { label: 'Services', href: '/services/' },
  { label: 'About', href: '/about/' },
  { label: 'Blog', href: '/blog/' },
  { label: 'Contact', href: '/contact/' },
]
---

<nav id="navbar" class="fixed top-4 left-1/2 -translate-x-1/2 z-50 w-[92%] max-w-5xl transition-all duration-500">
  <div class="flex items-center justify-between px-6 py-3 rounded-[9999px] transition-all duration-500" id="nav-inner">
    <!-- Logo -->
    <a href="/" class="font-heading font-bold text-lg tracking-tight" style="color: var(--color-bg)">
      {brand.name}
    </a>

    <!-- Desktop nav -->
    <ul class="hidden md:flex items-center gap-6 list-none m-0 p-0">
      {navLinks.map(link => (
        <li>
          <a
            href={link.href}
            class="text-sm font-medium transition-all duration-200 hover:-translate-y-px"
            style="color: color-mix(in srgb, var(--color-bg) 80%, transparent)"
          >
            {link.label}
          </a>
        </li>
      ))}
    </ul>

    <!-- CTA + Hamburger -->
    <div class="flex items-center gap-3">
      <a href="/contact/" class="btn-primary hidden md:inline-flex text-sm py-2 px-5">
        {brand.cta}
      </a>
      <button id="nav-toggle" class="md:hidden p-2 rounded-full" aria-label="Toggle menu" style="color: var(--color-bg)">
        <Icon name="phosphor:list-bold" class="w-6 h-6" />
      </button>
    </div>
  </div>

  <!-- Mobile menu -->
  <div id="mobile-menu" class="hidden mt-2 rounded-[1.5rem] p-6 shadow-xl" style="background: var(--color-bg); border: 1px solid color-mix(in srgb, var(--color-dark) 10%, transparent)">
    <ul class="flex flex-col gap-4 list-none m-0 p-0">
      {navLinks.map(link => (
        <li>
          <a href={link.href} class="block font-medium py-1" style="color: var(--color-dark)">{link.label}</a>
        </li>
      ))}
      <li>
        <a href="/contact/" class="btn-primary w-full justify-center mt-2">{brand.cta}</a>
      </li>
    </ul>
  </div>
</nav>

<script>
  const navInner = document.getElementById('nav-inner')
  const toggle = document.getElementById('nav-toggle')
  const mobileMenu = document.getElementById('mobile-menu')

  function applyScrolledState() {
    navInner?.classList.add('bg-white/80', 'backdrop-blur-xl', 'shadow-lg', 'border', 'border-black/10')
    navInner?.querySelectorAll('a:not(.btn-primary)').forEach(a => {
      (a as HTMLElement).style.color = 'var(--color-dark)'
    })
    const logo = navInner?.querySelector('a:first-child') as HTMLElement
    if (logo) logo.style.color = 'var(--color-dark)'
    if (toggle) (toggle as HTMLElement).style.color = 'var(--color-dark)'
  }

  function applyTransparentState() {
    navInner?.classList.remove('bg-white/80', 'backdrop-blur-xl', 'shadow-lg', 'border', 'border-black/10')
    navInner?.querySelectorAll('a:not(.btn-primary)').forEach(a => {
      (a as HTMLElement).style.color = 'color-mix(in srgb, var(--color-bg) 80%, transparent)'
    })
    const logo = navInner?.querySelector('a:first-child') as HTMLElement
    if (logo) logo.style.color = 'var(--color-bg)'
    if (toggle) (toggle as HTMLElement).style.color = 'var(--color-bg)'
  }

  // On pages with a hero: transparent over hero, opaque once scrolled past.
  // On pages without a hero (Services, About, Contact, Blog, etc.): apply
  // the opaque state immediately so text is visible on the light background.
  const hero = document.querySelector('[data-hero]')
  if (hero) {
    const observer = new IntersectionObserver(([entry]) => {
      if (!entry.isIntersecting) {
        applyScrolledState()
      } else {
        applyTransparentState()
      }
    }, { threshold: 0.1 })
    observer.observe(hero)
  } else {
    applyScrolledState()
  }

  // Mobile toggle
  toggle?.addEventListener('click', () => {
    mobileMenu?.classList.toggle('hidden')
  })
</script>
```

### src/components/Hero.astro

```astro
---
import { brand } from '../data/brand'

// Preset hero line patterns
const heroPatterns: Record<string, { line1: string; line2: string }> = {
  A: { line1: `${brand.valueProp1.split(' ')[0]} is the`, line2: 'Difference.' },
  B: { line1: `${brand.name} meets`, line2: 'Precision.' },
  C: { line1: 'Control the', line2: 'Outcome.' },
  D: { line1: `${brand.valueProp1.split(' ')[0]} beyond`, line2: 'Limits.' },
  E: { line1: `${brand.name}.`, line2: 'Done Right.' },
  F: { line1: 'Clarity.', line2: 'Delivered.' },
  G: { line1: 'Your Best', line2: 'Self Awaits.' },
  H: { line1: 'Push Beyond', line2: 'The Limit.' },
  I: { line1: 'Food Made', line2: 'With Love.' },
  J: { line1: 'Glow From', line2: 'Within.' },
  // For custom: hero lines are resolved in Phase 0 and injected here at build time
  custom: { line1: brand.purpose.split(' ').slice(0, 3).join(' '), line2: 'Today.' },
}
const hero = heroPatterns[brand.preset] ?? heroPatterns['custom']
---

<section
  data-hero
  class="relative min-h-[100dvh] flex items-center overflow-hidden"
  style="background: var(--color-dark)"
>
  <!-- Background image -->
  <img
    src="/hero-bg.webp"
    alt="Cinematic background representing {brand.name}"
    class="absolute inset-0 w-full h-full object-cover"
    loading="eager"
    fetchpriority="high"
    style="opacity: 0.7"
  />

  <!-- Gradient: radial center vignette + linear bottom dark -->
  <div
    class="absolute inset-0"
    style="background: radial-gradient(ellipse at center, transparent 0%, color-mix(in srgb, var(--color-dark) 40%, transparent) 65%, var(--color-dark) 100%)"
  ></div>
  <div
    class="absolute inset-0"
    style="background: linear-gradient(to top, var(--color-dark) 0%, transparent 55%)"
  ></div>

  <!-- Content: vertically centered -->
  <div class="relative z-10 section w-full py-32 md:py-40">
    <div class="max-w-3xl">

      <!-- Social proof strip: value props as above-the-fold trust signals -->
      <div id="hero-proof" class="flex items-center gap-6 flex-wrap mb-8 opacity-0">
        {[brand.valueProp1, brand.valueProp2, brand.valueProp3].map(vp => (
          <span class="inline-flex items-center gap-2 font-mono text-xs" style="color: color-mix(in srgb, var(--color-bg) 55%, transparent)">
            <span style="color: var(--color-accent)">&#10003;</span>
            {vp}
          </span>
        ))}
      </div>

      <p
        id="hero-tag"
        class="font-mono text-xs tracking-[0.2em] uppercase mb-6 opacity-0"
        style="color: var(--color-accent)"
      >
        {brand.purpose}
      </p>

      <h1 id="hero-h1" class="m-0 p-0 opacity-0">
        <span
          class="block font-heading font-bold leading-none"
          style="color: var(--color-bg); font-size: clamp(2.5rem, 8vw, 6rem)"
        >
          {hero.line1}
        </span>
        <span
          class="block font-drama italic leading-none"
          style="color: var(--color-accent); font-size: clamp(3.5rem, 12vw, 9rem); font-style: italic"
        >
          {hero.line2}
        </span>
      </h1>

      <p
        id="hero-sub"
        class="mt-6 text-lg max-w-xl opacity-0 leading-relaxed"
        style="color: color-mix(in srgb, var(--color-bg) 75%, transparent)"
      >
        {brand.purpose}
      </p>

      <div id="hero-cta" class="mt-10 flex flex-wrap gap-4 opacity-0">
        <a href="/contact/" class="btn-primary text-base">
          {brand.cta}
        </a>
        <a href="/services/" class="btn-ghost" style="color: var(--color-bg); border-color: color-mix(in srgb, var(--color-bg) 30%, transparent)">
          Learn more
        </a>
      </div>

    </div>
  </div>

  <!-- Scroll indicator: animated scroll mouse at bottom center -->
  <div id="scroll-indicator" class="absolute bottom-10 left-1/2 -translate-x-1/2 flex flex-col items-center gap-2 opacity-0">
    <svg width="22" height="34" viewBox="0 0 22 34" fill="none" xmlns="http://www.w3.org/2000/svg">
      <rect x="1.5" y="1.5" width="19" height="31" rx="9.5" stroke-width="1.5"
        style="stroke: color-mix(in srgb, var(--color-bg) 25%, transparent)" />
      <rect id="scroll-dot" x="9.5" y="7" width="3" height="6" rx="1.5"
        style="fill: var(--color-accent)" />
    </svg>
    <span class="font-mono text-xs tracking-[0.15em] uppercase" style="color: color-mix(in srgb, var(--color-bg) 30%, transparent)">Scroll</span>
  </div>
</section>

<script>
  import gsap from 'gsap'

  document.addEventListener('DOMContentLoaded', () => {
    const ctx = gsap.context(() => {
      // Social proof strip
      gsap.fromTo('#hero-proof',
        { opacity: 0, y: -8 },
        { opacity: 1, y: 0, duration: 0.6, delay: 0.1, ease: 'power3.out' }
      )
      // Tag line
      gsap.fromTo('#hero-tag',
        { opacity: 0, y: 20 },
        { opacity: 1, y: 0, duration: 0.7, delay: 0.25, ease: 'power3.out' }
      )
      // Headline
      gsap.fromTo('#hero-h1',
        { opacity: 0, y: 50 },
        { opacity: 1, y: 0, duration: 1, delay: 0.45, ease: 'power3.out' }
      )
      // Sub copy
      gsap.fromTo('#hero-sub',
        { opacity: 0, y: 30 },
        { opacity: 1, y: 0, duration: 0.8, delay: 0.75, ease: 'power3.out' }
      )
      // CTA row
      gsap.fromTo('#hero-cta',
        { opacity: 0, y: 20 },
        { opacity: 1, y: 0, duration: 0.7, delay: 1, ease: 'power3.out' }
      )
      // Scroll indicator entrance
      gsap.fromTo('#scroll-indicator',
        { opacity: 0 },
        { opacity: 1, duration: 0.8, delay: 1.5, ease: 'power2.out' }
      )
      // Scroll dot bounce loop
      gsap.to('#scroll-dot', {
        y: 10,
        duration: 1.2,
        ease: 'power1.inOut',
        yoyo: true,
        repeat: -1,
        delay: 1.7,
      })
    })
    return () => ctx.revert()
  })
</script>
```

### src/components/Features.astro

Three interactive cards driven by the brand's three value propositions.

```astro
---
import { brand } from '../data/brand'
---

<section class="section">
  <div class="text-center mb-16">
    <h2 class="font-heading font-bold mb-4" style="font-size: clamp(2rem,5vw,3.5rem); color: var(--color-dark)">
      What sets us apart
    </h2>
    <p class="text-lg max-w-xl mx-auto" style="color: var(--color-muted)">{brand.purpose}</p>
  </div>

  <div class="grid grid-cols-1 md:grid-cols-3 gap-6">

    <!-- Card 1: Shuffler (Value Prop 1) -->
    <div class="card-surface p-8 flex flex-col gap-6 min-h-[380px]">
      <div>
        <p class="font-mono text-xs tracking-widest uppercase mb-2" style="color: var(--color-accent)">01</p>
        <h3 class="font-heading font-bold text-xl" style="color: var(--color-dark)">{brand.valueProp1}</h3>
        <p class="text-sm mt-2" style="color: var(--color-muted)">Consistently delivering what matters most.</p>
      </div>
      <div class="flex-1 relative overflow-hidden" style="min-height: 180px">
        <div id="shuffler" class="absolute inset-0 flex flex-col gap-2 p-2">
          {[brand.valueProp1, 'Proven results', 'Every time'].map((label, i) => (
            <div
              class="shuffler-card rounded-xl p-4 text-sm font-medium transition-all duration-500"
              data-index={i}
              style={`background: ${i === 0 ? 'var(--color-accent)' : 'color-mix(in srgb, var(--color-dark) 6%, transparent)'}; color: ${i === 0 ? 'var(--color-bg)' : 'var(--color-dark)'}; transform: translateY(${i * 12}px) scale(${1 - i * 0.04}); z-index: ${3 - i}`}
            >
              {label}
            </div>
          ))}
        </div>
      </div>
    </div>

    <!-- Card 2: Typewriter (Value Prop 2) -->
    <div class="card-surface p-8 flex flex-col gap-6 min-h-[380px]">
      <div>
        <p class="font-mono text-xs tracking-widest uppercase mb-2" style="color: var(--color-accent)">02</p>
        <h3 class="font-heading font-bold text-xl" style="color: var(--color-dark)">{brand.valueProp2}</h3>
        <p class="text-sm mt-2" style="color: var(--color-muted)">Real-time intelligence at your fingertips.</p>
      </div>
      <div class="flex-1 rounded-xl p-4 font-mono text-xs leading-relaxed" style="background: var(--color-dark); color: color-mix(in srgb, var(--color-bg) 70%, transparent)">
        <div class="flex items-center gap-2 mb-3">
          <span class="w-2 h-2 rounded-full animate-pulse" style="background: var(--color-accent)"></span>
          <span style="color: var(--color-accent)">Live Feed</span>
        </div>
        <div id="typewriter-output" class="min-h-[120px]"></div>
        <span id="typewriter-cursor" class="inline-block w-2 h-4 ml-0.5 animate-pulse" style="background: var(--color-accent)"></span>
      </div>
    </div>

    <!-- Card 3: Scheduler (Value Prop 3) -->
    <div class="card-surface p-8 flex flex-col gap-6 min-h-[380px]">
      <div>
        <p class="font-mono text-xs tracking-widest uppercase mb-2" style="color: var(--color-accent)">03</p>
        <h3 class="font-heading font-bold text-xl" style="color: var(--color-dark)">{brand.valueProp3}</h3>
        <p class="text-sm mt-2" style="color: var(--color-muted)">Structured to fit your life perfectly.</p>
      </div>
      <div class="flex-1">
        <div class="grid grid-cols-7 gap-1 mb-3">
          {['S','M','T','W','T','F','S'].map(d => (
            <div class="text-center text-xs font-mono py-1" style="color: var(--color-muted)">{d}</div>
          ))}
          {Array.from({length: 28}, (_, i) => (
            <div
              class="scheduler-day text-center text-xs rounded-lg py-2 cursor-pointer transition-all duration-200"
              data-day={i}
              style="background: color-mix(in srgb, var(--color-dark) 6%, transparent); color: var(--color-dark)"
            >
              {i + 1}
            </div>
          ))}
        </div>
        <button id="scheduler-save" class="btn-primary w-full justify-center text-sm py-2">
          Schedule session
        </button>
      </div>
    </div>

  </div>
</section>

<script>
  // Shuffler animation
  const cards = document.querySelectorAll('.shuffler-card')
  if (cards.length) {
    setInterval(() => {
      const arr = Array.from(cards)
      const last = arr.pop()!
      arr.unshift(last)
      arr.forEach((card, i) => {
        ;(card as HTMLElement).style.transform = `translateY(${i * 12}px) scale(${1 - i * 0.04})`
        ;(card as HTMLElement).style.zIndex = String(3 - i)
        ;(card as HTMLElement).style.background = i === 0 ? 'var(--color-accent)' : 'color-mix(in srgb, var(--color-dark) 6%, transparent)'
        ;(card as HTMLElement).style.color = i === 0 ? 'var(--color-bg)' : 'var(--color-dark)'
      })
    }, 3000)
  }

  // Typewriter animation
  const messages = [
    'Analysing your profile...',
    'Matching optimal approach...',
    'Recommendation ready.',
    '',
    'New session available today.',
    'Your plan updated.',
  ]
  const output = document.getElementById('typewriter-output')
  if (output) {
    let msgIndex = 0
    let charIndex = 0
    let currentLine = ''

    function type() {
      if (charIndex < messages[msgIndex].length) {
        currentLine += messages[msgIndex][charIndex]
        output.textContent = currentLine
        charIndex++
        setTimeout(type, 45)
      } else {
        setTimeout(() => {
          charIndex = 0
          msgIndex = (msgIndex + 1) % messages.length
          if (msgIndex === 0) currentLine = ''
          else currentLine += '\n'
          type()
        }, 1200)
      }
    }
    type()
  }

  // Scheduler animation
  const days = document.querySelectorAll('.scheduler-day')
  const saveBtn = document.getElementById('scheduler-save')
  let selectedDay: Element | null = null

  days.forEach(day => {
    day.addEventListener('click', () => {
      if (selectedDay) {
        ;(selectedDay as HTMLElement).style.background = 'color-mix(in srgb, var(--color-dark) 6%, transparent)'
        ;(selectedDay as HTMLElement).style.color = 'var(--color-dark)'
      }
      selectedDay = day
      ;(day as HTMLElement).style.background = 'var(--color-accent)'
      ;(day as HTMLElement).style.color = 'var(--color-bg)'
    })
  })

  saveBtn?.addEventListener('click', () => {
    if (selectedDay) {
      saveBtn.textContent = 'Scheduled!'
      setTimeout(() => { saveBtn.textContent = 'Schedule session' }, 2000)
    }
  })
</script>
```

### src/components/Philosophy.astro

```astro
---
import { brand } from '../data/brand'
---

<section class="relative overflow-hidden py-32 px-6" style="background: var(--color-dark)">
  <!-- Parallax texture -->
  <div
    id="philosophy-texture"
    class="absolute inset-0 bg-cover bg-center"
    style="background-image: url('/texture-bg.webp'); opacity: 0.08"
  ></div>

  <div class="relative z-10 max-w-4xl mx-auto">
    <p class="font-mono text-xs tracking-[0.2em] uppercase mb-8" style="color: var(--color-accent)">
      Our philosophy
    </p>

    <p class="font-heading text-xl mb-6 leading-relaxed" style="color: color-mix(in srgb, var(--color-bg) 50%, transparent)">
      Most approaches focus on surface-level solutions.
    </p>

    <h2 id="philosophy-headline" class="font-drama italic leading-tight m-0" style="font-size: clamp(2.5rem,7vw,6rem); color: var(--color-bg)">
      We focus on
      <span style="color: var(--color-accent)"> real outcomes</span>
      that last.
    </h2>

    <p class="mt-10 text-lg max-w-2xl leading-relaxed" style="color: color-mix(in srgb, var(--color-bg) 60%, transparent)">
      {brand.purpose}. Everything we do is built around this commitment.
    </p>
  </div>
</section>

<script>
  import gsap from 'gsap'
  import ScrollTrigger from 'gsap/ScrollTrigger'

  document.addEventListener('DOMContentLoaded', () => {
    gsap.registerPlugin(ScrollTrigger)
    const ctx = gsap.context(() => {
      // Parallax texture
      gsap.to('#philosophy-texture', {
        yPercent: 20,
        ease: 'none',
        scrollTrigger: {
          trigger: '#philosophy-texture',
          start: 'top bottom',
          end: 'bottom top',
          scrub: true,
        },
      })

      // Headline word reveal
      const headline = document.getElementById('philosophy-headline')
      if (headline) {
        gsap.fromTo(headline,
          { opacity: 0, y: 60 },
          {
            opacity: 1, y: 0, duration: 1.2, ease: 'power3.out',
            scrollTrigger: { trigger: headline, start: 'top 80%' },
          }
        )
      }
    })
    return () => ctx.revert()
  })
</script>
```

### src/components/Protocol.astro

```astro
---
import { brand } from '../data/brand'

const steps = [
  {
    number: '01',
    title: `Understand your ${brand.valueProp1.split(' ').slice(-1)[0]}`,
    description: `We begin by deeply understanding your goals and the specific outcomes you need from ${brand.name}.`,
    image: '/protocol-1.webp',
  },
  {
    number: '02',
    title: `Build your ${brand.valueProp2.split(' ').slice(-1)[0]}`,
    description: `Using our proven methodology, we design an approach built specifically around your situation.`,
    image: '/protocol-2.webp',
  },
  {
    number: '03',
    title: `Deliver ${brand.valueProp3.split(' ').slice(-1)[0]}`,
    description: `We execute with precision, track results, and refine until the outcome exceeds your expectations.`,
    image: '/protocol-3.webp',
  },
]
---

<section class="py-24 overflow-hidden" style="background: color-mix(in srgb, var(--color-dark) 4%, var(--color-bg))">
  <div class="section mb-0 pb-0">
    <h2 class="font-heading font-bold mb-4" style="font-size: clamp(2rem,5vw,3.5rem); color: var(--color-dark)">
      How it works
    </h2>
    <p class="text-lg max-w-xl mb-16" style="color: var(--color-muted)">
      A clear three-step process from first conversation to delivered outcome.
    </p>
  </div>

  <div id="protocol-stack" class="relative">
    {steps.map((step, i) => (
      <div
        class="protocol-card sticky"
        data-index={i}
        style={`top: ${80 + i * 20}px`}
      >
        <div class="section py-0 max-w-5xl">
          <div class="card-surface overflow-hidden grid md:grid-cols-2 min-h-[400px]">
            <!-- Image -->
            <div class="relative overflow-hidden min-h-[220px]">
              <img
                src={step.image}
                alt={step.title}
                class="absolute inset-0 w-full h-full object-cover"
                loading="lazy"
              />
            </div>
            <!-- Content -->
            <div class="p-10 flex flex-col justify-center gap-4">
              <p class="font-mono text-xs tracking-widest" style="color: var(--color-accent)">{step.number}</p>
              <h3 class="font-heading font-bold text-2xl md:text-3xl m-0" style="color: var(--color-dark)">
                {step.title}
              </h3>
              <p class="text-base leading-relaxed" style="color: var(--color-muted)">
                {step.description}
              </p>
              <a href="/contact/" class="btn-primary self-start mt-4">{brand.cta}</a>
            </div>
          </div>
        </div>
      </div>
    ))}
  </div>
  <!-- Spacer so page doesn't jump after last pinned card -->
  <div style="height: 20vh"></div>
</section>

<script>
  import gsap from 'gsap'
  import ScrollTrigger from 'gsap/ScrollTrigger'

  document.addEventListener('DOMContentLoaded', () => {
    gsap.registerPlugin(ScrollTrigger)
    const ctx = gsap.context(() => {
      const cards = gsap.utils.toArray<HTMLElement>('.protocol-card')
      cards.forEach((card, i) => {
        if (i === cards.length - 1) return
        gsap.to(card, {
          scale: 0.93,
          opacity: 0.6,
          filter: 'blur(2px)',
          ease: 'none',
          scrollTrigger: {
            trigger: cards[i + 1],
            start: 'top 80%',
            end: 'top 20%',
            scrub: true,
          },
        })
      })
    })
    return () => ctx.revert()
  })
</script>
```

### src/components/Pricing.astro

```astro
---
import { brand } from '../data/brand'

const tiers = [
  {
    name: 'Essential',
    price: 'Contact us',
    description: 'The perfect starting point.',
    features: ['Initial consultation', 'Core services', 'Email support'],
    featured: false,
    cta: brand.cta,
  },
  {
    name: 'Performance',
    price: 'Contact us',
    description: 'For serious results.',
    features: ['Everything in Essential', 'Priority scheduling', 'Dedicated support', 'Custom reporting'],
    featured: true,
    badge: 'Most Popular',
    cta: brand.cta,
  },
  {
    name: 'Enterprise',
    price: 'Custom',
    description: 'For organisations at scale.',
    features: ['Everything in Performance', 'Custom integrations', 'SLA guarantees', 'Account manager'],
    featured: false,
    cta: 'Contact sales',
  },
]
---

<section class="section">
  <div class="text-center mb-16">
    <h2 class="font-heading font-bold mb-4" style="font-size: clamp(2rem,5vw,3.5rem); color: var(--color-dark)">
      Simple, transparent pricing
    </h2>
    <p class="text-lg" style="color: var(--color-muted)">Choose the plan that fits your needs.</p>
  </div>

  <div class="grid grid-cols-1 md:grid-cols-3 gap-6 items-start">
    {tiers.map(tier => (
      <div
        class={`card-surface p-8 flex flex-col gap-6 relative ${tier.featured ? 'ring-2 scale-105 md:scale-105' : ''}`}
        style={tier.featured ? `ring-color: var(--color-accent); background: var(--color-primary)` : ''}
      >
        {tier.badge && (
          <span
            class="absolute -top-3 left-1/2 -translate-x-1/2 font-mono text-xs tracking-widest uppercase px-4 py-1 rounded-full"
            style="background: var(--color-accent); color: var(--color-bg)"
          >
            {tier.badge}
          </span>
        )}
        <div>
          <h3
            class="font-heading font-bold text-xl mb-1"
            style={`color: ${tier.featured ? 'var(--color-bg)' : 'var(--color-dark)'}`}
          >
            {tier.name}
          </h3>
          <p
            class="font-drama italic text-3xl mb-2"
            style={`color: ${tier.featured ? 'var(--color-accent)' : 'var(--color-accent)'}`}
          >
            {tier.price}
          </p>
          <p
            class="text-sm"
            style={`color: ${tier.featured ? 'color-mix(in srgb, var(--color-bg) 70%, transparent)' : 'var(--color-muted)'}`}
          >
            {tier.description}
          </p>
        </div>
        <ul class="flex flex-col gap-3 list-none m-0 p-0">
          {tier.features.map(f => (
            <li
              class="flex items-center gap-2 text-sm"
              style={`color: ${tier.featured ? 'color-mix(in srgb, var(--color-bg) 80%, transparent)' : 'var(--color-dark)'}`}
            >
              <span style="color: var(--color-accent)">✓</span>
              {f}
            </li>
          ))}
        </ul>
        <a href="/contact/" class="btn-primary justify-center text-center mt-auto">
          {tier.cta}
        </a>
      </div>
    ))}
  </div>
</section>
```

### src/components/Footer.astro

```astro
---
import { brand } from '../data/brand'
---

<footer class="mt-16 rounded-t-[3rem] px-6 py-16" style="background: var(--color-dark)">
  <div class="max-w-5xl mx-auto">
    <div class="grid grid-cols-1 md:grid-cols-3 gap-12 mb-12">
      <!-- Brand -->
      <div class="col-span-1">
        <p class="font-heading font-bold text-xl mb-2" style="color: var(--color-bg)">{brand.name}</p>
        <p class="text-sm leading-relaxed" style="color: color-mix(in srgb, var(--color-bg) 50%, transparent)">
          {brand.purpose}
        </p>
      </div>
      <!-- Nav -->
      <div>
        <p class="font-mono text-xs tracking-widest uppercase mb-4" style="color: var(--color-accent)">Pages</p>
        <ul class="flex flex-col gap-2 list-none m-0 p-0">
          {[['Services','/services/'],['About','/about/'],['Blog','/blog/'],['Contact','/contact/']].map(([label,href]) => (
            <li>
              <a href={href} class="text-sm transition-all hover:-translate-y-px inline-block" style="color: color-mix(in srgb, var(--color-bg) 60%, transparent)">
                {label}
              </a>
            </li>
          ))}
        </ul>
      </div>
      <!-- Legal -->
      <div>
        <p class="font-mono text-xs tracking-widest uppercase mb-4" style="color: var(--color-accent)">Legal</p>
        <ul class="flex flex-col gap-2 list-none m-0 p-0">
          <li><a href="/privacy/" class="text-sm" style="color: color-mix(in srgb, var(--color-bg) 60%, transparent)">Privacy Policy</a></li>
          <li><a href="/terms/" class="text-sm" style="color: color-mix(in srgb, var(--color-bg) 60%, transparent)">Terms of Service</a></li>
        </ul>
      </div>
    </div>

    <!-- Bottom bar -->
    <div class="flex flex-col md:flex-row items-center justify-between gap-4 pt-8 border-t" style="border-color: color-mix(in srgb, var(--color-bg) 10%, transparent)">
      <p class="text-xs font-mono" style="color: color-mix(in srgb, var(--color-bg) 30%, transparent)">
        &copy; {new Date().getFullYear()} {brand.name}. All rights reserved.
      </p>
      <!-- System status indicator -->
      <div class="flex items-center gap-2">
        <span class="w-2 h-2 rounded-full animate-pulse" style="background: #22c55e"></span>
        <span class="font-mono text-xs" style="color: color-mix(in srgb, var(--color-bg) 40%, transparent)">
          System Operational
        </span>
      </div>
    </div>
  </div>
</footer>
```

---

## Phase 11: Write All Pages

### src/pages/index.astro

```astro
---
import BaseLayout from '../layouts/BaseLayout.astro'
import Navbar from '../components/Navbar.astro'
import Hero from '../components/Hero.astro'
import Features from '../components/Features.astro'
import Philosophy from '../components/Philosophy.astro'
import Protocol from '../components/Protocol.astro'
import Pricing from '../components/Pricing.astro'
import Footer from '../components/Footer.astro'
import { homePageSchema } from '../lib/schema'
import { brand } from '../data/brand'
---

<BaseLayout
  title={`${brand.name} | ${brand.purpose}`}
  description={`${brand.purpose}. Discover how ${brand.name} can help you achieve results that last.`}
  schema={homePageSchema()}
>
  <Navbar />
  <Hero />
  <Features />
  <Philosophy />
  <Protocol />
  <Pricing />
  <Footer />
</BaseLayout>
```

### src/pages/services.astro

```astro
---
import BaseLayout from '../layouts/BaseLayout.astro'
import Navbar from '../components/Navbar.astro'
import Footer from '../components/Footer.astro'
import { servicesPageSchema, breadcrumbSchema } from '../lib/schema'
import { brand } from '../data/brand'

const description = `Explore ${brand.name}'s services. ${brand.valueProp1}, ${brand.valueProp2}, and ${brand.valueProp3} — built around your goals.`
---

<BaseLayout
  title={`Services | ${brand.name}`}
  description={description}
  schema={[servicesPageSchema(), breadcrumbSchema([{name:'Home',url:`https://${brand.domain}/`},{name:'Services',url:`https://${brand.domain}/services/`}])]}
>
  <Navbar />
  <main>
    <section class="section pt-40">
      <p class="font-mono text-xs tracking-widest uppercase mb-4" style="color: var(--color-accent)">What we offer</p>
      <h1 class="font-heading font-bold mb-6" style="font-size: clamp(2.5rem,6vw,5rem); color: var(--color-dark)">
        Built for results.<br />Not promises.
      </h1>
      <p class="text-xl max-w-2xl mb-16 leading-relaxed" style="color: var(--color-muted)">{description}</p>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
        {[
          { title: brand.valueProp1, icon: '01' },
          { title: brand.valueProp2, icon: '02' },
          { title: brand.valueProp3, icon: '03' },
        ].map(service => (
          <div class="card-surface p-8">
            <p class="font-mono text-xs tracking-widest uppercase mb-4" style="color: var(--color-accent)">{service.icon}</p>
            <h2 class="font-heading font-bold text-xl mb-3" style="color: var(--color-dark)">{service.title}</h2>
            <p class="text-sm leading-relaxed" style="color: var(--color-muted)">
              We bring precision and care to every aspect of {service.title.toLowerCase()}, ensuring outcomes that exceed your expectations.
            </p>
          </div>
        ))}
      </div>
    </section>
  </main>
  <Footer />
</BaseLayout>
```

### src/pages/about.astro

```astro
---
import BaseLayout from '../layouts/BaseLayout.astro'
import Navbar from '../components/Navbar.astro'
import Footer from '../components/Footer.astro'
import { aboutPageSchema, breadcrumbSchema } from '../lib/schema'
import { brand } from '../data/brand'
---

<BaseLayout
  title={`About | ${brand.name}`}
  description={`Learn about ${brand.name} — ${brand.purpose}. Our story, our values, and the team behind the results.`}
  schema={[...aboutPageSchema(), breadcrumbSchema([{name:'Home',url:`https://${brand.domain}/`},{name:'About',url:`https://${brand.domain}/about/`}])]}
>
  <Navbar />
  <main>
    <section class="section pt-40">
      <p class="font-mono text-xs tracking-widest uppercase mb-4" style="color: var(--color-accent)">About us</p>
      <h1 class="font-heading font-bold mb-8" style="font-size: clamp(2.5rem,6vw,5rem); color: var(--color-dark)">
        Why we exist
      </h1>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-16 max-w-4xl">
        <div>
          <p class="text-lg leading-relaxed mb-6" style="color: var(--color-muted)">
            {brand.name} was founded with a single purpose: {brand.purpose}.
          </p>
          <p class="text-base leading-relaxed" style="color: var(--color-muted)">
            We believe that {brand.valueProp1.toLowerCase()} should be accessible, reliable, and built around the people who need it most. That belief shapes everything we do.
          </p>
        </div>
        <div class="card-surface p-8">
          <h2 class="font-heading font-bold text-lg mb-4" style="color: var(--color-dark)">Our values</h2>
          <ul class="flex flex-col gap-3 list-none m-0 p-0">
            {[brand.valueProp1, brand.valueProp2, brand.valueProp3].map(v => (
              <li class="flex items-start gap-3 text-sm" style="color: var(--color-muted)">
                <span style="color: var(--color-accent); flex-shrink: 0">→</span>
                {v}
              </li>
            ))}
          </ul>
        </div>
      </div>
    </section>
  </main>
  <Footer />
</BaseLayout>
```

### src/pages/contact.astro

```astro
---
import BaseLayout from '../layouts/BaseLayout.astro'
import Navbar from '../components/Navbar.astro'
import Footer from '../components/Footer.astro'
import { contactPageSchema, breadcrumbSchema } from '../lib/schema'
import { brand } from '../data/brand'
---

<BaseLayout
  title={`Contact | ${brand.name}`}
  description={`Get in touch with ${brand.name}. ${brand.cta} — we respond within 24 hours.`}
  schema={[contactPageSchema(), breadcrumbSchema([{name:'Home',url:`https://${brand.domain}/`},{name:'Contact',url:`https://${brand.domain}/contact/`}])]}
>
  <Navbar />
  <main>
    <section class="section pt-40 max-w-3xl">
      <p class="font-mono text-xs tracking-widest uppercase mb-4" style="color: var(--color-accent)">Get in touch</p>
      <h1 class="font-heading font-bold mb-6" style="font-size: clamp(2.5rem,6vw,5rem); color: var(--color-dark)">
        Let's talk
      </h1>
      <p class="text-lg mb-12 leading-relaxed" style="color: var(--color-muted)">
        Ready to get started? We'd love to hear about your goals.
      </p>

      <form class="card-surface p-10 flex flex-col gap-6" id="contact-form">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div class="flex flex-col gap-2">
            <label class="font-mono text-xs tracking-widest uppercase" style="color: var(--color-muted)">Name</label>
            <input type="text" name="name" required class="rounded-xl px-4 py-3 text-sm border outline-none transition-all" style="background: color-mix(in srgb, var(--color-dark) 4%, transparent); border-color: color-mix(in srgb, var(--color-dark) 12%, transparent); color: var(--color-dark)" />
          </div>
          <div class="flex flex-col gap-2">
            <label class="font-mono text-xs tracking-widest uppercase" style="color: var(--color-muted)">Email</label>
            <input type="email" name="email" required class="rounded-xl px-4 py-3 text-sm border outline-none transition-all" style="background: color-mix(in srgb, var(--color-dark) 4%, transparent); border-color: color-mix(in srgb, var(--color-dark) 12%, transparent); color: var(--color-dark)" />
          </div>
        </div>
        <div class="flex flex-col gap-2">
          <label class="font-mono text-xs tracking-widest uppercase" style="color: var(--color-muted)">Message</label>
          <textarea name="message" rows="5" required class="rounded-xl px-4 py-3 text-sm border outline-none transition-all resize-none" style="background: color-mix(in srgb, var(--color-dark) 4%, transparent); border-color: color-mix(in srgb, var(--color-dark) 12%, transparent); color: var(--color-dark)"></textarea>
        </div>
        <button type="submit" class="btn-primary self-start">{brand.cta}</button>
        <p id="form-status" class="text-sm hidden" style="color: var(--color-accent)"></p>
      </form>
    </section>
  </main>
  <Footer />
</BaseLayout>

<script>
  const form = document.getElementById('contact-form') as HTMLFormElement
  const status = document.getElementById('form-status')
  form?.addEventListener('submit', (e) => {
    e.preventDefault()
    if (status) {
      status.textContent = 'Message sent! We will be in touch within 24 hours.'
      status.classList.remove('hidden')
    }
    form.reset()
  })
</script>
```

### src/pages/blog/index.astro

```astro
---
import { getCollection } from 'astro:content'
import BaseLayout from '../../layouts/BaseLayout.astro'
import Navbar from '../../components/Navbar.astro'
import Footer from '../../components/Footer.astro'
import { blogIndexSchema, breadcrumbSchema } from '../../lib/schema'
import { brand } from '../../data/brand'

const posts = (await getCollection('posts')).sort(
  (a, b) => new Date(b.data.publishedDate).getTime() - new Date(a.data.publishedDate).getTime()
)
---

<BaseLayout
  title={`Blog | ${brand.name}`}
  description={`Insights, guides, and updates from ${brand.name}. Explore articles on ${brand.valueProp1.toLowerCase()} and more.`}
  schema={[blogIndexSchema(), breadcrumbSchema([{name:'Home',url:`https://${brand.domain}/`},{name:'Blog',url:`https://${brand.domain}/blog/`}])]}
>
  <Navbar />
  <main>
    <section class="section pt-40">
      <p class="font-mono text-xs tracking-widest uppercase mb-4" style="color: var(--color-accent)">Our blog</p>
      <h1 class="font-heading font-bold mb-12" style="font-size: clamp(2.5rem,6vw,5rem); color: var(--color-dark)">
        Insights
      </h1>

      {posts.length === 0 ? (
        <p style="color: var(--color-muted)">No posts yet. Run <code>npm run new-post "Title"</code> to create your first one.</p>
      ) : (
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          {posts.map(post => (
            <a href={`/blog/${post.slug}/`} class="card-surface p-8 block no-underline group">
              <p class="font-mono text-xs tracking-widest uppercase mb-3" style="color: var(--color-accent)">
                {new Date(post.data.publishedDate).toLocaleDateString('en-US', { year:'numeric', month:'short', day:'numeric' })}
              </p>
              <h2 class="font-heading font-bold text-xl mb-3 group-hover:text-accent transition-colors" style="color: var(--color-dark)">
                {post.data.title}
              </h2>
              {post.data.excerpt && (
                <p class="text-sm leading-relaxed" style="color: var(--color-muted)">{post.data.excerpt}</p>
              )}
              <p class="text-sm font-medium mt-4 transition-all group-hover:translate-x-1" style="color: var(--color-accent)">
                Read more →
              </p>
            </a>
          ))}
        </div>
      )}
    </section>
  </main>
  <Footer />
</BaseLayout>
```

### src/pages/blog/[slug].astro

```astro
---
import { getCollection, render } from 'astro:content'
import BaseLayout from '../../layouts/BaseLayout.astro'
import Navbar from '../../components/Navbar.astro'
import Footer from '../../components/Footer.astro'
import { blogPostSchema, breadcrumbSchema } from '../../lib/schema'
import { brand } from '../../data/brand'

export async function getStaticPaths() {
  const posts = await getCollection('posts')
  return posts.map(post => ({ params: { slug: post.slug }, props: { post } }))
}

const { post } = Astro.props
const { Content } = await render(post)

const description = post.data.metaDescription ||
  post.data.excerpt ||
  `Read "${post.data.title}" on the ${brand.name} blog.`
---

<BaseLayout
  title={`${post.data.title} | ${brand.name}`}
  description={description}
  ogType="article"
  schema={[
    blogPostSchema({ title: post.data.title, publishedDate: post.data.publishedDate, excerpt: post.data.excerpt, author: post.data.author, slug: post.slug }),
    breadcrumbSchema([{name:'Home',url:`https://${brand.domain}/`},{name:'Blog',url:`https://${brand.domain}/blog/`},{name:post.data.title,url:`https://${brand.domain}/blog/${post.slug}/`}])
  ]}
>
  <Navbar />
  <main>
    <article class="section pt-40 max-w-3xl">
      <div class="mb-10">
        <a href="/blog/" class="font-mono text-xs tracking-widest uppercase transition-all hover:-translate-x-1 inline-flex items-center gap-2" style="color: var(--color-accent)">
          ← Back to blog
        </a>
      </div>
      <p class="font-mono text-xs tracking-widest uppercase mb-4" style="color: var(--color-muted)">
        {new Date(post.data.publishedDate).toLocaleDateString('en-US', { year:'numeric', month:'long', day:'numeric' })}
        {post.data.author && <> · {post.data.author}</>}
      </p>
      <h1 class="font-heading font-bold mb-8 leading-tight" style="font-size: clamp(2rem,5vw,4rem); color: var(--color-dark)">
        {post.data.title}
      </h1>
      <div class="prose max-w-none prose-headings:font-heading prose-headings:font-bold prose-a:text-accent">
        <Content />
      </div>
    </article>
  </main>
  <Footer />
</BaseLayout>
```

---

## Phase 12: Create Sample Blog Posts

```bash
mkdir -p src/content/posts
```

Write `src/content/posts/welcome.md`:
```markdown
---
title: "Welcome to {brand_name}"
publishedDate: "{today_date}"
excerpt: "We're excited to share what we're building and why we started {brand_name}."
author: "The {brand_name} Team"
metaDescription: "Learn about {brand_name} and our mission: {brand_purpose}. Discover what makes our approach different."
---

Welcome to the {brand_name} blog. This is where we share insights, updates, and ideas.

## Why we started

{brand_purpose}. That's the mission that drives everything we do.

## What to expect here

We'll be publishing articles on {brand_vp1}, {brand_vp2}, and {brand_vp3}. Practical, honest content — no fluff.

Stay tuned.
```

Replace all `{brand_*}` placeholders with actual values from the spawn prompt.

---

## Phase 13: Create the new-post Helper Script

```bash
mkdir -p scripts
```

Write `scripts/new-post.mjs`:
```javascript
#!/usr/bin/env node
import { writeFileSync, existsSync, mkdirSync } from 'fs'
import { join } from 'path'

const title = process.argv.slice(2).join(' ')
if (!title) {
  console.error('Usage: npm run new-post "Your Post Title"')
  process.exit(1)
}

const slug = title.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '')
const date = new Date().toISOString().split('T')[0]
const filename = `${date}-${slug}.md`
const dir = join(process.cwd(), 'src', 'content', 'posts')
const filepath = join(dir, filename)

if (!existsSync(dir)) mkdirSync(dir, { recursive: true })
if (existsSync(filepath)) {
  console.error(`File already exists: ${filepath}`)
  process.exit(1)
}

const template = `---
title: "${title}"
publishedDate: "${date}"
excerpt: "Write a brief excerpt here (1-2 sentences shown in the blog listing)."
author: "Your Name"
metaDescription: "Write a 140-155 character meta description here. Describe what this post is about and why readers should care."
---

## Introduction

Write your introduction here.

## Main content

Your content goes here. Use standard Markdown formatting.

- Use bullet points for lists
- Use **bold** for emphasis
- Use [links](https://example.com) for references

## Conclusion

Wrap up your post here.
`

writeFileSync(filepath, template)
console.log(`\nCreated: src/content/posts/${filename}`)
console.log('\nNext steps:')
console.log('  1. Open the file and write your content')
console.log('  2. Preview: npm run dev')
console.log('  3. Publish: git add . && git commit -m "add post: ' + title + '" && git push\n')
```

Add the script to `package.json`. Read it first, then add `"new-post": "node scripts/new-post.mjs"` to the scripts section.

---

## Phase 14: Create public/robots.txt and public/favicon.svg

Write `public/robots.txt`:
```
User-agent: *
Allow: /
Sitemap: https://{domain}/sitemap-index.xml
```

Write `public/favicon.svg` (simple monogram from brand initials):
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32">
  <rect width="32" height="32" rx="8" fill="var(--color-primary, #1a1a1a)"/>
  <text x="16" y="22" text-anchor="middle" font-family="sans-serif" font-weight="bold" font-size="16" fill="white">
    {BRAND_INITIAL}
  </text>
</svg>
```
Replace `{BRAND_INITIAL}` with the first letter of the brand name.

---

## Phase 15: Build Verification

```bash
npm run build
```

Must exit code 0. Common errors and fixes:

| Error | Fix |
|-------|-----|
| `Cannot find module 'astro:content'` | Check `src/content.config.ts` exists |
| `render is not a function` | Use `render(post)` from `astro:content`, not `post.render()` |
| `Unknown variable --color-primary` | Ensure `@import "tailwindcss"` is first line in global.css |
| `@utility with pseudo-selector` | Move `:hover` rules to `@layer components` |
| `Icon not found: phosphor:X` | Check icon name at phosphoricons.com, add weight suffix e.g. `-bold`, `-fill` |
| `Cannot find module 'gsap/ScrollTrigger'` | Use `import ScrollTrigger from 'gsap/ScrollTrigger'` not `/dist/...` |
| `tailwind.config.mjs does not exist` | Do not create this file. Tailwind v4 with `@tailwindcss/vite` has no separate config file — all config lives in `astro.config.mjs` and `global.css` |
| Missing image file | Re-run image generation for the missing file |
| TypeScript error in schema.ts | Check `post.author` optional chaining matches the schema z.string().optional() |

Fix all errors. Re-run `npm run build` until it passes cleanly.

---

## Completion Output

```
Build complete.
Project: {brand_slug}-site/
Pages: index, services, about, contact, blog/index, blog/[slug]
Images: hero-bg.webp, texture-bg.webp, protocol-1/2/3.webp, og-default.webp
Blog: src/content/posts/welcome.md (sample post)
New post script: npm run new-post "Post Title"
Build: PASS (zero errors)
```
