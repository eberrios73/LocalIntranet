# Customizing Quick Links

The quick links grid is driven by a single array near the top of the inline script in `start.html`. Anyone comfortable opening a text editor can edit it.

## Find the array

Open `start.html` in any text editor. Search for:

```
EDIT THIS LIST TO CUSTOMIZE LINKS
```

Below that comment you'll see:

```javascript
const LINKS = [
  { name: "VPN Authenticator", desc: "Sign in before opening NetExtender", url: "http://vpnauthenticator.wgitsolutions.com/" },
  { name: "Webmail",           desc: "Outlook on the web",                  url: "https://outlook.office.com/" },
  { name: "Microsoft 365",     desc: "Office apps and files",                url: "https://www.office.com/" },
  { name: "Helpdesk",          desc: "Submit a support ticket",              url: "#" },
  { name: "Company Intranet",  desc: "News and resources",                   url: "#" },
  { name: "Password Reset",    desc: "Change your account password",         url: "#" },
];
```

## Edit format

Each entry is an object with three string properties:

- `name`: Bold title shown on the card
- `desc`: Small grey description below the name
- `url`: Where the card links to

Add, remove, or reorder entries freely. The grid lays out two columns on desktop, one column on mobile.

## Add a link

Append a new line before the closing `];`:

```javascript
{ name: "Time Off Portal", desc: "Request PTO and check balance", url: "https://hr.example.com/timeoff" },
```

Make sure each entry ends with a comma except optionally the last one.

## Remove a link

Delete the entire line.

## Watch out for

- Use straight quotes `"`, not curly quotes `"` `"` (some editors auto-replace)
- Each `url` must be a valid URL or `#` for placeholder
- Don't break the surrounding `const LINKS = [ ... ];` syntax

## Push the update

Once you've edited the file:

1. Replace `\\<domain>\NETLOGON\start\start.html` with the new version
2. Wait for AD replication
3. Users see the update on next browser open after `gpupdate` cycle (or force it)

## Test before deploying

Always double-click your edited `start.html` locally before pushing to NETLOGON. If the page renders and all links work, you're good. If the page is broken, you probably have a syntax error in the array (missing comma, unmatched quote, etc).
