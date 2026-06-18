# Skill: Authentication via Telegram Bot (Astro)

## When to use
When building any Astro project that requires user authentication. The preferred and only method is a Telegram Bot.

Works for both:
- **Astro SSG** — auth handled by a separate backend service, Astro fetches the session
- **Astro SSR** (Node adapter) — auth handled directly in Astro API endpoints / middleware

## User Preferences
> Claude: before implementing authentication, **always ask**:
> - Is multi-session needed (multiple devices simultaneously)?
> - Are roles needed (admin / user) or is everyone equal?
> - Will there be a Telegram Login Widget on the site or only via the bot?
> - Is OAuth / additional providers needed this time?
> - Is this an SSG site (need a separate auth backend) or SSR (auth in Astro)?

### Default pattern
- **Single provider**: Telegram
- **Registration**: automatic on first login
- **Two flows**: Login Widget (web) + Bot `/start` (deep link)
- **Sessions**: cookie-based, httpOnly, with token in DB
- **No passwords, no emails**

---

## Architecture

```
┌─────────────┐     ┌──────────────┐     ┌──────────┐
│  Telegram    │────>│  Bot         │────>│ Astro    │
│  User        │     │  (polling)   │     │ API      │
└─────────────┘     └──────┬───────┘     └────┬─────┘
                           │                   │
                    /start command       POST /api/auth/bot-login
                    generates            creates LoginToken
                    deep link            (one-time, 5 min)
                           │                   │
┌─────────────┐     ┌──────┴───────┐     ┌────┴─────┐
│  Browser    │────>│ Login Widget │────>│ Session  │
│  (user)     │     │ (callback)   │     │ Cookie   │
└─────────────┘     └──────────────┘     └──────────┘
                     HMAC-SHA256          httpOnly
                     signature verify     SameSite=Lax
```

---

## Astro SSR vs SSG

### SSR (recommended for auth)
- Use `output: 'server'` with the Node adapter
- Auth endpoints live in `src/pages/api/`
- Middleware in `src/middleware.ts`
- Direct DB access from Astro

### SSG (auth via separate backend)
- Astro is static; auth is handled by a separate Node service (see `architecture.md`)
- The frontend calls the backend API for auth
- Session cookie is shared across subdomain

---

## SSR Configuration

```mjs
// astro.config.mjs
import { defineConfig } from 'astro/config';
import node from '@astrojs/node';

export default defineConfig({
  output: 'server',
  adapter: node({ mode: 'standalone' }),
});
```

---

## Data Models

### User (Prisma)
```prisma
model User {
  id          String   @id @default(cuid())
  telegramId  String   @unique
  username    String?
  firstName   String?
  lastName    String?
  photoUrl    String?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  sessions Session[]
  // ... other relations
}
```

### Session
```prisma
model Session {
  id         String   @id @default(cuid())
  userId     String
  tokenHash  String   @unique
  createdAt  DateTime @default(now())
  expiresAt  DateTime

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)
}
```

### LoginToken (one-time, for bot)
```prisma
model LoginToken {
  id         String    @id @default(cuid())
  tokenHash  String    @unique
  telegramId String
  username   String?
  firstName  String?
  lastName   String?
  photoUrl   String?
  createdAt  DateTime  @default(now())
  expiresAt  DateTime   // 5 minutes
  usedAt     DateTime?
}
```

---

## Flow 1: Telegram Login Widget (web)

### 1.1 Widget on the login page

```astro
---
// src/pages/login.astro
import PageLayout from '../layouts/PageLayout.astro';
const botUsername = import.meta.env.PUBLIC_TELEGRAM_BOT_USERNAME;
---

<PageLayout title="Login">
  <section class="max-w-md mx-auto py-16 px-4 text-center">
    <h1 class="text-3xl font-bold mb-6">Sign in</h1>
    <script src="https://telegram.org/js/telegram-widget.js?22" is:inline></script>
    <tg-auth-widget
      data-telegram-login={botUsername}
      data-size="large"
      data-auth-url="/api/auth/telegram"
      data-request-access="write"
    />
  </section>
</PageLayout>
```

### 1.2 Callback handler

```
GET /api/auth/telegram?id=...&hash=...&first_name=...&username=...
```

```typescript
// src/pages/api/auth/telegram.ts
import type { APIRoute } from 'astro';
import { createHmac } from 'node:crypto';
import { prisma } from '../../../lib/prisma';
import { createSession, setSessionCookie } from '../../../lib/auth';

export const GET: APIRoute = async ({ request, cookies, url }) => {
  const data = Object.fromEntries(new URL(request.url).searchParams);
  const botToken = import.meta.env.TELEGRAM_BOT_TOKEN;

  // 1. Verify HMAC-SHA256 signature
  const secretKey = createHmac('sha256', 'WebAppData').update(botToken).digest();
  const checkString = Object.keys(data)
    .filter((k) => k !== 'hash')
    .sort()
    .map((k) => `${k}=${data[k]}`)
    .join('\n');
  const computed = createHmac('sha256', secretKey)
    .update(checkString)
    .digest('hex');

  if (computed !== data.hash) {
    return new Response('Invalid signature', { status: 401 });
  }

  // 2. upsert user by telegramId
  const user = await prisma.user.upsert({
    where: { telegramId: String(data.id) },
    create: {
      telegramId: String(data.id),
      username: data.username ?? null,
      firstName: data.first_name ?? null,
      lastName: data.last_name ?? null,
      photoUrl: data.photo_url ?? null,
    },
    update: {
      username: data.username ?? null,
      firstName: data.first_name ?? null,
    },
  });

  // 3. create session + httpOnly cookie
  const session = await createSession(user.id);
  setSessionCookie(cookies, session.token);

  // 4. redirect to dashboard
  return Response.redirect(new URL('/dashboard', url.origin), 302);
};
```

---

## Flow 2: Bot /start (deep link)

### 2.1 User sends `/start` to the bot

```
User → Bot: /start
Bot → Astro API: POST /api/auth/bot-login { telegramId, ... }
API → Bot: { loginToken: "llt_..." }
Bot → User: [Button "Open dashboard" → https://app.example.com/login/callback?token=llt_...]
```

### 2.2 Callback handler

```
GET /login/callback?token=llt_...
```

```typescript
// src/pages/login/callback.ts
import type { APIRoute } from 'astro';
import { prisma } from '../../../lib/prisma';
import { createSession, setSessionCookie, hashToken } from '../../../lib/auth';

export const GET: APIRoute = async ({ request, cookies, url }) => {
  const token = new URL(request.url).searchParams.get('token');
  if (!token) return new Response('Missing token', { status: 400 });

  // 1. Find LoginToken by hash
  const loginToken = await prisma.loginToken.findUnique({
    where: { tokenHash: hashToken(token) },
  });

  // 2. Check: not expired, not used
  if (!loginToken) return new Response('Invalid token', { status: 401 });
  if (loginToken.usedAt) return new Response('Token already used', { status: 401 });
  if (loginToken.expiresAt < new Date()) {
    return new Response('Token expired', { status: 401 });
  }

  // 3. upsert user
  const user = await prisma.user.upsert({
    where: { telegramId: loginToken.telegramId },
    create: {
      telegramId: loginToken.telegramId,
      username: loginToken.username,
      firstName: loginToken.firstName,
      lastName: loginToken.lastName,
      photoUrl: loginToken.photoUrl,
    },
    update: { firstName: loginToken.firstName },
  });

  // 4. create session + httpOnly cookie
  const session = await createSession(user.id);
  setSessionCookie(cookies, session.token);

  // 5. mark token as used
  await prisma.loginToken.update({
    where: { id: loginToken.id },
    data: { usedAt: new Date() },
  });

  // 6. redirect to dashboard
  return Response.redirect(new URL('/dashboard', url.origin), 302);
};
```

### 2.3 Bot-login endpoint (generates LoginToken)

```typescript
// src/pages/api/auth/bot-login.ts
import type { APIRoute } from 'astro';
import { prisma } from '../../../lib/prisma';
import { hashToken, generateToken } from '../../../lib/auth';

export const POST: APIRoute = async ({ request }) => {
  const body = await request.json();

  // shared secret: bot token must match
  if (body.token !== import.meta.env.TELEGRAM_BOT_TOKEN) {
    return new Response('Unauthorized', { status: 401 });
  }

  const rawToken = generateToken(); // llt_...
  await prisma.loginToken.create({
    data: {
      tokenHash: hashToken(rawToken),
      telegramId: String(body.telegramId),
      username: body.username,
      firstName: body.firstName,
      lastName: body.lastName,
      photoUrl: body.photoUrl,
      expiresAt: new Date(Date.now() + 5 * 60 * 1000), // 5 min
    },
  });

  return new Response(JSON.stringify({ loginToken: rawToken }), {
    headers: { 'Content-Type': 'application/json' },
  });
};
```

---

## Bot Implementation (Node.js)

```javascript
import TelegramBot from 'node-telegram-bot-api';

const bot = new TelegramBot(BOT_TOKEN, { polling: true });

bot.onText(/\/start/, async (msg) => {
  const chatId = msg.chat.id;

  // Request a login token from the Astro API
  const res = await fetch(`${APP_URL}/api/auth/bot-login`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      token: BOT_TOKEN, // shared secret
      telegramId: String(msg.from.id),
      username: msg.from.username,
      firstName: msg.from.first_name,
    }),
  });
  const { loginToken } = await res.json();

  const loginUrl = `${APP_URL}/login/callback?token=${loginToken}`;

  await bot.sendMessage(chatId, 'Click the button to sign in:', {
    reply_markup: {
      inline_keyboard: [
        [{ text: 'Open dashboard', url: loginUrl }],
      ],
    },
  });
});
```

---

## Session Management (Astro SSR)

### lib/auth.ts

```typescript
// src/lib/auth.ts
import { randomBytes, createHash } from 'node:crypto';
import { prisma } from './prisma';

const SESSION_TTL_DAYS = 30;

export function generateToken() {
  return randomBytes(32).toString('hex');
}

export function hashToken(token: string) {
  return createHash('sha256').update(token).digest('hex');
}

export async function createSession(userId: string) {
  const token = generateToken();
  await prisma.session.create({
    data: {
      userId,
      tokenHash: hashToken(token),
      expiresAt: new Date(Date.now() + SESSION_TTL_DAYS * 24 * 60 * 60 * 1000),
    },
  });
  return { token };
}

export function setSessionCookie(cookies: any, token: string) {
  cookies.set('session', token, {
    httpOnly: true,
    sameSite: 'lax',
    secure: true,
    path: '/',
    maxAge: SESSION_TTL_DAYS * 24 * 60 * 60,
  });
}

export async function getUserFromRequest(request: Request) {
  const token = request.headers
    .get('cookie')
    ?.match(/session=([^;]+)/)?.[1];
  if (!token) return null;

  const session = await prisma.session.findUnique({
    where: { tokenHash: hashToken(token) },
    include: { user: true },
  });

  if (!session) return null;
  if (session.expiresAt < new Date()) return null;

  return session.user;
}
```

### Middleware (protect routes)

```typescript
// src/middleware.ts
import { defineMiddleware } from 'astro:middleware';
import { getUserFromRequest } from './lib/auth';

export const onRequest = defineMiddleware(async (context, next) => {
  // Only protect /dashboard and /api/* (except auth endpoints)
  const { pathname } = context.url;
  const isProtected = pathname.startsWith('/dashboard') ||
    (pathname.startsWith('/api/') && !pathname.startsWith('/api/auth/') && pathname !== '/api/me');

  if (isProtected) {
    const user = await getUserFromRequest(context.request);
    if (!user) {
      return Response.redirect(new URL('/login', context.url.origin), 302);
    }
    context.locals.user = user;
  }

  return next();
});
```

---

## Security

| Rule | Implementation |
|---|---|
| No passwords stored | None — auth via Telegram |
| Tokens are one-time | `LoginToken.usedAt` is set on use |
| Tokens expire | 5 minute TTL |
| httpOnly cookie | JS cannot read the session token |
| SameSite=Lax | CSRF protection |
| Shared secret | Bot token is used as the key between bot and API |
| HMAC verification | Login Widget data is verified cryptographically |

---

## API Endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/login` | Page with Telegram Login Widget |
| `GET` | `/api/auth/telegram` | Login Widget callback |
| `POST` | `/api/auth/bot-login` | Generate LoginToken (for the bot) |
| `GET` | `/login/callback?token=` | Exchange LoginToken for a session |
| `POST` | `/api/auth/logout` | Delete session |
| `GET` | `/api/me` | Check authentication |

---

## Implementation checklist

- [ ] Bot created via @BotFather, `BOT_TOKEN` obtained
- [ ] `BOT_USERNAME` known
- [ ] Prisma models: User, Session, LoginToken
- [ ] Telegram Login Widget on the `/login` page
- [ ] HMAC-SHA256 verification in `/api/auth/telegram`
- [ ] `/api/auth/bot-login` — one-time token generation
- [ ] `/login/callback` — token-for-session exchange + cookie
- [ ] Bot handles `/start` → button with deep link
- [ ] `/api/auth/logout` — session cleanup
- [ ] `/api/me` — current user check
- [ ] API endpoints protected via middleware (`getUserFromRequest`)
- [ ] Docker: bot in a separate container

---

## Environment variables

```env
TELEGRAM_BOT_TOKEN=123456:ABC-DEF...
PUBLIC_TELEGRAM_BOT_USERNAME=myproject_bot
APP_URL=https://app.example.com
DATABASE_URL=postgresql://user:password@localhost:5432/db
```
