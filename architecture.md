# Skill: Astro Project Architecture

## When to use
When planning the structure of a new Astro project: choosing rendering mode, deciding between isolated project vs monorepo, picking integrations, defining how Astro talks to databases / APIs / bots. Covers the architectural decisions, not the code.

## User Preferences
> Claude: when planning an Astro project, **always ask**:
> - Static site (SSG), dynamic (SSR), or hybrid?
> - Isolated project or part of a monorepo?
> - Where does content come from? (Markdown files, headless CMS, external API, database)
> - Does the site need user accounts / auth? (If yes — see auth.md, requires SSR)
> - Are there background jobs? (Telegram bot, scheduled sync, scrapers)
> - Is there a separate backend API, or is Astro the whole stack?

---

## Rendering modes — choose early

| Mode | `output:` | When | Deploy shape |
|---|---|---|---|
| **Static (SSG)** | `'static'` | Marketing, blog, docs, portfolio, content that rarely changes | `dist/` served by Nginx/CDN — no Node runtime needed |
| **Server (SSR)** | `'server'` | Auth, user dashboards, real-time data, e-commerce, anything per-user | Node process (Docker/pm2) behind Nginx |
| **Hybrid** | `'static'` + `export: 'false'` per page | Mostly static with a few dynamic pages (e.g. contact form, /api) | Static files + a small Node service for the dynamic routes |

> Default recommendation: **SSG**. Only move to SSR when you genuinely need per-request logic. SSG gives the best Lighthouse scores and the simplest deploy.

---

## Decision tree

```
Does the page need data the server knows at request time?
├─ No (same content for every visitor)
│  └─ SSG — static HTML at build time
└─ Yes
   ├─ Is the per-request data user-specific?
   │  └─ SSR (full) or hybrid
   └─ Is it just a form submission or webhook?
      └─ Hybrid: SSG pages + a small /api endpoint
```

---

## Pattern 1: Static site (most common)

Pure Astro, no backend, no database. Perfect for: blogs, landings, docs, marketing.

```
my-site/
├── src/
│   ├── components/
│   ├── layouts/
│   ├── pages/
│   ├── content/            # Markdown / MDX
│   │   ├── config.ts
│   │   └── blog/
│   └── styles/
├── public/
│   ├── robots.txt
│   ├── ads.txt             # if AdSense (see adsense.md)
│   └── favicon.svg
├── astro.config.mjs
└── package.json
```

```mjs
// astro.config.mjs
import { defineConfig } from 'astro/config';
import sitemap from '@astrojs/sitemap';
import mdx from '@astrojs/mdx';
import tailwind from '@astrojs/tailwind';

export default defineConfig({
  site: 'https://example.com',
  output: 'static',
  integrations: [sitemap(), mdx(), tailwind()],
});
```

**Deploy**: `npm run build` → upload `dist/` to Nginx. See `deploy.md`.

---

## Pattern 2: Static Astro + external API

Astro is static at build, but fetches data from a separate backend at runtime on the client.

```
project/
├── site/                   # Astro static site
│   └── src/
│       ├── components/
│       └── pages/
└── api/                    # Separate Node service (Fastify / Hono / Express)
    ├── src/
    │   └── routes/
    └── package.json
```

- Astro fetches public data at build time (`getStaticPaths`)
- The client (`<script>`) calls the API for live data (search, prices, etc.)
- CORS configured on the API to allow the site's origin

Use when: the site is mostly content, but you need a search endpoint or live widget.

---

## Pattern 3: Headless CMS + Astro

Content lives in a CMS (Sanity, Contentful, Strapi, Storyblok); Astro fetches at build.

```
my-site/
├── src/
│   ├── lib/
│   │   └── cms.ts          # CMS client
│   ├── pages/
│   │   └── blog/
│   │       ├── index.astro
│   │       └── [...slug].astro
│   └── content/
│       └── config.ts        # Optional: sync CMS → Content Collections
└── astro.config.mjs
```

```ts
// src/lib/cms.ts
import { createClient } from '@sanity/client';

export const client = createClient({
  projectId: import.meta.env.SANITY_PROJECT_ID,
  dataset: 'production',
  apiVersion: '2024-01-01',
  useCdn: true,
});
```

```astro
---
// src/pages/blog/[...slug].astro
import { client } from '../../lib/cms';
import { getStaticPaths } from 'astro';

export async function getStaticPaths() {
  const posts = await client.fetch('*[_type == "post"]{ slug, title }');
  return posts.map((post) => ({
    params: { slug: post.slug.current },
    props: { post },
  }));
}

const { post } = Astro.props;
const full = await client.fetch('*[_type == "post" && slug.current == $slug][0]', {
  slug: post.slug.current,
});
---
```

Trigger rebuilds via CMS webhooks when content changes.

---

## Pattern 4: Astro SSR + database

Full-stack Astro: server-side rendering, direct DB access, auth, sessions.

```
my-app/
├── src/
│   ├── pages/
│   │   ├── index.astro
│   │   ├── dashboard.astro
│   │   └── api/
│   │       ├── auth/
│   │       │   └── telegram.ts
│   │       └── me.ts
│   ├── lib/
│   │   ├── prisma.ts
│   │   └── auth.ts
│   ├── middleware.ts        # session check
│   └── components/
├── prisma/
│   └── schema.prisma
├── astro.config.mjs
├── Dockerfile
└── docker-compose.yml
```

```mjs
// astro.config.mjs
import { defineConfig } from 'astro/config';
import node from '@astrojs/node';

export default defineConfig({
  output: 'server',
  adapter: node({ mode: 'standalone' }),
  server: { port: 3000, host: true },
});
```

```prisma
// prisma/schema.prisma
model User {
  id        String   @id @default(cuid())
  email     String?  @unique
  createdAt DateTime @default(now())
}

model Post {
  id        String   @id @default(cuid())
  title     String
  content   String
  authorId  String
  author    User     @relation(fields: [authorId], references: [id])
  createdAt DateTime @default(now())
}
```

**Deploy**: Docker container with the Node server. See `deploy.md` Step 4.

---

## Pattern 5: Astro + Telegram bot (monorepo)

Astro site + a Telegram bot that shares the database and auth. Common pattern for dashboards with bot notifications.

```
project/
├── apps/
│   ├── web/                  # Astro (SSR) — the dashboard
│   │   ├── src/
│   │   │   ├── pages/
│   │   │   ├── lib/
│   │   │   │   └── auth.ts   # shared with bot via package
│   │   │   └── middleware.ts
│   │   ├── prisma/
│   │   │   └── schema.prisma
│   │   └── astro.config.mjs
│   └── bot/                  # telegraf bot
│       ├── src/
│       │   ├── handlers/
│       │   └── bot.ts
│       └── package.json
├── packages/
│   └── shared/               # shared types, validators, utils
│       ├── types/
│       └── utils/
├── docker-compose.yml
└── Skills/
```

### docker-compose.yml

```yaml
services:
  db:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER}"]
      interval: 5s
      retries: 20

  web:
    build: ./apps/web
    restart: unless-stopped
    depends_on:
      db: { condition: service_healthy }
    ports:
      - "127.0.0.1:3000:3000"
    environment:
      DATABASE_URL: postgresql://${DB_USER}:${DB_PASSWORD}@db:5432/${DB_NAME}
      TELEGRAM_BOT_TOKEN: ${TELEGRAM_BOT_TOKEN}
    env_file: [.env]

  bot:
    build: ./apps/bot
    restart: unless-stopped
    depends_on:
      db: { condition: service_healthy }
    environment:
      DATABASE_URL: postgresql://${DB_USER}:${DB_PASSWORD}@db:5432/${DB_NAME}
      TELEGRAM_BOT_TOKEN: ${TELEGRAM_BOT_TOKEN}
      APP_URL: http://web:3000
    env_file: [.env]

volumes:
  postgres-data:
```

> Auth flow: see `auth.md` — Telegram Login Widget on the Astro side + `/start` deep link from the bot.

---

## Pattern 6: Astro + data pipeline (collector + analytics)

Astro frontend, separate services for data collection and read APIs. Mirrors the multi-service pattern (was previously used for the PoE2 data platform).

```
                              ┌──────────────────┐
                              │   Cloudflare     │
                              │   (DNS, CDN)     │
                              └────────┬─────────┘
                                       │
                    ┌──────────────────┴──────────────────┐
                    │              Nginx (443)              │
                    │   /api/* → API           /* → Web    │
                    └──────────────────┬──────────────────┘
                                       │
        ┌──────────────────────────────┼──────────────────────────────┐
        │                              │                              │
   ┌────▼─────┐                  ┌───▼────┐                    ┌───▼─────┐
   │  Web     │                  │  API   │                    │ Bot     │
   │ (Astro)  │                  │(Astro) │                    │(telegraf)│
   │  :3000   │◄────────────────►│ :3001  │◄─────────────────►│         │
   │          │  fetch            │        │  auth callback     │         │
   └────┬─────┘                  └───┬────┘                    └─────────┘
        │                            │
        └──────────────┬─────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
   ┌────▼─────┐  ┌─────▼────┐  ┌────▼────────┐
   │Analytics │  │Collector │  │ PostgreSQL  │
   │ (Astro)  │  │(cron job)│  │  :5432      │
   │  :3002   │  │          │  │             │
   └──────────┘  └───────────┘  └─────────────┘
```

| Service | Tech | Port | Purpose |
|---|---|---|---|
| `web/` | Astro | 3000 | Public-facing site |
| `api/` | Astro SSR (API routes) | 3001 | Auth, user data, write paths |
| `analytics/` | Astro SSR or Fastify | 3002 | Read-only analytics API |
| `collector/` | TypeScript script | — | ETL / scraper, runs on cron |
| `bot/` | telegraf | — | Telegram auth + notifications |

DB permissions:
| Service | Access |
|---|---|
| collector | WRITE on collector tables |
| analytics | READ ALL |
| api | READ collector + READ/WRITE user tables |
| web | No direct DB access — calls api/analytics |

---

## Content Collections schema (typical)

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

const docs = defineCollection({
  type: 'content',
  schema: z.object({
    title: z.string(),
    section: z.string(),
    order: z.number(),
  }),
});

export const collections = { blog, docs };
```

---

## Tech stack — defaults

| Layer | Technology | Why |
|---|---|---|
| **Framework** | Astro | Best Lighthouse scores, content-first |
| **Rendering** | SSG by default, SSR when needed | Static where possible, dynamic when required |
| **CSS** | Tailwind CSS 4 | Utility-first, small bundle, fast to write |
| **Content** | Content Collections | Type-safe Markdown/MDX with schemas |
| **Icons** | astro-icon + Iconify | Tree-shakeable, on-demand |
| **SSR adapter** | `@astrojs/node` | Simple, works everywhere Docker runs |
| **Database** | PostgreSQL 16 + Prisma | Type-safe, migrations, works with Astro SSR |
| **Auth** | Telegram (see `auth.md`) | No passwords, bot for notifications |
| **Bot** | telegraf | Mature Node.js Telegram framework |
| **Deploy** | Docker Compose + HestiaCP | Standardized server setup (see `deploy.md`) |
| **DNS** | Cloudflare proxied | CDN + SSL + DDoS (see `cloudflare.md`) |

---

## Integration matrix

| Need | Integration | Notes |
|---|---|---|
| Sitemap | `@astrojs/sitemap` | Auto `sitemap-index.xml` |
| MDX | `@astrojs/mdx` | Components inside Markdown |
| Tailwind | `@astrojs/tailwind` or Tailwind 4 Vite plugin | v4 uses the Vite plugin directly |
| React/Vue/Svelte islands | `@astrojs/react`, `@astrojs/vue`, `@astrojs/svelte` | Only when interactivity is needed |
| Images | built-in `astro:assets` | Auto WebP/AVIF, responsive |
| SEO | `astro-seo` or hand-rolled | Meta tags, OG, Twitter cards |
| Analytics | Yandex Metrika / GA via `<script>` | Or server-side via API route |
| AdSense | manual components (see `adsense.md`) | Not Auto Ads — for CLS control |
| DB | Prisma | Initialize in `src/lib/prisma.ts` |

---

## Directory: monorepo vs isolated

| Aspect | Isolated | Monorepo |
|---|---|---|
| Setup | `npm create astro` | pnpm workspaces / turborepo |
| Best for | Single site, marketing, blog | Site + API + bot sharing code |
| Shared code | Copy-paste | `packages/shared/` |
| CI/CD | One workflow | Workflow per app, shared cache |
| Deploy | One `dist/` | Per-app Docker images |

---

## Implementation phases (typical SSR project)

| Phase | Tasks |
|---|---|
| **1. Infrastructure** | Repo structure, Docker Compose, DB schema, shared types |
| **2. Core site** | Astro scaffolding, BaseLayout, routes, Tailwind |
| **3. Auth** | Telegram Login Widget, sessions, middleware (see `auth.md`) |
| **4. Dynamic features** | User dashboard, CRUD endpoints, forms |
| **5. Bot** | telegraf bot, deep link auth, notifications |
| **6. Polish** | SEO, sitemap, performance, error handling, monitoring |

---

## Environment variables — full set

```env
# Astro
PUBLIC_SITE_URL=https://example.com
PUBLIC_SITE_NAME=Site Name

# Database (SSR only)
DATABASE_URL=postgresql://user:password@db:5432/astro
DB_NAME=astro
DB_USER=astro
DB_PASSWORD=password

# Auth (see auth.md)
TELEGRAM_BOT_TOKEN=123456:ABC...
PUBLIC_TELEGRAM_BOT_USERNAME=myproject_bot
APP_URL=https://app.example.com

# AdSense (see adsense.md)
PUBLIC_ADSENSE_CLIENT=ca-pub-XXXXXXXXXXXXXXXX
PUBLIC_ADSENSE_ENABLED=true

# Analytics
PUBLIC_GA_ID=G-XXXXXXXXXX
PUBLIC_YANDEX_METRIKA=XXXXXX

# Cloudflare (see cloudflare.md)
CF_API_TOKEN=your-token
DEFAULT_SERVER_IP=91.142.84.40
```

---

## Related Skills

- **[astro.md](./astro.md)** — scaffolding, components, Content Collections
- **[deploy.md](./deploy.md)** — static and SSR deploy to a server
- **[auth.md](./auth.md)** — Telegram auth in Astro SSR
- **[cloudflare.md](./cloudflare.md)** — DNS management via Cloudflare API
- **[adsense.md](./adsense.md)** — AdSense monetization
- **[AGENTIC_BROWSING.md](./AGENTIC_BROWSING.md)** — building sites for AI agents
