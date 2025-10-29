
# Accessible Parking Map — GitHub Pages

This repository hosts a static site (Leaflet + Google Form) that shows accessible parking spots from a Google Sheet via Apps Script.

## Live URL (after enabling Pages)
`https://<your-username>.github.io/<your-repo>/`

## Files
- `index.html` — the site
- `.nojekyll` — prevents GitHub Pages from running Jekyll

## Edit your configuration
Open `index.html` and confirm these values near the top of the script:

```js
const GOOGLE_FORM_URL = "https://forms.gle/xxwUjrgSSnnN5Cxh8";
const SPOTS_JSON_URL  = "https://script.google.com/macros/s/AKfycbww-3P1gg5RYMMWQE7z25W_EcPCBvr6AoAEfXn86OJfcCF2bVfR9HtZU8EXt3al_y16yg/exec";
```

- The Apps Script URL above must be set to **Anyone** access and should return JSON when opened in a browser.
- In your linked Google Sheet, only rows with `status = approved` will appear on the map.

## Quick deploy (web UI)
1. Create a new public repository on GitHub.
2. Drag-and-drop `index.html` and `.nojekyll` into the repo.
3. Go to **Settings → Pages**.
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` (or `master`) → `/ (root)` → **Save**
4. Wait for the green check; your site URL appears on the Pages screen.

## Quick deploy (git CLI)
```bash
git init accessible-parking
cd accessible-parking
# copy these two files into this folder:
#  - index.html
#  - .nojekyll
git add .
git commit -m "Initial commit"
gh repo create your-username/accessible-parking --public --source=. --remote=origin --push
# or manually:
# git remote add origin https://github.com/your-username/accessible-parking.git
# git push -u origin main
```

Then enable **Settings → Pages** as above.

## Troubleshooting
- If the map shows but no pins: open your Apps Script URL in a browser — it must show JSON (not a login page). 
- If nothing shows locally but works on GitHub Pages: some networks block CDNs; Pages over HTTPS usually resolves it.
- If the "Open Google Form" button doesn't work, verify the URL is correct and publicly accessible.

## Optional
- Add a `CNAME` file if you want a custom domain.
- Turn on repository **Actions** (CI) to auto-deploy on push.
