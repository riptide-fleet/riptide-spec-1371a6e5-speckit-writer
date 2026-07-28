# [smoke] v94

> A tiny page that says hi. Static, no deps.

---

## What this is

**[smoke] v94** is the simplest possible web product: a single, self-contained `index.html` file that greets the visitor. No frameworks. No build step. No network requests. Open it in a browser and it says hi.

The project exists as a clean baseline — a smoke-test for any deployment pipeline, a hello-world with a bit of care put into accessibility and craft.

---

## Spec

| Document | Purpose |
|----------|---------|
| **[specs/001-smoke-hi-page/spec.md](specs/001-smoke-hi-page/spec.md)** | ← **Start here.** User stories, functional requirements, success criteria, edge cases |
| [specs/001-smoke-hi-page/plan.md](specs/001-smoke-hi-page/plan.md) | Stack decisions, file structure, design rationale |
| [specs/001-smoke-hi-page/tasks.md](specs/001-smoke-hi-page/tasks.md) | Dependency-ordered build tasks (T001–T007) |
| [memory/constitution.md](memory/constitution.md) | Six guiding principles for all decisions |

---

## Wireframe

Open **[wireframe.html](wireframe.html)** in a browser to see annotated mockups of the page screens.

---

## Delivery constraints (from spec)

| Constraint | Value |
|------------|-------|
| File count | 1 (`index.html`) |
| File size | ≤ 10 KB |
| External requests at runtime | 0 |
| JavaScript required | No |
| Build step required | No |
| Browsers supported | All modern evergreen browsers |

---

## Deploying the product

```bash
# Option A — open directly
open index.html

# Option B — serve locally (optional, not required)
npx serve .
# or
python3 -m http.server 8080

# Option C — push to GitHub and enable GitHub Pages
# Point Pages to the root of main branch → done.
```

---

## Project structure

```
.
├── index.html                        ← The product (to be built per tasks.md)
├── wireframe.html                    ← Visual spec / live preview
├── README.md                         ← This file
├── memory/
│   └── constitution.md               ← Project principles
└── specs/
    └── 001-smoke-hi-page/
        ├── spec.md                   ← Full specification (entry point)
        ├── plan.md                   ← Implementation plan
        └── tasks.md                  ← Build tasks
```
