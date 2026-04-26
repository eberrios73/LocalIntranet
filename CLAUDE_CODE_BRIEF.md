# Claude Code Build Brief

Hand this entire file to Claude Code as the initial prompt. It contains the full repo spec, file contents, and acceptance criteria.

---

## Project

**Name:** `gpo-start-page`
**Goal:** A self-contained local HTML start page deployed to Windows and Mac endpoints via Group Policy, Intune, or Jamf. Sets the browser homepage and new-tab page in Chrome and Edge to a local file containing a search bar (Google / Bing / DuckDuckGo toggle) and a quick links grid. No server, no external dependencies, no telemetry.

**Why local:** Eliminates hosting, network round-trips, and DNS dependencies. The page works even if internal infra is offline.

---

## Repo structure to create

```
gpo-start-page/
├── README.md
├── LICENSE
├── .gitignore
├── start.html
├── deploy/
│   ├── DEPLOYMENT.md
│   └── gpo-checklist.md
└── docs/
    ├── customizing-links.md
    └── screenshots/        (placeholder, user adds images)
```

---

## File contents

### `start.html`

Single self-contained HTML file. No external CSS, no external JS, no external fonts. System font stack only. Inline `<style>` and `<script>`. Use the canonical version provided in this repo (do not regenerate from scratch).

Required behavior:
- Search bar with Google / Bing / DuckDuckGo toggle buttons
- Engine choice persists in `localStorage` under key `start.engine`
- Quick links rendered from a `LINKS` array at the top of the script block (so non-developers can edit one place)
- Time-based greeting (morning / afternoon / evening / late)
- Clean light theme, blue accent (`#2563eb`)
- Mobile-responsive (single column under 540px)
- Works correctly when loaded via `file://` protocol

### `README.md`

Project overview, screenshot, quick start (open file in browser to test), link to deployment guide.

### `deploy/DEPLOYMENT.md`

Full GPO deployment walkthrough for Chrome and Edge. Covers:
- Recommended deploy path: `C:\ProgramData\CompanyStart\start.html`
- File push via Group Policy Preferences (Computer Config → Preferences → Windows Settings → Files), source from NETLOGON share
- Edge ADMX policy paths and exact settings
- Chrome ADMX policy paths and exact settings
- The `file://` new-tab quirk in Chrome and the workaround
- Pilot OU testing procedure

### `deploy/gpo-checklist.md`

Numbered checklist version of the deployment guide for the admin actually running the rollout.

### `docs/customizing-links.md`

Explains how to edit the `LINKS` array, the `{ name, desc, url }` shape, and how to push updates (replace file in NETLOGON, clients pull on next gpupdate).

### `LICENSE`

MIT.

### `.gitignore`

Standard plus `.DS_Store`, `Thumbs.db`, editor folders.

---

## Acceptance criteria

1. Opening `start.html` directly in Chrome or Edge (double-click, no server) renders the page with no console errors
2. Engine toggle changes which search URL is used and persists across reloads
3. Searching submits to the correct engine with the query URL-encoded
4. All quick links are clickable and open in the same tab (default anchor behavior)
5. No network requests fire on page load (verify in DevTools Network tab)
6. Page renders correctly at 1920px, 1280px, and 380px widths
7. README has working internal links to all docs

---

## Notes for Claude Code

- Do not add a build step, package.json, or framework. This is intentional. The file must be deployable as-is.
- Do not add analytics, telemetry, or any external script tags.
- Do not change the deploy path in docs without changing it everywhere consistently. `localStorage` on `file://` is path-scoped, so the path is part of the contract.
- Keep the LINKS array structure simple: `{ name, desc, url }`. Sysadmins will edit this by hand.
