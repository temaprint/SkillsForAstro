# Agentic Browsing Development Guide (Astro)

## Purpose

This document defines the standards required to build Astro websites that work effectively for:

* Human users
* Search engine crawlers
* Screen readers
* AI assistants
* Autonomous AI agents

The goal is to ensure Astro sites are understandable, navigable, and actionable without requiring visual interpretation.

> **Why Astro is ideal for agentic browsing**: Astro ships static HTML by default. Crawlers, screen readers, and AI agents see meaningful content immediately — no JS hydration required. This guide keeps that property intact.

---

# What is Agentic Browsing?

Agentic Browsing is the ability of an AI agent to:

* Understand page structure
* Navigate content
* Find information
* Complete forms
* Execute actions
* Interact with applications autonomously

Examples include:

* ChatGPT Operator
* OpenAI Agents
* Claude
* Gemini
* Browser Use
* Manus
* LangGraph Agents
* MCP Clients

---

# Core Principle

Do not design Astro sites as collections of visual components.

Design Astro sites as systems of actions and information.

An AI agent should always be able to answer:

* What is this?
* Where am I?
* What actions are available?
* What happens next?

---

# 1. Use Semantic HTML

Prefer semantic elements over generic containers. Astro components render to plain HTML at build time — use that to your advantage.

Good:

```astro
---
// src/components/PageShell.astro
---
<header>
  <nav>
    <slot name="nav" />
  </nav>
</header>
<main>
  <article>
    <slot />
  </article>
</main>
<footer>
  <slot name="footer" />
</footer>
```

Bad:

```astro
<div class="header">
  <div class="navigation">
    <div class="content" />
  </div>
</div>
```

---

# 2. Accessibility First

AI agents rely on the Accessibility Tree more than the visual DOM.

Every interactive element should have:

* A clear role
* A clear accessible name
* A clear state

Good:

```astro
---
// src/components/PurchaseButton.astro
interface Props { plan: string; price: number; }
const { plan, price } = Astro.props;
---
<button aria-label={`Purchase ${plan} subscription for $${price}/month`}>
  Buy
</button>
```

Bad:

```astro
<button>Click Here</button>
```

---

# 3. Never Hide Interactive Elements

Avoid:

```astro
<div aria-hidden="true">
  <button>Buy</button>
</div>
```

Hidden elements must not contain:

* Buttons
* Links
* Inputs
* Focusable controls

If a section is hidden from accessibility tools, all interactive descendants must also be inaccessible.

---

# 4. Implement Accessible Dialogs

> For interactive dialogs in Astro, use an island framework (React/Vue/Svelte) via `client:` directives. The dialog markup below applies regardless.

Modal dialogs should:

* Move focus into the dialog
* Trap keyboard focus
* Support Escape key closing
* Use `aria-modal="true"`
* Use `role="dialog"`

Example:

```astro
---
// src/components/Modal.astro
interface Props { title: string; }
const { title } = Astro.props;
---
<div
  role="dialog"
  aria-modal="true"
  aria-labelledby="dialog-title">
  <h2 id="dialog-title">{title}</h2>
  <slot />
</div>
```

---

# 5. Label Every Form Field

Every input must have an associated label. Astro forms (SSG or SSR) follow standard HTML semantics.

Good:

```astro
---
// src/components/ContactForm.astro
---
<form action="/api/contact" method="POST">
  <label for="email">Email Address</label>
  <input id="email" name="email" type="email" required />

  <label for="message">Message</label>
  <textarea id="message" name="message" required></textarea>

  <button type="submit">Send</button>
</form>
```

Bad:

```astro
<input placeholder="Email Address" />
```

Placeholders are not labels.

---

# 6. Use Descriptive Button Text

Bad:

```astro
<button>Learn More</button>
```

Good:

```astro
<button>Learn More About Enterprise Pricing</button>
```

The action should be understandable without surrounding context.

---

# 7. Create Meaningful URLs

Astro's file-based routing makes this trivial — name files by intent.

Good:

```
src/pages/products/iphone-17.astro       -> /products/iphone-17
src/pages/blog/agentic-browsing.astro    -> /blog/agentic-browsing
src/pages/pricing.astro                  -> /pricing
```

Bad:

```
src/pages/page?id=784.astro              # not even valid Astro
```

URLs should communicate resource intent. Use Content Collections slugs for blog/docs:

```astro
---
// src/pages/blog/[...slug].astro — slugs come from filenames
import { getCollection } from 'astro:content';
export async function getStaticPaths() {
  const posts = await getCollection('blog');
  return posts.map((post) => ({ params: { slug: post.slug } }));
}
---
```

---

# 8. Prefer SSR and Static Rendering

Astro SSG is the gold standard for agentic browsing — HTML is generated at build time with full content.

Preferred:

* **Astro SSG** (default) — content in HTML, no JS needed
* Astro SSR with `@astrojs/node` — for per-request data
* Astro hybrid — static by default, dynamic where needed

Avoid:

* Empty HTML shells
* JS-only content rendering
* Critical content loaded exclusively after hydration
* Hiding main content behind `<script>` that fetches on load

> Astro's `client:` directives (e.g. `client:load`, `client:visible`) hydrate islands without blocking the initial HTML. Keep critical content server-rendered.

---

# 9. Use Real Navigation Links

Good:

```astro
---
// src/components/Header.astro
const links = [
  { href: '/pricing', label: 'Pricing' },
  { href: '/blog', label: 'Blog' },
  { href: '/contact', label: 'Contact' },
];
---
<header>
  <nav>
    {links.map((link) => (
      <a href={link.href}>{link.label}</a>
    ))}
  </nav>
</header>
```

Avoid relying solely on client-side JavaScript routing. Real `<a>` tags exist in the document structure that crawlers and agents can follow.

---

# 10. Expose Action Outcomes

Agents should be able to determine whether an action succeeded. For Astro API routes, return semantic HTML or ARIA-live regions.

Success (SSR/SSG with client script):

```astro
<div role="status">
  Order created successfully.
</div>
```

Error:

```astro
<div role="alert">
  Payment failed.
</div>
```

Astro API route example:

```typescript
// src/pages/api/contact.ts
import type { APIRoute } from 'astro';

export const POST: APIRoute = async ({ request }) => {
  const data = await request.formData();
  // ... process
  return new Response(
    JSON.stringify({ ok: true, message: 'Message sent' }),
    { status: 200, headers: { 'Content-Type': 'application/json' } }
  );
};
```

The client side then renders `<div role="status">` on success.

---

# 11. Implement Structured Data

Use Schema.org JSON-LD. Astro renders this as a `<script type="application/ld+json">` tag at build time.

Common types:

* Organization
* Product
* Article
* FAQ
* Event
* LocalBusiness
* Person

Reusable Astro component:

```astro
---
// src/components/JsonLd.astro
interface Props {
  data: Record<string, any>;
}
const { data } = Astro.props;
const schema = { '@context': 'https://schema.org', ...data };
---
<script type="application/ld+json" set:html={JSON.stringify(schema)} />
```

Usage in a blog post layout:

```astro
---
// src/layouts/BlogPost.astro
import JsonLd from '../components/JsonLd.astro';
const { title, description, pubDate, author } = Astro.props;
---
<JsonLd data={{
  '@type': 'Article',
  headline: title,
  description,
  datePublished: pubDate,
  author: { '@type': 'Person', name: author },
}} />
```

---

# 12. Structure Content Logically

Every page should answer:

* Who?
* What?
* Where?
* When?
* Why?
* How much?
* What happens next?

Information should be explicit rather than implied. Use Content Collections frontmatter to make this explicit per page:

```md
---
title: "Agentic Browsing: A Guide"
description: "How to build websites that work for AI agents."
pubDate: 2026-06-18
author: "Jane Doe"
category: "Engineering"
readingTime: "8 min"
---

Article content here...
```

Then render frontmatter as visible metadata on the page.

---

# 13. Do Not Depend on Visual Signals

AI agents may not interpret:

* Colors
* Icons
* Positioning
* Animations

Always provide textual meaning.

Bad:

```astro
<span class="green-dot" />
```

Good:

```astro
<span>Status: <strong>Active</strong></span>
```

---

# 14. Expose State Changes

Interactive components should expose state through ARIA.

> These components typically use an Astro island (React/Vue/Svelte). The HTML output is what matters to agents.

Example (React island inside Astro):

```astro
---
// src/components/MenuToggle.astro
---
<MenuToggle client:load />
```

```tsx
// src/components/MenuToggle.tsx (React island)
import { useState } from 'react';

export default function MenuToggle() {
  const [open, setOpen] = useState(false);
  return (
    <button aria-expanded={open} onClick={() => setOpen(!open)}>
      Menu
    </button>
  );
}
```

State should always be machine-readable.

---

# 15. Use Real Tables for Tabular Data

Good:

```astro
---
// src/components/PriceTable.astro
interface Props { rows: Array<{ name: string; price: number; }; };
const { rows } = Astro.props;
---
<table>
  <thead>
    <tr>
      <th scope="col">Item</th>
      <th scope="col">Price</th>
    </tr>
  </thead>
  <tbody>
    {rows.map((row) => (
      <tr>
        <th scope="row">{row.name}</th>
        <td>${row.price}</td>
      </tr>
    ))}
  </tbody>
</table>
```

Bad:

```astro
<div class="table">
  <div class="row">...</div>
</div>
```

---

# 16. Maintain a Valid Accessibility Tree

Regularly test with:

* Lighthouse Accessibility
* Agentic Browsing Audits
* Axe
* WAVE

Critical accessibility violations should block deployment.

> Astro's lack of runtime JS by default keeps the accessibility tree stable between page load and any hydration. Keep it that way — don't add JS that mutates the tree after paint.

---

# 17. Prepare for MCP Integration

Future AI systems will increasingly interact through protocols instead of UI automation.

Astro SSR sites can expose endpoints alongside pages:

* REST APIs in `src/pages/api/`
* OpenAPI specs at `/api/openapi.json`
* MCP Servers as a separate service

Consider exposing:

```http
GET /api/products
POST /api/orders
GET /api/orders/{id}
```

If a human can perform an action on the Astro site, an agent should ideally be able to perform it via an API endpoint too.

---

# 18. Create API Equivalents for User Actions

Important workflows should have programmatic access. In Astro SSR these are just `src/pages/api/*.ts` files.

```typescript
// src/pages/api/orders.ts
import type { APIRoute } from 'astro';

export const GET: APIRoute = async ({ url }) => {
  const orders = await getOrders();
  return new Response(JSON.stringify(orders), {
    headers: { 'Content-Type': 'application/json' },
  });
};

export const POST: APIRoute = async ({ request }) => {
  const body = await request.json();
  const order = await createOrder(body);
  return new Response(JSON.stringify(order), { status: 201 });
};
```

```typescript
// src/pages/api/orders/[id].ts
import type { APIRoute } from 'astro';

export const GET: APIRoute = async ({ params }) => {
  const order = await getOrder(params.id!);
  return new Response(JSON.stringify(order));
};
```

---

# 19. Machine Readability Wins

When choosing between:

* Visual sophistication
* Structural clarity

Always prioritize structural clarity.

Readable Astro components outperform visually complex ones in agent-driven environments. Static HTML + clear semantics beats a JS-heavy SPA every time.

---

# 20. Astro-Specific Agentic Patterns

### 20.1 Sitemap.xml (auto-generated)

```mjs
// astro.config.mjs
import sitemap from '@astrojs/sitemap';

export default defineConfig({
  site: 'https://example.com',
  integrations: [sitemap()],
});
```

Serves `/sitemap-index.xml` automatically.

### 20.2 robots.txt

```
# public/robots.txt
User-agent: *
Allow: /

Sitemap: https://example.com/sitemap-index.xml
```

### 20.3 Content Collections as structured data source

```ts
// src/content/config.ts
import { defineCollection, z } from 'astro:content';

const products = defineCollection({
  type: 'data',           // JSON/YAML data
  schema: z.object({
    name: z.string(),
    price: z.number(),
    description: z.string(),
    inStock: z.boolean(),
  }),
});

export const collections = { products };
```

This gives agents reliable, schema-validated data on every product page.

### 20.4 Middleware for agent detection (optional)

```typescript
// src/middleware.ts
import { defineMiddleware } from 'astro:middleware';

export const onRequest = defineMiddleware(async (context, next) => {
  const ua = context.request.headers.get('user-agent') ?? '';
  context.locals.isAgent = /ChatGPT|Claude|Gemini|Browser-Use/i.test(ua);
  return next();
});
```

Use to optionally render a simpler, agent-optimized variant.

### 20.5 Server islands for dynamic content

In Astro 5+, server islands let you keep a page static but stream in a single dynamic component. Use this for content that must be live (e.g. current price) without turning the whole page into SSR.

```astro
<PriceTicker component-server:defer />
```

---

# 21. Agent-Ready Checklist

Before deployment verify:

* [ ] Lighthouse Accessibility score above 95
* [ ] Agentic Browsing audits pass
* [ ] Every form field has a label
* [ ] No focusable elements inside `aria-hidden` containers
* [ ] Every button has a meaningful accessible name
* [ ] Every image has an appropriate `alt` attribute
* [ ] `sitemap-index.xml` exists (via `@astrojs/sitemap`)
* [ ] `robots.txt` exists
* [ ] Structured data (JSON-LD) is implemented
* [ ] Core content is available without JavaScript (Astro default)
* [ ] Navigation uses real `<a>` links
* [ ] Critical workflows have API endpoints
* [ ] No critical accessibility issues remain
* [ ] Dialogs are fully accessible
* [ ] Accessibility Tree is valid
* [ ] Content Collections schema is in place for content types
* [ ] URL paths are human- and agent-readable

---

# Agent-Ready Golden Rule

If an autonomous AI agent can understand the Astro page, navigate it, and successfully complete a task without relying on visual interpretation, the website is ready for the Agentic Web.

Astro's static-first philosophy makes this the default — your job is to not break it.

---

## Related Skills

- **[astro.md](./astro.md)** — scaffolding, components, Content Collections
- **[architecture.md](./architecture.md)** — rendering modes, project structure
- **[deploy.md](./deploy.md)** — static and SSR deploy
