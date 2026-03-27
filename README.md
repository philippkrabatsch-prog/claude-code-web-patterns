# Claude Code Web Patterns

Backend- und Frontend-Pattern-Libraries fuer [Claude Code](https://docs.anthropic.com/en/docs/claude-code) — produktionsreife Code-Patterns ohne Framework-Lock-in.

## Skills

### backend-patterns
Cloudflare Workers + Hono Framework Patterns:
- JWT und API-Key Authentication
- D1 Datenbank mit Pagination
- Zod Request-Validierung
- KV-basiertes Rate-Limiting
- Webhook-Handler mit Signatur-Verifikation

### frontend-patterns
Vanilla HTML/CSS/JS Patterns:
- Responsive Layouts ohne Framework
- Accessible Form-Components
- Scroll-Animationen mit IntersectionObserver
- Dark/Light Theme Toggle
- Performance-optimierte Bild-Ladestrategien

## Installation

```bash
cp -r backend-patterns ~/.claude/skills/
cp -r frontend-patterns ~/.claude/skills/
```

## Lizenz

MIT
