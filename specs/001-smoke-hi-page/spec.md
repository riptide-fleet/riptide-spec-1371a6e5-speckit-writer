# Spec: [smoke] v94 — A Tiny "Hi" Page

**Version:** 1.0  
**Status:** Approved  
**Slug:** `smoke-hi-page`

---

## Overview

[smoke] v94 is a single static HTML file that greets the visitor. It has no runtime dependencies, no build pipeline, and no external network requests. The entire product ships as one file: `index.html`.

---

## User Stories

### US-001 — Visitor sees a greeting
> **As a** visitor opening the page,  
> **I want to** see a friendly greeting immediately,  
> **so that** I know the page loaded correctly and feel welcomed.

**Acceptance Scenarios:**

| # | Given | When | Then |
|---|-------|------|------|
| AC-001-1 | The visitor opens `index.html` in any modern browser | The page finishes loading | A visible greeting (e.g. "Hi") is displayed on screen |
| AC-001-2 | The visitor opens `index.html` with no internet connection | The page finishes loading | The greeting is still fully visible (no broken assets, no missing fonts) |
| AC-001-3 | The visitor opens `index.html` on a mobile device | The page finishes loading | The greeting renders legibly without horizontal scrolling |

---

### US-002 — Visitor can identify the product
> **As a** visitor,  
> **I want to** see a page title in the browser tab,  
> **so that** I can identify the page when I have multiple tabs open.

**Acceptance Scenarios:**

| # | Given | When | Then |
|---|-------|------|------|
| AC-002-1 | The visitor opens `index.html` | The browser renders the tab | The tab title reads "[smoke] v94" or similar identifiable text |

---

### US-003 — Visitor receives a clean, readable experience
> **As a** visitor,  
> **I want to** see the greeting in a clean, readable layout,  
> **so that** the page feels intentional and not broken.

**Acceptance Scenarios:**

| # | Given | When | Then |
|---|-------|------|------|
| AC-003-1 | The visitor opens the page | The page renders | Text is centered on the page both horizontally and vertically |
| AC-003-2 | The visitor opens the page | The page renders | The page uses a readable font size (≥ 16px effective) |
| AC-003-3 | The visitor opens the page | The page renders | There is sufficient contrast between text and background (WCAG AA minimum: ratio ≥ 4.5:1) |

---

## Functional Requirements

### FR-001 — Single-file delivery
The entire product MUST be delivered as a single `index.html` file. No separate `.css`, `.js`, or image files are permitted.

### FR-002 — No external dependencies at runtime
The file MUST NOT reference any external URLs (CDN fonts, analytics scripts, favicon URLs, etc.). All styles must be inline or in an embedded `<style>` block.

### FR-003 — Greeting text present
The rendered page MUST contain a human-readable greeting. The greeting MUST include the word "hi" (case-insensitive) or an equivalent friendly salutation visible in the page body.

### FR-004 — Valid HTML5 document structure
The file MUST be a valid HTML5 document with `<!DOCTYPE html>`, a `<head>` containing a `<title>`, a `<meta charset>`, and a `<meta name="viewport">`, and a `<body>` containing the greeting content.

### FR-005 — Responsive layout
The page MUST be readable on viewports from 320 px wide (small mobile) to 2560 px wide (large desktop) without horizontal overflow.

### FR-006 — No JavaScript required
The page MUST render its full greeting content with JavaScript disabled. JavaScript MAY be included for progressive enhancement only, and its absence MUST NOT break FR-003.

### FR-007 — Accessible markup
The primary greeting element MUST be a semantic heading (`<h1>`) so screen readers announce it as the page's main heading.

---

## Success Criteria

| ID | Criterion | Measurement |
|----|-----------|-------------|
| SC-001 | Page loads with no network errors | Browser DevTools Network tab shows 0 failed requests when opened from a local file path |
| SC-002 | Greeting is visible above the fold | Greeting text is within the initial viewport on a 1024×768 screen without scrolling |
| SC-003 | File size is minimal | `index.html` is ≤ 10 KB |
| SC-004 | No external references | `grep -i "http" index.html` returns zero matches (or only safe commented references) |
| SC-005 | Valid HTML5 | W3C Nu HTML Checker reports zero errors |
| SC-006 | Contrast ratio passes WCAG AA | Text-to-background contrast ratio ≥ 4.5:1 verified by a contrast checker |
| SC-007 | Renders offline | Page displays correctly with network disabled in DevTools |

---

## Edge Cases

| ID | Scenario | Expected Behaviour |
|----|----------|--------------------|
| EC-001 | Browser has JavaScript disabled | Greeting is still displayed; nothing is broken or missing |
| EC-002 | Viewport width is 320 px | Text wraps gracefully; no horizontal scrollbar appears |
| EC-003 | User has system dark mode enabled | If a `prefers-color-scheme: dark` media query is implemented, contrast still passes WCAG AA; if not implemented, the default light theme remains acceptable |
| EC-004 | User increases browser font size to 200% | Text remains on screen and legible without layout breakage |
| EC-005 | File is opened via `file://` protocol | Page renders identically to being served over HTTP |
| EC-006 | Browser tab is duplicated or bookmarked | The `<title>` ensures the bookmark/tab label is meaningful |

---

## Assumptions

1. "Modern browser" means any evergreen browser (Chrome, Firefox, Safari, Edge) released in the last 3 years.
2. The greeting content is intentionally minimal — no images, icons, or animations are required, though subtle CSS styling is acceptable.
3. Deployment is to any static host (GitHub Pages, Netlify, S3, or even direct file sharing) — no server-side logic is needed or implied.
4. Internationalisation is out of scope; English is the only required language for v94.
5. Analytics, tracking, or any form of user data collection is explicitly out of scope and would violate FR-002.
