# GPO Deployment Checklist

Quick reference for the admin running the rollout. See [DEPLOYMENT.md](DEPLOYMENT.md) for full context.

## Pre-flight

- [ ] Edge ADMX templates loaded in Central Store
- [ ] Chrome ADMX templates loaded in Central Store
- [ ] Pilot OU identified with 2-3 test machines

## File staging

- [ ] Copy `start.html` to `\\<domain>\NETLOGON\start\start.html`
- [ ] Verify file is readable from a domain-joined client

## GPO: File deployment

- [ ] Create GPO `Browser - Start Page File Deploy`
- [ ] `Computer Configuration → Preferences → Windows Settings → Files`
- [ ] New File: Action=Replace, Source=NETLOGON path, Dest=`C:\ProgramData\CompanyStart\start.html`
- [ ] Link to pilot OU only (initially)

## GPO: Edge policy

Path: `Computer Configuration → Policies → Administrative Templates → Microsoft Edge → Startup, home page and new tab page`

- [ ] Configure the home page URL → `file:///C:/ProgramData/CompanyStart/start.html`
- [ ] Show Home button on the toolbar → Enabled
- [ ] Configure the home button URL → same file URL
- [ ] Action to take on startup → Open a list of URLs
- [ ] Sites to open when the browser starts → same file URL
- [ ] Configure the new tab page URL → same file URL

## GPO: Chrome policy

Path: `Computer Configuration → Policies → Administrative Templates → Google → Google Chrome → Startup, Home page and New Tab page`

- [ ] Configure the home page URL → same file URL
- [ ] Use New Tab Page as homepage → Disabled
- [ ] Show Home button on toolbar → Enabled
- [ ] Action on startup → Open a list of URLs
- [ ] URLs to open on startup → same file URL
- [ ] Configure the New Tab page URL → same file URL
- [ ] If new-tab override fails: add path to URLAllowlist OR leave new-tab default

## Pilot validation

- [ ] `gpupdate /force` on test machine, reboot
- [ ] File exists at `C:\ProgramData\CompanyStart\start.html`
- [ ] Chrome opens to start page
- [ ] Edge opens to start page
- [ ] Home button works in both
- [ ] New tab shows start page (or default if Option B)
- [ ] Search submits to selected engine
- [ ] Engine toggle persists across reload
- [ ] All quick links open correctly
- [ ] No console errors in DevTools

## Rollout

- [ ] Link GPO to next OU group
- [ ] Monitor for one business day
- [ ] Continue staged expansion until all target OUs covered

## Updates

- [ ] Replace file in NETLOGON
- [ ] Communicate to users (or wait for natural `gpupdate` cycle)
