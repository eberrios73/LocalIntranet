# gpo-start-page

A self-contained local HTML start page for Windows and Mac endpoints, deployed via Group Policy, Intune, or Jamf. Sets the browser homepage and new-tab page in Chrome and Edge to a single local file with a search bar (Google / Bing / DuckDuckGo toggle) and a quick links grid.

No server. No external dependencies. No telemetry. Works offline.

## Why

Most "company start page" solutions require a web server, a CDN, or a SaaS. That introduces hosting cost, DNS dependencies, and a failure surface for something that should just open instantly when a browser starts. This is a single HTML file pushed to every machine via GPO, Intune, or Jamf. If the network is down, the page still loads.

## Quick start (test locally)

1. Clone the repo
2. Double-click `start.html`
3. The page opens in your default browser

That's it. No build step, no install.

## Features

- Search bar with Google, Bing, and DuckDuckGo toggle
- Engine choice persists per browser profile via `localStorage`
- Quick links grid driven by a single editable `LINKS` array at the top of the inline script
- Time-based greeting
- Clean light theme with blue accent
- Mobile-responsive
- Loads in well under 100ms with zero network requests

## Deploy to your environment

See [deploy/DEPLOYMENT.md](deploy/DEPLOYMENT.md) for the full GPO walkthrough covering Chrome, Edge, and the pilot rollout procedure.

For the short version, see [deploy/gpo-checklist.md](deploy/gpo-checklist.md).

## Customize

Editing the links list is a single-file change. See [docs/customizing-links.md](docs/customizing-links.md).

## Architecture

```
Windows endpoint
└── C:\ProgramData\CompanyStart\start.html    (pushed by GPO Preferences → Files)
        ↑
        ↑ replicated from
        ↑
\\domain.local\NETLOGON\start\start.html      (admin updates here)

GPO Policy
├── Edge: Homepage + Startup URLs + New Tab → file:///C:/ProgramData/CompanyStart/start.html
└── Chrome: Homepage + Startup URLs + New Tab → file:///C:/ProgramData/CompanyStart/start.html
```

Updates are deployed by replacing the file in NETLOGON. Clients pull on next `gpupdate`.

## License

MIT. See [LICENSE](LICENSE).
