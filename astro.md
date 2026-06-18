# Skill: Generating Astro Sites

## When to use
When creating a new Astro site — landing page, blog, documentation, content project, portfolio. Covers scaffolding, structure, components, SEO, optimization. The user handles deployment and server setup on their own.

## User Preferences
> Claude: when creating an Astro site, **always ask**:
> - Site type? (landing, blog, documentation, portfolio, media, SPA-like)
> - Content: where does content come from? (Markdown files, CMS, API, hardcoded)
> - Is `i18n` needed (multilingual)?
> - Integrations: AdSense, analytics (GA/Yandex/Metrika), contact forms?
> - Deployment: isolated project or inside an existing monorepo?
> - Is SSR needed or is SSG (static) enough?
> - Is Tailwind / a CSS framework used?
> - Which server to deploy to? (IP address — there are multiple servers, ask every time!)

### Default pattern
- **Rendering mode**: SSG (static) — Astro shows the best Lighthouse scores
- **CSS**: Tailwind CSS 4 — utility-first, fast to write, small bundle
- **Content**: Content Collections (Markdown/MDX) for blogs and docs
- **Fonts**: @fontsource/local or Google Fonts via `<link>`
- **Icons**: Astro Icon + Iconify or inline SVG
- **Deploy**: `astro build` → the user sets up the server themselves (HestiaCP / nginx / Docker)

---

## Project Structure

### Isolated project
```
astro-site/
├── src/
│   ├── components/       # Reusable UI components
│   │   ├── Header.astro
│   │   ├── Footer.astro
│   │   ├── Hero.astro
│   │   ├── Button.astro
│   │   └── Seo.astro
│   ├── layouts/
│   │   ├── BaseLayout.astro    # <html>, <head>, globals
│   │   └── PageLayout.astro    # Header + content + Footer
│   ├── pages/
│   │   ├── index.astro         # /
│   │   ├── about.astro         # /about
│   │   └── blog/
│   │       ├── index.astro     # /blog
│   │       └── [...slug].astro # /blog/post-slug
│   ├── content/
│   │   ├── config.ts           # Content Collections schema
│   │   └── blog/               # Markdown/MDX files
│   │       ├── post-1.md
│   │       └── post-2.mdx
│   ├── styles/
│   │   └── global.css          # Tailwind directives, CSS variables
│   └── utils/
│       ├── date.ts
│       └── seo.ts
├── public/
│   ├── favicon.svg
│   ├── robots.txt
│   └── ads.txt                 # If AdSense (see adsense.md)
├── astro.config.mjs
├── tailwind.config.mjs
├── .env
└── package.json
```

### In a monorepo
```
project/
├── apps/
│   └── site/            # Astro site
│       ├── src/
│       ├── public/
│       └── astro.config.mjs
├── packages/
│   └── shared/          # Shared types, utilities
├── docker-compose.yml
└── Skills/
```

---

## Scaffolding — quick start

### Creating a project

```bash
npm create astro@latest astro-site -- \
  --template minimal \
  --install \
  --git
```

### Installing dependencies (typical set)

```bash
cd astro-site

# CSS
npx astro add tailwind

# Integrations
npm install @astrojs/sitemap        # sitemap.xml
npm install astro-seo               # SEO meta tags
npm install @astrojs/mdx            # MDX support (if blog)
npm install @fontsource/inter       # Font (or another)

# Utilities
npm install astro-icon              # Icons
npm install @iconify-json/lucide    # Icon set (or another)
```

### astro.config.mjs — basic configuration

```mjs
import { defineConfig } from 'astro/config';
import tailwind from '@astrojs/tailwind';
import sitemap from '@astrojs/sitemap';
import mdx from '@astrojs/mdx';

export default defineConfig({
  site: 'https://example.com',
  output: 'static',           // 'server' for SSR
  // adapter: node(),          // Uncomment for SSR
  integrations: [
    tailwind(),
    sitemap({
      filter: (page) => !page.includes('/draft/'),
    }),
    mdx(),
  ],
  build: {
    inlineStylesheets: 'auto',
  },
  vite: {
    build: {
      cssMinify: true,
    },
  },
});
```

---

## Components

### BaseLayout — the base for all pages

```astro
---
// src/layouts/BaseLayout.astro
import '../styles/global.css';

interface Props {
  title: string;
  description?: string;
  image?: string;
  canonicalUrl?: string;
  lang?: string;
}

const {
  title,
  description = 'Default site description',
  image = '/og-image.jpg',
  canonicalUrl = new URL(Astro.url.pathname, Astro.site).href,
  lang = 'en',
} = Astro.props;
---

<!DOCTYPE html>
<html lang={lang}>
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content={description} />
  <meta name="generator" content={Astro.generator} />

  <!-- Canonical -->
  <link rel="canonical" href={canonicalUrl} />

  <!-- Open Graph -->
  <meta property="og:type" content="website" />
  <meta property="og:url" content={canonicalUrl} />
  <meta property="og:title" content={title} />
  <meta property="og:description" content={description} />
  <meta property="og:image" content={new URL(image, Astro.site).href} />

  <!-- Favicon -->
  <link rel="icon" type="image/svg+xml" href="/favicon.svg" />

  <title>{title}</title>
</head>
<body>
  <slot />
</body>
</html>
```

### PageLayout — with header and footer

```astro
---
// src/layouts/PageLayout.astro
import BaseLayout from './BaseLayout.astro';
import Header from '../components/Header.astro';
import Footer from '../components/Footer.astro';

interface Props {
  title: string;
  description?: string;
}

const { title, description } = Astro.props;
---

<BaseLayout title={title} description={description}>
  <Header />
  <main>
    <slot />
  </main>
  <Footer />
</BaseLayout>
```

### Seo component (extended)

```astro
---
// src/components/Seo.astro
interface Props {
  title: string;
  description: string;
  image?: string;
  type?: 'website' | 'article';
  publishedTime?: string;
  author?: string;
  noindex?: boolean;
}

const {
  title,
  description,
  image,
  type = 'website',
  publishedTime,
  author,
  noindex = false,
} = Astro.props;

const canonicalUrl = new URL(Astro.url.pathname, Astro.site).href;
const ogImage = image
  ? new URL(image, Astro.site).href
  : undefined;
---

{noindex && <meta name="robots" content="noindex, nofollow" />}
<meta property="og:title" content={title} />
<meta property="og:description" content={description} />
<meta property="og:type" content={type} />
<meta property="og:url" content={canonicalUrl} />
{ogImage && <meta property="og:image" content={ogImage} />}
{publishedTime && <meta property="article:published_time" content={publishedTime} />}
{author && <meta property="article:author" content={author} />}
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:title" content={title} />
<meta name="twitter:description" content={description} />
{ogImage && <meta name="twitter:image" content={ogImage} />}
<link rel="canonical" href={canonicalUrl} />
```

---

## Content Collections — blog / docs

### Configuration

```ts
// src/content/config.ts
import { defineCollection, z } from 'astro:content';

const blog = defineCollection({
  type: 'content',
  schema: z.object({
    title: z.string(),
    description: z.string(),
    pubDate: z.coerce.date(),
    updatedDate: z.coerce.date().optional(),
    heroImage: z.string().optional(),
    tags: z.array(z.string()).default([]),
    draft: z.boolean().default(false),
  }),
});

export const collections = { blog };
```

### Post list page

```astro
---
// src/pages/blog/index.astro
import PageLayout from '../../layouts/PageLayout.astro';
import { getCollection } from 'astro:content';

const posts = (await getCollection('blog'))
  .filter((post) => !post.data.draft)
  .sort((a, b) => b.data.pubDate.valueOf() - a.data.pubDate.valueOf());
---

<PageLayout title="Blog" description="All publications">
  <section class="max-w-3xl mx-auto px-4 py-12">
    <h1 class="text-4xl font-bold mb-8">Blog</h1>
    <div class="space-y-8">
      {posts.map((post) => (
        <article class="border-b pb-6">
          <time class="text-sm text-gray-500">
            {post.data.pubDate.toLocaleDateString('en-US')}
          </time>
          <h2 class="text-2xl font-semibold mt-1">
            <a href={`/blog/${post.slug}`} class="hover:underline">
              {post.data.title}
            </a>
          </h2>
          <p class="text-gray-600 mt-2">{post.data.description}</p>
          {post.data.tags.length > 0 && (
            <div class="flex gap-2 mt-3">
              {post.data.tags.map((tag) => (
                <span class="text-xs bg-gray-100 px-2 py-1 rounded">{tag}</span>
              ))}
            </div>
          )}
        </article>
      ))}
    </div>
  </section>
</PageLayout>
```

### Post page

```astro
---
// src/pages/blog/[...slug].astro
import PageLayout from '../../layouts/PageLayout.astro';
import { getCollection } from 'astro:content';

export async function getStaticPaths() {
  const posts = await getCollection('blog');
  return posts.map((post) => ({
    params: { slug: post.slug },
    props: { post },
  }));
}

const { post } = Astro.props;
const { Content } = await post.render();
---

<PageLayout title={post.data.title} description={post.data.description}>
  <article class="max-w-3xl mx-auto px-4 py-12 prose prose-lg">
    {post.data.heroImage && (
      <img src={post.data.heroImage} alt={post.data.title} class="rounded-xl mb-8" />
    )}
    <time class="text-sm text-gray-500">
      {post.data.pubDate.toLocaleDateString('en-US')}
    </time>
    <h1 class="text-4xl font-bold mt-2 mb-8">{post.data.title}</h1>
    <Content />
  </article>
</PageLayout>
```

---

## Build

```bash
# Build static output (result in dist/)
npm run build

# Preview locally
npm run preview
```

> The result of `npm run build` is a `dist/` folder with static HTML/CSS/JS. Deployment and server setup is done by the user.

---

## SEO — required minimum

### robots.txt

```
User-agent: *
Allow: /
Sitemap: https://example.com/sitemap-index.xml

# Do not index drafts
Disallow: /draft/
```

### Structured Data (JSON-LD)

```astro
---
// src/components/JsonLd.astro
interface Props {
  type: 'Website' | 'Article' | 'Organization';
  data: Record<string, any>;
}
const { type, data } = Astro.props;

const schema = {
  '@context': 'https://schema.org',
  '@type': type,
  ...data,
};
---

<script type="application/ld+json" set:html={JSON.stringify(schema)} />
```

Usage:

```astro
<JsonLd type="Organization" data={{
  name: 'Site Name',
  url: 'https://example.com',
  logo: 'https://example.com/logo.svg',
}} />
```

### Performance metrics

Astro delivers excellent numbers out of the box. Targets:

| Metric | Target | How to reach |
|---|---|---|
| Lighthouse Performance | > 95 | SSG, minimal JS, lazy loading |
| LCP | < 2.5s | `fetchpriority="high"` on hero images |
| CLS | < 0.1 | Explicit `width`/`height` on images |
| INP | < 200ms | Minimal JS, no heavy handlers |

---

## Image optimization

```astro
---
import { Image } from 'astro:assets';
import heroImage from '../assets/hero.jpg';
---

<!-- Automatic optimization: WebP/AVIF, responsive sizes -->
<Image
  src={heroImage}
  alt="Description"
  width={1200}
  height={630}
  loading="eager"
  fetchpriority="high"
/>

<!-- Lazy loaded -->
<Image
  src={heroImage}
  alt="Description"
  widths={[400, 800, 1200]}
  sizes="(max-width: 768px) 100vw, 50vw"
  loading="lazy"
/>
```

> Images from `src/assets/` are processed automatically. Files in `public/` are served as-is.

---

## Common tasks

### Redirects

```mjs
// astro.config.mjs
export default defineConfig({
  redirects: {
    '/old-page': '/new-page',
    '/blog/old-post': '/blog/new-post',
  },
});
```

### Custom 404

```astro
---
// src/pages/404.astro
import PageLayout from '../layouts/PageLayout.astro';
---

<PageLayout title="404 — Page Not Found">
  <section class="max-w-3xl mx-auto px-4 py-24 text-center">
    <h1 class="text-6xl font-bold">404</h1>
    <p class="text-xl mt-4 text-gray-600">Page not found</p>
    <a href="/" class="mt-8 inline-block px-6 py-3 bg-blue-600 text-white rounded-lg hover:bg-blue-700">
      Back home
    </a>
  </section>
</PageLayout>
```

### i18n (basic)

```ts
// src/i18n/utils.ts
export const languages = { en: 'English', ru: 'Русский' };
export const defaultLang = 'en';

export function getLangFromUrl(url: URL) {
  const [, lang] = url.pathname.split('/');
  if (lang in languages) return lang as keyof typeof languages;
  return defaultLang;
}
```

Page structure:
```
src/pages/
├── index.astro              # → redirect to /en/
├── en/
│   ├── index.astro
│   └── about.astro
└── ru/
    ├── index.astro
    └── about.astro
```

---

## New Astro site checklist

- [ ] `npm create astro` executed, project runs locally
- [ ] Tailwind connected and working
- [ ] `BaseLayout` and `PageLayout` created
- [ ] SEO: `<title>`, `<meta description>`, Open Graph, canonical on every page
- [ ] `robots.txt` and `sitemap.xml` configured
- [ ] Images optimized (`<Image>` from `astro:assets`)
- [ ] Content Collections configured (if blog/docs)
- [ ] 404 page created
- [ ] `astro build` succeeds without errors
- [ ] Lighthouse Performance > 90
- [ ] Mobile responsiveness verified

---

## Environment variables

```env
# Astro
PUBLIC_SITE_URL=https://example.com
PUBLIC_SITE_NAME=Site Name

# AdSense (if connected — see adsense.md)
PUBLIC_ADSENSE_CLIENT=ca-pub-XXXXXXXXXXXXXXXX
PUBLIC_ADSENSE_ENABLED=true

# Analytics
PUBLIC_GA_ID=G-XXXXXXXXXX
PUBLIC_YANDEX_METRIKA=XXXXXX
```

---

## Related Skills

- **[deploy.md](./deploy.md)** — deploy to server (HestiaCP + Docker)
- **[architecture.md](./architecture.md)** — stack, monorepo
- **[adsense.md](./adsense.md)** — monetization via Google AdSense
- **[cloudflare.md](./cloudflare.md)** — DNS management (A records) via Cloudflare API
- **[AGENTIC_BROWSING.md](./AGENTIC_BROWSING.md)** — building sites for AI agents
