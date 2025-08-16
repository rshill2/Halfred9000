# Personal Assistant GPT — iPhone‑first Starter Bundle

This repo gives you three HTTPS endpoints for your custom GPT + iPhone Shortcuts, with safe auth, KV for quick capture/queues, and SQL for structured memory.

```
├─ README.md
├─ package.json
├─ tsconfig.json
├─ vercel.json
├─ .env.example
├─ src/
│  ├─ lib/
│  │  ├─ auth.ts
│  │  ├─ kv.ts
│  │  └─ db.ts
│  └─ types.ts
└─ api/
   ├─ inbox/capture.ts
   ├─ agenda/today.ts
   └─ notify.ts
```

---

## README.md

```md
# Personal Assistant GPT — iPhone‑first Starter Bundle

**Endpoints**
- `POST /inbox/capture` — quick capture of notes/tasks/events
- `GET  /agenda/today`  — today view from Calendar + Tasks
- `POST /notify`        — push actionable notifications via Pushcut or Pushover

**Stack**
- Vercel Serverless Functions (TypeScript)
- KV: Upstash Redis (Vercel KV compatible)
- SQL (optional but recommended): Neon Postgres
- iPhone: Apple Shortcuts + Pushcut

---

## 1) Deploy

1. **Create** a new Vercel project and import this repo.
2. Add **Environment Variables** (Project Settings → Environment Variables):
   - `APP_TOKEN` — long random string (per-device bearer token)
   - `KV_URL`, `KV_TOKEN` — Upstash REST URL/token (or Vercel KV)
   - `PUSHCUT_API_KEY` — (optional) Pushcut API key (Notifications → API)
   - `PUSHOVER_USER_KEY`, `PUSHOVER_APP_TOKEN` — (optional) Pushover
   - `NEON_DATABASE_URL` — (optional) Postgres connection string
   - `GOOGLE_CALENDAR_CREDENTIALS_JSON` — (optional) Base64 of service creds or OAuth tokens (use read‑only)
3. `vercel deploy` (or auto-deploy from Git).

> Tip: Start with KV-only. Add Postgres when you want durable structured memory.

---

## 2) iPhone Shortcuts (2 to make now)

### A) Quick Capture
- **Action 1**: Ask for Input → `Text`
- **Action 2**: `Get Current Date` (optional)
- **Action 3**: `Get Contents of URL`
  - Method: POST
  - URL: `https://<your-vercel-domain>/inbox/capture`
  - Headers: `Authorization: Bearer ${APP_TOKEN}`
  - Request Body (JSON): `{ "text": "${Provided Input}", "tags": ["quick"], "source": "ios-shortcut" }`
- **Action 4**: Show Result or Notify.

### B) Daily Brief
- **Action 1**: `Get Contents of URL` (GET)
  - URL: `https://<your-vercel-domain>/agenda/today`
  - Headers: `Authorization: Bearer ${APP_TOKEN}`
- **Action 2**: `Show Result` (or format into a rich preview with `Quick Look`).

> Later: Add a **Pushcut** action for actionable notifications.

---

## 3) Example cURL

```bash
# Quick capture
curl -X POST https://<domain>/inbox/capture \
  -H "Authorization: Bearer $APP_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"text":"Call vet about boosters","due":"2025-08-20T15:00:00-05:00","tags":["pets"]}'

# Agenda
curl -H "Authorization: Bearer $APP_TOKEN" https://<domain>/agenda/today

# Notify
curl -X POST https://<domain>/notify \
  -H "Authorization: Bearer $APP_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"title":"Leave soon","message":"Traffic is heavy; depart in 10m","actions":[{"label":"Snooze 15m","url":"https://example/snooze?m=15"}]}'
```

---

## 4) Database (optional)

### Neon Postgres schema
```sql
create table if not exists preferences (
  user_id text not null,
  key text not null,
  value jsonb not null,
  updated_at timestamptz default now(),
  primary key (user_id, key)
);

create table if not exists entities (
  id uuid primary key default gen_random_uuid(),
  user_id text not null,
  kind text not null,             -- contact/place/vendor/etc
  title text not null,
  notes text,
  tags text[],
  source_url text,
  data jsonb,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

create table if not exists tasks (
  id uuid primary key default gen_random_uuid(),
  user_id text not null,
  text text not null,
  due timestamptz,
  status text not null default 'open',
  tags text[],
  meta jsonb,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

create table if not exists logs (
  id bigserial primary key,
  ts timestamptz default now(),
  actor text,
  action text,
  payload jsonb
);
```

---

## 5) Security Defaults
- Bearer `APP_TOKEN` required for every endpoint.
- Rate limit via Vercel Edge Config or simple KV counters (not shown).
- Start **read‑only** for external providers. Add write scopes only when truly needed.
- Redact PII before sending text to any LLM.

---

## 6) Extending
- Add `POST /task/new`, `PATCH /task/{id}` for two‑way sync with Apple Reminders (via Shortcuts) or Todoist.
- Add `/mail/search` with Gmail/Microsoft Graph read‑only scopes.
- Add travel‑time hints using Apple Maps Shortcuts or Google Distance Matrix.
```

---

## package.json

```json
{
  "name": "assistant-gpt-starter",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vercel dev",
    "build": "echo 'Vercel builds functions automatically'",
    "lint": "eslint . --ext .ts"
  },
  "dependencies": {
    "@neondatabase/serverless": "^0.9.5",
    "hono": "^4.4.6",
    "isomorphic-fetch": "^3.0.0",
    "zod": "^3.23.8"
  },
  "devDependencies": {
    "@types/node": "^22.0.0",
    "typescript": "^5.4.0",
    "eslint": "^9.0.0"
  }
}
```

---

## vercel.json

```json
{
  "version": 2,
  "functions": {
    "api/**/*.ts": {
      "runtime": "nodejs20.x"
    }
  },
  "routes": [
    { "src": "/", "dest": "/api/agenda/today" },
    { "src": "/inbox/capture", "dest": "/api/inbox/capture" },
    { "src": "/agenda/today", "dest": "/api/agenda/today" },
    { "src": "/notify", "dest": "/api/notify" }
  ]
}
```

---

## tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "outDir": "dist",
    "types": ["node"]
  },
  "include": ["api", "src"]
}
```

---

## .env.example

```bash
# Auth
APP_TOKEN=replace-with-long-random

# KV (Upstash / Vercel KV)
KV_URL=https://us1-upstash-url
KV_TOKEN=upstash-rest-token

# Optional push providers
PUSHCUT_API_KEY=
PUSHOVER_USER_KEY=
PUSHOVER_APP_TOKEN=

# Optional Neon Postgres
NEON_DATABASE_URL=postgres://user:pass@host/db

# Optional calendar integration (read-only)
GOOGLE_CALENDAR_CREDENTIALS_JSON=base64-encoded-json
```

---

## src/types.ts

```ts
export type CaptureBody = {
  text: string;
  due?: string; // ISO
  tags?: string[];
  source?: string; // e.g., "ios-shortcut", "gpt"
};

export type NotifyBody = {
  title: string;
  message: string;
  url?: string; // deep link
  actions?: { label: string; url: string }[];
};
```

---

## src/lib/auth.ts

```ts
export function requireAuth(req: Request) {
  const token = req.headers.get('authorization')?.replace(/^Bearer\s+/i, '');
  if (!token || token !== process.env.APP_TOKEN) {
    return new Response(JSON.stringify({ ok: false, error: 'Unauthorized' }), {
      status: 401,
      headers: { 'content-type': 'application/json' }
    });
  }
  return null; // ok
}
```

---

## src/lib/kv.ts

```ts
// Minimal Upstash/Vercel KV REST client
const KV_URL = process.env.KV_URL!;
const KV_TOKEN = process.env.KV_TOKEN!;

async function kvFetch(path: string, init?: RequestInit) {
  const res = await fetch(`${KV_URL}${path}`, {
    ...init,
    headers: {
      authorization: `Bearer ${KV_TOKEN}`,
      'content-type': 'application/json',
      ...(init?.headers || {})
    }
  });
  if (!res.ok) throw new Error(`KV ${res.status}`);
  return res.json();
}

export async function kvLPush(key: string, value: unknown) {
  return kvFetch(`/lpush/${encodeURIComponent(key)}`, {
    method: 'POST',
    body: JSON.stringify({ value })
  });
}

export async function kvLRange(key: string, start = 0, end = -1) {
  return kvFetch(`/lrange/${encodeURIComponent(key)}/${start}/${end}`);
}

export async function kvSetJSON(key: string, value: unknown, ttlSec?: number) {
  return kvFetch(`/set/${encodeURIComponent(key)}`, {
    method: 'POST',
    body: JSON.stringify({ value, ttl: ttlSec })
  });
}

export async function kvGetJSON<T=unknown>(key: string): Promise<T | null> {
  const r = await kvFetch(`/get/${encodeURIComponent(key)}`);
  return (r && typeof r.result !== 'undefined') ? r.result as T : null;
}
```

---

## src/lib/db.ts

```ts
import { neon } from '@neondatabase/serverless';

export const sql = process.env.NEON_DATABASE_URL
  ? neon(process.env.NEON_DATABASE_URL)
  : null;

export async function insertTask(userId: string, text: string, due?: string, tags?: string[]) {
  if (!sql) return null;
  const r = await sql`insert into tasks (user_id, text, due, tags) values (${userId}, ${text}, ${due ?? null}, ${tags ?? null}) returning id`;
  return r[0]?.id ?? null;
}

export async function selectTodayAgenda(userId: string) {
  if (!sql) return { tasks: [] };
  const r = await sql`select id, text, due, status from tasks where user_id = ${userId} and (due::date = now()::date or status = 'open') order by coalesce(due, now()) asc`;
  return { tasks: r };
}

export async function audit(action: string, payload: unknown, actor = 'system') {
  if (!sql) return;
  await sql`insert into logs (actor, action, payload) values (${actor}, ${action}, ${payload as any})`;
}
```

---

## api/inbox/capture.ts

```ts
import { Hono } from 'hono';
import { z } from 'zod';
import { requireAuth } from '../../src/lib/auth';
import { kvLPush } from '../../src/lib/kv';
import { insertTask, audit } from '../../src/lib/db';

const app = new Hono();

const Body = z.object({
  text: z.string().min(1).max(2000),
  due: z.string().datetime().optional(),
  tags: z.array(z.string()).max(10).optional(),
  source: z.string().optional()
});

export default async function handler(req: Request) {
  const unauthorized = requireAuth(req);
  if (unauthorized) return unauthorized;

  try {
    const body = Body.parse(await req.json());
    const item = {
      id: `tsk_${Date.now().toString(36)}`,
      ...body,
      created_at: new Date().toISOString()
    };

    // Queue in KV for quick retrieval (acts like your inbox list)
    await kvLPush('inbox', item);

    // Durable insert to SQL if configured
    const sqlId = await insertTask('me', body.text, body.due, body.tags);

    await audit('inbox.capture', item, 'user:me');

    return new Response(JSON.stringify({ ok: true, id: sqlId ?? item.id }), {
      headers: { 'content-type': 'application/json' }
    });
  } catch (e: any) {
    return new Response(JSON.stringify({ ok: false, error: e.message }), {
      status: 400,
      headers: { 'content-type': 'application/json' }
    });
  }
}
```

---

## api/agenda/today.ts

```ts
import { requireAuth } from '../../src/lib/auth';
import { kvLRange } from '../../src/lib/kv';
import { selectTodayAgenda } from '../../src/lib/db';

export default async function handler(req: Request) {
  const unauthorized = requireAuth(req);
  if (unauthorized) return unauthorized;

  // KV inbox preview (latest 10)
  const kvInbox = await kvLRange('inbox', 0, 9).catch(() => ({ result: [] }));
  const inbox = Array.isArray(kvInbox.result) ? kvInbox.result : [];

  // SQL tasks for today (if configured)
  const agenda = await selectTodayAgenda('me');

  const payload = {
    date: new Date().toISOString().slice(0, 10),
    events: [], // Hook up calendar later (Google/iCloud)
    tasks: agenda.tasks ?? [],
    inbox
  };

  return new Response(JSON.stringify(payload), {
    headers: { 'content-type': 'application/json' }
  });
}
```

---

## api/notify.ts

```ts
import { requireAuth } from '../../src/lib/auth';
import { z } from 'zod';

const Body = z.object({
  title: z.string().min(1).max(120),
  message: z.string().min(1).max(2000),
  url: z.string().url().optional(),
  actions: z.array(z.object({ label: z.string(), url: z.string().url() })).optional()
});

async function pushcutNotify(apiKey: string, body: z.infer<typeof Body>) {
  const res = await fetch('https://api.pushcut.io/v1/notifications', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', 'API-Key': apiKey },
    body: JSON.stringify({
      title: body.title,
      text: body.message,
      actions: body.actions?.map(a => ({ title: a.label, url: a.url })),
      // You can configure a default notification name in Pushcut app, or send raw
    })
  });
  if (!res.ok) throw new Error(`Pushcut ${res.status}`);
}

async function pushoverNotify(userKey: string, appToken: string, body: z.infer<typeof Body>) {
  const form = new URLSearchParams();
  form.set('token', appToken);
  form.set('user', userKey);
  form.set('title', body.title);
  form.set('message', body.message);
  if (body.url) form.set('url', body.url);
  const res = await fetch('https://api.pushover.net/1/messages.json', {
    method: 'POST',
    body: form
  });
  if (!res.ok) throw new Error(`Pushover ${res.status}`);
}

export default async function handler(req: Request) {
  const unauthorized = requireAuth(req);
  if (unauthorized) return unauthorized;

  try {
    const body = Body.parse(await req.json());

    const pushes: Promise<unknown>[] = [];
    if (process.env.PUSHCUT_API_KEY) pushes.push(pushcutNotify(process.env.PUSHCUT_API_KEY, body));
    if (process.env.PUSHOVER_USER_KEY && process.env.PUSHOVER_APP_TOKEN) {
      pushes.push(pushoverNotify(process.env.PUSHOVER_USER_KEY, process.env.PUSHOVER_APP_TOKEN, body));
    }

    if (pushes.length === 0) {
      return new Response(JSON.stringify({ ok: false, error: 'No push provider configured' }), { status: 400, headers: { 'content-type': 'application/json' } });
    }

    await Promise.all(pushes);
    return new Response(JSON.stringify({ ok: true }), { headers: { 'content-type': 'application/json' } });
  } catch (e: any) {
    return new Response(JSON.stringify({ ok: false, error: e.message }), { status: 400, headers: { 'content-type': 'application/json' } });
  }
}
