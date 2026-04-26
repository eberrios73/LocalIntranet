# Deployment Guide

This guide walks through deploying `start.html` to Windows endpoints via Group Policy and configuring Chrome and Edge to use it as the homepage and new-tab page.

For Mac endpoints or modern cloud-managed environments, consider Intune (Windows/Mac) or Jamf (Mac) for file distribution and browser policy configuration instead of traditional GPO.

## Prerequisites

- Active Directory domain with a working Group Policy infrastructure
- ADMX templates loaded in your Central Store for both Microsoft Edge and Google Chrome
  - Edge: download from Microsoft's "Microsoft Edge for Business" page
  - Chrome: download from the "Chrome Browser Cloud Management" / "Chrome Enterprise Bundle" page

- Active Directory domain with a working Group Policy infrastructure
- ADMX templates loaded in your Central Store for both Microsoft Edge and Google Chrome
  - Edge: download from Microsoft's "Microsoft Edge for Business" page
  - Chrome: download from the "Chrome Browser Cloud Management" / "Chrome Enterprise Bundle" page
- Permission to edit GPOs and write to NETLOGON

## Step 1: Stage the file in NETLOGON

NETLOGON replicates automatically across all domain controllers, so it's the simplest distribution point.

1. Copy `start.html` to `\\<your-domain>\NETLOGON\start\start.html`
2. Verify the file is readable from a domain-joined client

## Step 2: Push the file to endpoints

This GPO copies the file from NETLOGON to a fixed local path on every machine.

1. Open Group Policy Management
2. Create a new GPO, name it something like `Browser - Start Page File Deploy`
3. Edit the GPO and navigate to:
   `Computer Configuration → Preferences → Windows Settings → Files`
4. Right-click → New → File
5. Configure:
   - **Action:** Replace (so future updates overwrite)
   - **Source file(s):** `\\<your-domain>\NETLOGON\start\start.html`
   - **Destination File:** `C:\ProgramData\CompanyStart\start.html`
6. On the Common tab, leave defaults
7. Link the GPO to the OU containing your target machines

The folder `C:\ProgramData\CompanyStart\` will be created automatically when the file is copied. ProgramData is machine-scoped, world-readable, and survives user profile resets.

## Step 3: Configure Microsoft Edge

Edit the same GPO (or a separate browser-policy GPO) and navigate to:

`Computer Configuration → Policies → Administrative Templates → Microsoft Edge → Startup, home page and new tab page`

Configure these settings:

| Setting | State | Value |
|---|---|---|
| Configure the home page URL | Enabled | `file:///C:/ProgramData/CompanyStart/start.html` |
| Show Home button on the toolbar | Enabled | (no value) |
| Configure the home button URL | Enabled | `file:///C:/ProgramData/CompanyStart/start.html` |
| Action to take on startup | Enabled | "Open a list of URLs" |
| Sites to open when the browser starts | Enabled | `file:///C:/ProgramData/CompanyStart/start.html` |
| Configure the new tab page URL | Enabled | `file:///C:/ProgramData/CompanyStart/start.html` |

Edge handles `file://` URLs as new-tab and startup pages without complaint.

## Step 4: Configure Google Chrome

Navigate to:

`Computer Configuration → Policies → Administrative Templates → Google → Google Chrome → Startup, Home page and New Tab page`

Configure these settings:

| Setting | State | Value |
|---|---|---|
| Configure the home page URL | Enabled | `file:///C:/ProgramData/CompanyStart/start.html` |
| Use New Tab Page as homepage | Disabled | (forces home URL to be used) |
| Show Home button on toolbar | Enabled | (no value) |
| Action on startup | Enabled | "Open a list of URLs" |
| URLs to open on startup | Enabled | `file:///C:/ProgramData/CompanyStart/start.html` |
| Configure the New Tab page URL | Enabled | `file:///C:/ProgramData/CompanyStart/start.html` |

### Chrome `file://` quirk

Recent Chrome versions can refuse `file://` as a new-tab override in some configurations. If you observe this in your pilot:

**Option A:** Whitelist the path. Under `Google Chrome → URLAllowlist`, add `file:///C:/ProgramData/CompanyStart/start.html`.

**Option B:** Leave the new-tab page as `chrome://newtab` (the default) and rely only on the homepage and startup URL settings. Users hit the start page when Chrome opens and when they click the home button, but new tabs show Chrome's default page.

Test Option A first. If `file://` works in your environment, use it.

## Step 5: Pilot test

1. Link the GPO to a pilot OU containing two or three test machines
2. On a test machine, run `gpupdate /force` then reboot
3. Verify:
   - The file exists at `C:\ProgramData\CompanyStart\start.html`
   - Opening Chrome shows the start page
   - Opening Edge shows the start page
   - Clicking the home button works in both
   - Opening a new tab shows the start page (or Chrome's default if you went with Option B above)
   - The search engine toggle works and persists across reloads
   - All quick links open correctly

## Step 6: Roll out

Once the pilot OU passes, link the GPO to broader OUs in stages. There is no breaking change to existing user behavior beyond the new homepage and new-tab page, so rollout risk is low.

## Updating the page

To deploy an updated version:

1. Replace `\\<your-domain>\NETLOGON\start\start.html` with the new version
2. Wait for AD replication (usually a few minutes)
3. Clients pull the new file on next `gpupdate` cycle (90 minutes by default), or immediately on `gpupdate /force` and a browser refresh

The deploy path `C:\ProgramData\CompanyStart\start.html` should not change after initial rollout. The `localStorage` engine preference is scoped to the file's URL, so changing the path resets every user's engine choice.

## Rollback

If you need to revert:

1. Disable the GPO link or set the homepage and new-tab settings back to "Not configured"
2. Optionally remove the file from endpoints by changing the Files Preference action to "Delete"

Removing the GPO does not retroactively undo settings already applied. Setting the policies back to "Not configured" returns control of the homepage and new-tab page to the user (or to Chrome/Edge defaults).
