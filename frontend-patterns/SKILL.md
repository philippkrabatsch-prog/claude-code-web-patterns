# Skill: Frontend Patterns

Wendet bewährte Frontend-Patterns für Vanilla HTML/CSS/JS + Cloudflare Pages an. Erkennt Anti-Patterns und ersetzt sie durch die beste Lösung für den Stack.

## Trigger

Nutze diesen Skill wenn:
- Neue UI-Komponenten gebaut werden
- Bestehender Code auf Patterns geprüft werden soll
- Fragen zu "wie macht man X richtig in Vanilla JS?"

## Stack-spezifische Patterns

### CSS-Patterns

**Layout**
```css
/* ✅ Fluid Typography */
font-size: clamp(1rem, 2.5vw, 1.5rem);

/* ✅ Container mit max-width */
.container { width: min(90%, 1200px); margin-inline: auto; }

/* ✅ Responsive Spacing */
padding: clamp(1rem, 4vw, 3rem);

/* ❌ NIEMALS overflow-x: hidden auf html/body */
/* Verwende stattdessen: */
html { overflow-x: clip; } /* erhält position:sticky */
```

**Positioning**
```css
/* ✅ Sticky Header — immer ID-Selektor */
#site-header { position: fixed; top: 0; }

/* ✅ Glow-Effekt Pattern */
.card { position: relative; } /* PFLICHT vor Glow */
.card::before {
  content: '';
  position: absolute;
  inset: -1px;
  border-radius: inherit;
  background: radial-gradient(circle at var(--glow-x, 50%) var(--glow-y, 50%), color, transparent);
  opacity: 0;
  transition: opacity 0.3s;
}
.card:hover::before { opacity: 1; }
```

**Custom Properties**
```css
/* ✅ Design-Token-System */
:root {
  --color-primary: #10b981;   /* Emerald */
  --color-accent: #06b6d4;    /* Cyan */
  --space-section: clamp(3rem, 6vw, 5rem);
  --radius: 0.75rem;
}
```

### JS-Patterns

**DOM-Manipulation**
```javascript
// ✅ Einmaliges Abfragen + cachen
const nav = document.getElementById('site-header');

// ✅ Event-Delegation statt viele Listener
document.addEventListener('click', (e) => {
  if (e.target.matches('.btn')) handleBtn(e.target);
});

// ❌ NICHT: innerHTML mit User-Content
// ✅ Stattdessen: textContent oder DOM-API
el.textContent = userInput;
```

**Async**
```javascript
// ✅ Immer try/catch bei async/await
async function fetchData(url) {
  try {
    const res = await fetch(url);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return await res.json();
  } catch (err) {
    console.error('Fetch fehlgeschlagen:', err);
    throw err; // weiterwerfen, nicht verschlucken
  }
}
```

**Intersection Observer (Animationen)**
```javascript
// ✅ Standard-Pattern für Scroll-Animationen
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      observer.unobserve(entry.target); // einmalig
    }
  });
}, { threshold: 0.1 });

document.querySelectorAll('[data-animate]').forEach(el => observer.observe(el));
```

**Lucide Icons**
```javascript
// ✅ IMMER am Ende des Scripts aufrufen
lucide.createIcons();
```

### HTML-Patterns

**Semantik**
```html
<!-- ✅ Landmarks für Accessibility -->
<header id="site-header">
<nav aria-label="Hauptnavigation">
<main id="main-content">
<section aria-labelledby="section-heading">
<footer>

<!-- ✅ Bilder immer mit alt -->
<img src="..." alt="Beschreibender Text" loading="lazy">

<!-- ✅ Externe Links -->
<a href="..." target="_blank" rel="noopener noreferrer">
```

**Meta**
```html
<!-- ✅ Pflicht-Meta-Tags -->
<html lang="de">
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="...">
<meta property="og:title" content="...">
```

## Anti-Patterns → Fixes

| Anti-Pattern | Fix |
|-------------|-----|
| `header { position: fixed }` | `#site-header { position: fixed }` |
| `overflow-x: hidden` auf html/body | `overflow-x: clip` |
| `conic-gradient` für Glow | `radial-gradient` + CSS-Variables |
| `innerHTML = userInput` | `textContent = userInput` |
| `document.write()` | DOM-API verwenden |
| `var` | `const` / `let` |
| `.then().catch()` | `async/await` + `try/catch` |
| Viele querySelector in Loop | Einmal cachen außerhalb |

## Ausgabe

Wenn Code analysiert wird:
1. Anti-Patterns identifizieren und markieren
2. Fix mit Begründung zeigen
3. Ggf. refactoriertes Snippet als Vorlage
