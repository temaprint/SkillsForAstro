# Astro Skills for AI Agents

A curated collection of skill files that teach AI coding assistants (Claude Code, Cursor, Copilot, etc.) how to build, deploy, and maintain **Astro websites** the right way.

Each skill is a single Markdown file that drops into your project's context and gives the AI a clear playbook for a specific domain — scaffolding, auth, AdSense, deployment, agentic-friendly markup, and more.

---

## Why this exists

Astro is fast, but the surrounding decisions (SSG vs SSR, where to put auth, how to wire AdSense without tanking Core Web Vitals, how to talk to Cloudflare) are easy to get wrong. These skills encode proven defaults so an AI agent doesn't have to rediscover them on every project.

- **Opinionated defaults** — every skill ships with a "default pattern" section
- **Drop-in ready** — Markdown files, no setup, no dependencies
- **Cross-referenced** — skills link to each other so the AI follows the right chain
- **AI-first phrasing** — every skill has a "User Preferences / always ask" block that forces the AI to confirm critical choices instead of guessing

---

## Skills included

| File | Purpose |
|---|---|
| [`astro.md`](./astro.md) | Scaffolding, layouts, Content Collections, SEO, image optimization — the core skill for any new Astro site |
| [`architecture.md`](./architecture.md) | Choosing SSG vs SSR vs hybrid, project structure (isolated vs monorepo), and 6 proven architecture patterns |
| [`auth.md`](./auth.md) | Telegram-based authentication for Astro SSR — Login Widget, bot `/start` deep links, sessions, middleware |
| [`deploy.md`](./deploy.md) | Deploying static (rsync `dist/`) and SSR (Docker + Node adapter) Astro sites to a HestiaCP + Ubuntu server |
| [`cloudflare.md`](./cloudflare.md) | Managing Cloudflare DNS A records via the API, with a copy-paste `cf-dns.sh` script |
| [`adsense.md`](./adsense.md) | Google AdSense integration: AdUnit/LazyAd components, placement strategy, CMP, CLS control |
| [`AGENTIC_BROWSING.md`](./AGENTIC_BROWSING.md) | Building Astro sites that AI agents, crawlers, and screen readers can actually navigate |

---

## How to use

### Option A — Clone into your project

```bash
git clone https://github.com/<owner>/SkillsForAstro.git Skills
```

Then point your AI assistant at the folder. For Claude Code, add to your `CLAUDE.md`:

```markdown
When working on this Astro project, consult the skill files in `./Skills/`:
- Start with astro.md for scaffolding and conventions
- Follow architecture.md for rendering mode and structure decisions
- Use deploy.md + cloudflare.md for deployment tasks
```

### Option B — Copy individual skills

Grab only the files you need — every skill is self-contained and cross-links to its dependencies.

### Option C — Reference for a single task

```bash
# Hand Claude a specific skill for one task
@Skills/deploy.md  Help me deploy my Astro SSR site
```

---

## What each skill asks the AI to confirm

Every skill file starts with a "User Preferences" block that forces the AI to ask before assuming:

- **astro.md** — site type, content source, SSR vs SSG, which server to deploy to
- **architecture.md** — rendering mode, monorepo vs isolated, background jobs
- **auth.md** — multi-session, roles, Login Widget vs bot-only
- **deploy.md** — free ports on the server, CI/CD vs manual, staging vs prod
- **cloudflare.md** — domain/zone, server IP, proxied vs DNS-only
- **adsense.md** — site type, EEA/UK traffic, manual vs Auto Ads

This prevents the AI from silently picking defaults that don't match your setup.

---

## Tech stack these skills target

| Layer | Default |
|---|---|
| Framework | Astro 4+ |
| Rendering | SSG by default, SSR when needed (`@astrojs/node`) |
| CSS | Tailwind CSS 4 |
| Content | Content Collections (Markdown/MDX) |
| Database | PostgreSQL 16 + Prisma (SSR projects) |
| Auth | Telegram (no passwords) |
| Deploy | Docker Compose + HestiaCP on Ubuntu |
| DNS | Cloudflare (proxied) |
| Monetization | Google AdSense (manual units, not Auto Ads) |

You can adopt the skills selectively if your stack differs.

---

## This repo is growing

New skill files are added on a rolling basis. Topics on the roadmap include:

- i18n strategies for Astro
- Headless CMS integrations (Sanity, Contentful, Storyblok)
- E-commerce patterns (Shopify / Stripe / Snipcart)
- Testing Astro components and API routes
- Performance auditing and Core Web Vitals tuning
- AI-powered search and RAG over Content Collections
- Multi-tenant Astro SSR
- Edge adapters (Cloudflare Workers, Vercel Edge)

Watch the repo to be notified when new skills land.

---

## Contribute your own skills

This collection grows better with community knowledge. If you have a workflow, integration, or set of conventions that an AI assistant should know about when building Astro sites, **please contribute a skill file**.

### What makes a good skill file

- **One domain per file** — auth, deploy, adsense, not "everything about Astro"
- **Starts with `## When to use`** — tells the AI when to load the skill
- **Includes a `## User Preferences` block** — the questions the AI must ask before assuming defaults
- **Shows concrete code** — real Astro snippets, not pseudocode
- **Cross-links related skills** — so the AI knows what to read next
- **Ends with a checklist** — verifiable, not vibes

### How to add yours

1. Fork the repo
2. Drop your `.md` file at the root next to the others
3. Add a row in the table above
4. Open a PR with a one-paragraph description of what the skill covers

Don't worry about polish — the maintainers will help shape the structure. The goal is to capture hard-won knowledge so the next AI session (and the next developer) doesn't have to rediscover it.

### Skill file template

```markdown
# Skill: <Domain> for Astro

## When to use
<One paragraph: in what situations should the AI load this skill?>

## User Preferences
> Claude: when <doing X>, **always ask**:
> - Question 1?
> - Question 2?

### Default pattern
- **Choice 1**: value — why
- **Choice 2**: value — why

---

## <Section: setup / implementation>

<Code examples, tables, diagrams>

---

## Checklist
- [ ] Step 1
- [ ] Step 2

---

## Environment variables
```env
KEY=value
```

---

## Related Skills
- **[other-skill.md](./other-skill.md)** — short hook
```

---

## License

MIT — use these skills in any project, commercial or otherwise. Attribution appreciated but not required.

---

## Credits

Maintained by the community. Each skill file lists its scope at the top; raise an issue if a skill has drifted out of date with current Astro versions or best practices.
