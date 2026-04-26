# LinkedIn Post Drafts

Three angles. Pick whichever lands.

---

## Variant A: The "obvious solution nobody ships" angle

Most "company start page" tools want you to host a server, pay a SaaS, or maintain a Cloudflare Worker. For a page that just needs to load when someone opens a browser tab.

Built a different approach this weekend: a single self-contained HTML file pushed to every workstation via Group Policy, Intune, or Jamf. No server. No DNS dependency. No telemetry. If the network is down, the page still loads.

Search bar with Google/Bing/DuckDuckGo toggle, quick links grid that any sysadmin can edit by hand, time-based greeting. Total payload under 10KB.

Repo with the file, full GPO walkthrough for Chrome and Edge, and a deployment checklist:

[REPO LINK]

If you've ever inherited a "company portal" that's a Sharepoint redirect chain hosted on an aging IIS server, this might save you a Tuesday.

#SysAdmin #GroupPolicy #ITInfrastructure

---

## Variant B: The "scratch your own itch" angle

Sysadmin shower thought: why does every "company homepage" need to be a hosted site?

The actual requirements at most small and mid-size shops:
- Open when the browser launches
- Show a search bar
- Show a few links to common internal tools
- Don't break

That's a static HTML file. So I built one, and packaged it with a full Group Policy deployment guide for Chrome and Edge. Also works with Intune and Jamf for modern environments.

One file. Pushed to `C:\ProgramData\` (or equivalent) via GPO/Intune/Jamf. Homepage and new-tab page set via policy. Updates ship by replacing one file.

Open-sourced the whole thing including the deployment checklist:

[REPO LINK]

#WindowsAdmin #GPO #ITOps

---

## Variant C: The shorter, drier angle

New repo: a local HTML start page deployed to Windows and Mac endpoints via Group Policy, Intune, or Jamf. Replaces hosted "company portal" pages with a single file at `C:\ProgramData\CompanyStart\start.html` (or equivalent).

Includes:
- The HTML file (search bar with engine toggle, quick links grid, mobile-responsive)
- Full GPO deployment guide for Chrome and Edge
- Pilot rollout checklist
- Customization docs for the links list

MIT licensed. No dependencies, no build step.

[REPO LINK]

#SysAdmin #GroupPolicy

---

## Notes

- Replace `[REPO LINK]` with the GitHub URL after you push
- Add a screenshot of the start page when you post (LinkedIn images do real work for engagement)
- If you want to mention HCI or any specific environment, that's a separate decision. Drafts above keep it generic so it reads as a reusable tool, not a war story
