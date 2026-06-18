# Skill: Deploy — HestiaCP + Ubuntu + Docker (Astro)

## When to use
When deploying a new Astro project to a server. Standardizes the process from an empty VPS to a running app. Covers both static (SSG) and SSR Astro builds.

## User Preferences
> Claude: before starting a deploy, **always ask**:
> - Which ports are free on the server? (defaults 3000, 3001, 5432, 6379, 9000, 9001 may be taken by other projects)
> - Is the stack the same this time (Docker Compose, Nginx via HestiaCP)?
> - Are there any hosting/provider specifics?
> - Is CI/CD needed (GitHub Actions) or deploy via a script?
> - How many environments (prod only / staging + prod)?
> - Is this Astro **static** (SSG, `dist/` served by Nginx) or **SSR** (Node server behind Nginx)?

### Default stack
- **OS**: Ubuntu 22.04 / 24.04 LTS
- **Panel**: HestiaCP (managing domains, SSL, Nginx)
- **Containers**: Docker Compose (only for SSR Astro or extra services like DB, bot)
- **SSL**: Let's Encrypt via HestiaCP
- **Nginx templates**: uploaded by the administrator (custom proxy-templates)

### Ports (re-verify before every deploy!)

> Ports on the server are often taken by previous projects. **Always ask** which are available.

| Service | Default port | Variable | Notes |
|---|---|---|---|
| HestiaCP | 8083 | — | Control panel |
| Astro SSR | 3000 | `ASTRO_PORT` | Node server |
| Static Astro | — | — | Nginx serves `dist/` directly, no port needed |
| PostgreSQL | 5432 | `DB_PORT` | Inside Docker only (not exposed) |
| Redis | 6379 | `REDIS_PORT` | Inside Docker only (not exposed) |
| MinIO API | 9000 | `MINIO_PORT` | S3-compatible API |
| MinIO Console | 9001 | `MINIO_CONSOLE_PORT` | MinIO web UI |
| Telegram Bot | — | — | No port (polling) |

**Rule**: DB ports (5432, 6379) — only `127.0.0.1:<port>` or no host mapping at all. Public ports only through Nginx (HestiaCP).

---

## Astro: static vs SSR — what changes in deploy

| Aspect | Static (SSG) | SSR (Node adapter) |
|---|---|---|
| Build output | `dist/` (HTML/CSS/JS) | `dist/server/entry.mjs` + `dist/client/` |
| Served by | Nginx directly (fast) | Node process behind Nginx proxy |
| Docker | Not required | Recommended (Node process management) |
| Process manager | None | `pm2`, Docker or systemd |
| Health check | HTTP 200 from Nginx | HTTP 200 from Node server |
| Best for | Blogs, landings, docs, marketing | Auth, user dashboards, dynamic content |

---

## Step 1: Server preparation

### 1.1 First login
```bash
ssh root@<IP>
```

### 1.2 System update
```bash
apt update && apt upgrade -y
apt install -y curl wget git ufw
```

### 1.3 Install Docker (for SSR Astro)
```bash
curl -fsSL https://get.docker.com | sh
systemctl enable docker
```

### 1.4 Install HestiaCP
```bash
wget https://raw.githubusercontent.com/hestiacp/hestiacp/release/install/hst-install.sh
bash hst-install.sh \
  --nginx yes \
  --apache no \
  --phpfpm no \
  --multiphp no \
  --vsftpd no \
  --proftpd no \
  --named yes \
  --mysql no \
  --postgresql yes \
  --exim no \
  --dovecot no \
  --sieve no \
  --clamav no \
  --spamassassin no \
  --iptables yes \
  --fail2ban yes \
  --api yes \
  --interactive no \
  --hostname <hostname> \
  --email <email> \
  --password <admin-password> \
  --lang en
```

### 1.5 Firewall
```bash
ufw allow 22
ufw allow 80
ufw allow 443
ufw allow 8083  # HestiaCP panel
ufw enable
```

---

## Step 2: HestiaCP setup

### 2.1 Log in to the panel
```
https://<IP>:8083
```

### 2.2 Create a user
- Create a web user in HestiaCP
- Remember the path: `/home/<user>/web/<domain>/`

### 2.3 Add the domain
- Web → Add Web Domain → `<domain>`
- Enable SSL (Let's Encrypt)
- Enable Proxy Support

### 2.4 Upload Nginx templates
> Templates are **always** uploaded by the administrator.

Standard proxy templates for proxying to Docker containers:
```bash
# As root: copy the custom templates
cp /path/to/templates/*.tpl /usr/local/hestia/data/templates/web/nginx/
cp /path/to/templates/*.stpl /usr/local/hestia/data/templates/web/nginx/
```

For **static Astro**, use the default Nginx template — just point the document root at `dist/`:
```bash
# Path: /home/<user>/web/<domain>/public_html/
# Upload the contents of dist/ here
```

For **SSR Astro**, the template should proxy the domain to `127.0.0.1:<PORT>`.

### 2.5 Apply the template to the domain
- Web → <domain> → Proxy Template → select the custom one
- Specify the container port (for SSR)

---

## Step 3: Deploy a static Astro site (SSG)

The simplest path — Nginx serves the static files, no Node needed.

### 3.1 Local build

```bash
# Locally
npm run build    # produces dist/
```

### 3.2 Upload `dist/` to the server

```bash
# rsync the build output
rsync -avz --delete dist/ <user>@<IP>:/home/<user>/web/<domain>/public_html/
```

Or via a CI/CD pipeline (GitHub Actions):

```yaml
# .github/workflows/deploy.yml
name: Deploy Astro static

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run build
      - name: Upload to server
        uses: easingthemes/ssh-deploy@main
        with:
          SSH_PRIVATE_KEY: ${{ secrets.SSH_KEY }}
          REMOTE_HOST: ${{ secrets.SERVER_IP }}
          REMOTE_USER: ${{ secrets.SERVER_USER }}
          SOURCE: 'dist/'
          TARGET: '/home/${{ secrets.SERVER_USER }}/web/${{ secrets.DOMAIN }}/public_html/'
          ARGS: '-avz --delete'
```

### 3.3 Verify
```bash
curl -I https://<domain>
# HTTP/2 200
```

---

## Step 4: Deploy an SSR Astro site

SSR Astro runs as a Node process — wrap it in Docker for clean management.

### 4.1 Astro config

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

### 4.2 Dockerfile (multi-stage)

```dockerfile
# Dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./
EXPOSE 3000
CMD ["node", "./dist/server/entry.mjs"]
```

### 4.3 docker-compose.yml

```yaml
services:
  astro:
    build: .
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:3000"
    env_file:
      - .env

  # If you need a database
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
      timeout: 3s
      retries: 20

volumes:
  postgres-data:
```

### 4.4 .env

```env
DATABASE_URL=postgresql://user:password@db:5432/astro
TELEGRAM_BOT_TOKEN=...
PUBLIC_SITE_URL=https://app.example.com
```

### 4.5 Launch on the server

```bash
su - <user>
git clone <repo-url> ~/app
cd ~/app
cp .env.example .env
nano .env  # fill variables

docker compose build
docker compose up -d
```

### 4.6 Verify
```bash
docker compose ps                       # all services Up
docker compose logs -f astro            # no errors
curl http://localhost:3000/             # 200
```

---

## Step 5: Update (Redeploy)

### Static site
```bash
# Locally
npm run build
rsync -avz --delete dist/ <user>@<IP>:/home/<user>/web/<domain>/public_html/
```

### SSR site
```bash
cd ~/app
git pull
docker compose build
docker compose up -d
docker compose logs -f --tail=50
```

Or via a deploy script:
```bash
bash deploy.sh
```

---

## Pre-launch checklist

### Static Astro
- [ ] Server updated (`apt upgrade`)
- [ ] HestiaCP installed, accessible at `:8083`
- [ ] User created in HestiaCP
- [ ] Domain added, DNS configured (A record → IP)
- [ ] SSL enabled (Let's Encrypt)
- [ ] `npm run build` succeeds locally
- [ ] `dist/` contents uploaded to `public_html/`
- [ ] `https://<domain>` returns 200
- [ ] Lighthouse Performance > 90

### SSR Astro
- [ ] Server updated (`apt upgrade`)
- [ ] Docker installed and running
- [ ] HestiaCP installed, accessible at `:8083`
- [ ] User created in HestiaCP
- [ ] Domain added, SSL enabled
- [ ] Custom Nginx proxy template uploaded and applied
- [ ] `.env` filled (all keys and tokens)
- [ ] `docker compose up -d` — all containers Up
- [ ] Health check returns 200
- [ ] Logs are clean (`docker compose logs`)

---

## Variables for a new project

Before starting, record:
| Parameter | Value |
|---|---|
| Server IP | `_____` |
| HestiaCP username | `_____` |
| Domain | `_____` |
| Render mode | `static` / `ssr` |
| Astro SSR port | `_____` (default 3000) |
| PostgreSQL port | `_____` (default 5432) |
| Redis port | `_____` (default 6379) |
| MinIO API port | `_____` (default 9000) |
| MinIO Console port | `_____` (default 9001) |
| Project path on server | `_____` |
| Repository | `_____` |
| Additional services | `_____` |

---

## Related Skills

- **[astro.md](./astro.md)** — generating Astro sites
- **[cloudflare.md](./cloudflare.md)** — DNS management via Cloudflare API
- **[architecture.md](./architecture.md)** — stack, monorepo, Docker
- **[auth.md](./auth.md)** — Telegram auth in Astro SSR
