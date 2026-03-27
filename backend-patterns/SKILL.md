# Skill: Backend Patterns

Bewährte Patterns für Cloudflare Workers (Hono), Node.js APIs und Serverless-Backends. Middleware, Auth, Fehlerbehandlung, Datenbankzugriff — copy-paste-ready für reale Projekte.

## Trigger

Nutze diesen Skill wenn:
- Ein API-Backend mit Cloudflare Workers gebaut wird
- Fragen zu Middleware, Auth oder Fehlerbehandlung entstehen
- Node.js oder Hono-Patterns gesucht werden
- "Wie macht man X im Backend richtig?"

## Cloudflare Workers + Hono (Primär-Stack)

### Basis-Setup
```javascript
// src/index.js
import { Hono } from 'hono';
import { cors } from 'hono/cors';
import { logger } from 'hono/logger';

const app = new Hono();

// Middleware
app.use('*', logger());
app.use('/api/*', cors({
  origin: ['https://deine-domain.com'],
  allowMethods: ['GET', 'POST', 'PUT', 'DELETE'],
}));

// Health Check
app.get('/health', (c) => c.json({ status: 'ok' }));

// Routen
app.route('/api/products', productRoutes);
app.route('/api/orders', orderRoutes);

// 404 Handler
app.notFound((c) => c.json({ error: 'Nicht gefunden' }, 404));

// Error Handler
app.onError((err, c) => {
  console.error(err);
  return c.json({ error: err.message || 'Serverfehler' }, 500);
});

export default app;
```

### Auth-Middleware (JWT)
```javascript
import { jwt } from 'hono/jwt';

// Geschützte Routen
app.use('/api/admin/*', jwt({ secret: (c) => c.env.JWT_SECRET }));

// JWT erstellen (Login)
import { sign } from 'hono/jwt';

async function createToken(userId, env) {
  return sign(
    { sub: userId, exp: Math.floor(Date.now() / 1000) + 60 * 60 * 24 }, // 24h
    env.JWT_SECRET
  );
}
```

### API-Key Auth (einfacher)
```javascript
const apiKeyAuth = async (c, next) => {
  const key = c.req.header('X-API-Key');
  if (key !== c.env.API_KEY) {
    return c.json({ error: 'Ungültiger API-Key' }, 401);
  }
  await next();
};

app.use('/api/*', apiKeyAuth);
```

### D1-Datenbankzugriff
```javascript
// GET: Liste mit Pagination
app.get('/api/products', async (c) => {
  const limit = parseInt(c.req.query('limit') || '20');
  const offset = parseInt(c.req.query('offset') || '0');

  const { results, meta } = await c.env.DB.prepare(
    'SELECT * FROM products WHERE status = ? LIMIT ? OFFSET ?'
  ).bind('active', limit, offset).all();

  const { results: [{ total }] } = await c.env.DB.prepare(
    'SELECT COUNT(*) as total FROM products WHERE status = ?'
  ).bind('active').all();

  return c.json({ data: results, total, limit, offset });
});

// POST: Erstellen mit Validation
app.post('/api/products', async (c) => {
  const body = await c.req.json();

  // Validation
  if (!body.name || !body.price_cents) {
    return c.json({ error: 'name und price_cents sind Pflichtfelder' }, 400);
  }

  const id = crypto.randomUUID();
  await c.env.DB.prepare(
    'INSERT INTO products (id, name, price_cents, status) VALUES (?, ?, ?, ?)'
  ).bind(id, body.name, body.price_cents, 'active').run();

  return c.json({ id, ...body }, 201);
});
```

### Input-Validation (Zod — Workers-kompatibel)
```javascript
import { z } from 'zod';
import { zValidator } from '@hono/zod-validator';

const ProductSchema = z.object({
  name: z.string().min(1).max(200),
  price_cents: z.number().int().positive(),
  description: z.string().optional()
});

app.post('/api/products', zValidator('json', ProductSchema), async (c) => {
  const data = c.req.valid('json'); // Bereits validiert
  // ...
});
```

### Rate Limiting (Cloudflare KV)
```javascript
const rateLimit = (maxRequests = 100, windowSeconds = 60) => {
  return async (c, next) => {
    const ip = c.req.header('CF-Connecting-IP') || 'unknown';
    const key = `rate:${ip}:${Math.floor(Date.now() / 1000 / windowSeconds)}`;

    const count = parseInt(await c.env.KV.get(key) || '0') + 1;
    await c.env.KV.put(key, count.toString(), { expirationTtl: windowSeconds });

    if (count > maxRequests) {
      return c.json({ error: 'Zu viele Anfragen' }, 429);
    }
    await next();
  };
};

app.use('/api/*', rateLimit(60, 60)); // 60 Requests pro Minute
```

### wrangler.toml (Standard-Setup)
```toml
name = "[projekt-name]-api"
main = "src/index.js"
compatibility_date = "2024-01-01"

[[d1_databases]]
binding = "DB"
database_name = "[db-name]"
database_id = "[uuid]"

[[kv_namespaces]]
binding = "KV"
id = "[kv-id]"

[vars]
SITE_URL = "https://[domain]"

# Secrets (via wrangler secret put):
# JWT_SECRET, STRIPE_SECRET_KEY, etc.
```

## Fehlerbehandlung-Pattern

```javascript
// Zentrale Error-Klasse
class AppError extends Error {
  constructor(message, status = 500, code = 'SERVER_ERROR') {
    super(message);
    this.status = status;
    this.code = code;
  }
}

// Nutzung
if (!product) throw new AppError('Produkt nicht gefunden', 404, 'NOT_FOUND');
if (!authorized) throw new AppError('Nicht autorisiert', 401, 'UNAUTHORIZED');

// Globaler Handler fängt alle AppErrors
app.onError((err, c) => {
  if (err instanceof AppError) {
    return c.json({ error: { code: err.code, message: err.message } }, err.status);
  }
  console.error('Unbekannter Fehler:', err);
  return c.json({ error: { code: 'SERVER_ERROR', message: 'Interner Fehler' } }, 500);
});
```

## Anti-Patterns

| Anti-Pattern | Fix |
|-------------|-----|
| `await db.query(userInput)` | Prepared Statements mit `.bind()` |
| Secrets in `wrangler.toml` | `wrangler secret put SECRET_NAME` |
| Alle Fehler als 500 | Status-Codes korrekt setzen (400/401/403/404/409) |
| Keine Pagination | Immer `limit`/`offset` Parameter |
| Preise vom Frontend | Immer aus DB laden |
| CORS `*` in Production | Auf eigene Domain einschränken |
