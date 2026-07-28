# Implementation Plan — [smoke] v94

## Stack Decision

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Markup | HTML5 | Only markup language needed; no templating required |
| Styles | Inline `<style>` block in `<head>` | Keeps file self-contained per FR-001 and FR-002 |
| Scripting | None (JS-free) | FR-006 forbids JS dependency; nothing dynamic is needed |
| Build tooling | None | The spec prohibits dependencies; the file is the artefact |
| Hosting | Any static host / `file://` | No server-side requirements |

---

## File Structure

```
project-root/
└── index.html        ← The entire product (single file)
```

That's it. No `package.json`, no `node_modules`, no `dist/`, no config files required for the shipped product. A `README.md` may accompany it for human context but is not part of the functional product.

---

## Key Design Decisions

### D-001 — Vertical + horizontal centring via CSS Flexbox
Use `body { display: flex; justify-content: center; align-items: center; min-height: 100vh; margin: 0; }` to centre the greeting without JavaScript or table-based hacks. Flexbox has universal support across all target browsers.

### D-002 — System font stack
Use `font-family: system-ui, -apple-system, sans-serif;` to avoid any external font loading (enforces FR-002) while still looking native and polished on every platform.

### D-003 — Minimal colour palette
- Light background: `#ffffff` or `#f9f9f9`
- Dark text: `#111111` or `#1a1a1a`
- Contrast ratio: ~19:1 (well above WCAG AA 4.5:1 and AAA 7:1)

### D-004 — Responsive via viewport meta + relative units
The `<meta name="viewport" content="width=device-width, initial-scale=1">` tag combined with `font-size` in `rem`/`em` ensures the layout adapts to any screen size without media queries.

### D-005 — Optional dark mode via `@media (prefers-color-scheme: dark)`
A single CSS media query can invert the palette for system dark mode users. This is low effort and high value. Contrast in dark mode: light text `#f0f0f0` on dark background `#111111` ≈ 16:1.

### D-006 — Semantic `<h1>` for the greeting
The greeting is wrapped in `<h1>` per FR-007, making it the primary landmark for screen readers and search engine crawlers.

---

## HTML Skeleton

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>[smoke] v94</title>
  <style>
    /* reset + centring + typography */
  </style>
</head>
<body>
  <main>
    <h1>Hi.</h1>
  </main>
</body>
</html>
```

---

## Validation Checklist (pre-ship)

- [ ] W3C Nu HTML Checker → 0 errors
- [ ] `wc -c index.html` → ≤ 10 240 bytes
- [ ] `grep -i "http" index.html` → 0 matches
- [ ] Open in Chrome / Firefox / Safari with network disabled → renders correctly
- [ ] Open at 320 px width → no horizontal scrollbar
- [ ] Lighthouse Accessibility score → ≥ 90
