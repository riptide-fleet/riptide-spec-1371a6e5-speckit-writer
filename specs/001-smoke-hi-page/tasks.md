# Build Tasks — [smoke] v94

Tasks are ordered by dependency. Each task is independently completable and testable.

---

## T001 — Create `index.html` with valid HTML5 boilerplate

**Depends on:** nothing  
**Deliverable:** `index.html` exists with correct doctype, `<head>`, and `<body>` structure.

**Acceptance:**
- File exists at project root as `index.html`
- Contains `<!DOCTYPE html>`
- Contains `<html lang="en">`
- Contains `<meta charset="UTF-8">`
- Contains `<meta name="viewport" content="width=device-width, initial-scale=1">`
- Contains `<title>[smoke] v94</title>`
- Contains a `<body>` element
- W3C Nu HTML Checker reports 0 errors

---

## T002 — Add greeting content

**Depends on:** T001  
**Deliverable:** The `<body>` contains a `<main>` landmark with an `<h1>` greeting.

**Acceptance:**
- `<body>` contains `<main>`
- `<main>` contains `<h1>` with visible greeting text (includes "hi" case-insensitive or equivalent)
- Element is rendered in the browser and visible without scrolling on a 1024×768 viewport

---

## T003 — Add embedded CSS for layout and typography

**Depends on:** T001  
**Deliverable:** A `<style>` block in `<head>` that centres and styles the greeting.

**Acceptance:**
- `<style>` block is present inside `<head>`
- Greeting is horizontally and vertically centred in the viewport
- Font is set to system-ui stack (no external font URLs)
- No `<link rel="stylesheet">` tags referencing external files
- No `@import url(...)` rules referencing external sources

---

## T004 — Verify zero external references

**Depends on:** T002, T003  
**Deliverable:** Confirmation that `index.html` has no outbound HTTP(S) references.

**Acceptance:**
- Running `grep -i "http" index.html` returns no matches
- Opening the page with DevTools → Network panel shows 0 requests after initial document load

---

## T005 — Verify responsive layout

**Depends on:** T002, T003  
**Deliverable:** Confirmed rendering at 320 px and 1440 px widths.

**Acceptance:**
- At 320 px viewport width: no horizontal scrollbar, text visible
- At 1440 px viewport width: text is centred, no overflow
- `overflow-x: hidden` is NOT required as a workaround (layout is genuinely non-overflowing)

---

## T006 — Add optional dark mode support

**Depends on:** T003  
**Deliverable:** `@media (prefers-color-scheme: dark)` block in `<style>` that inverts palette.

**Acceptance:**
- Dark mode colours defined inside media query
- Text-to-background contrast in dark mode ≥ 4.5:1
- Light mode appearance is unchanged

---

## T007 — Final file-size and quality check

**Depends on:** T001, T002, T003, T004, T005, T006  
**Deliverable:** Signed-off `index.html` ready for deployment.

**Acceptance:**
- `index.html` file size ≤ 10 KB
- W3C Nu HTML Checker: 0 errors
- Lighthouse (or axe) Accessibility: ≥ 90
- Page title visible in browser tab as "[smoke] v94"
- All SC-001 through SC-007 from `spec.md` confirmed passing
