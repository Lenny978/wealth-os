# MØNΞTRΛ (web edition)

**Current version:** `v2.8.1` (build `332d0f83b168`)

A private personal wealth manager for a mobile-money agent and small business owner (Zambian kwacha, K). It runs entirely in the browser: no server, no build step, works offline, and installs on a phone like an app.

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | Lets the phone install it as an app |
| `sw.js` | Makes it work offline and update itself |
| `1798864198404.png` | Original transparent app-mark artwork |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | App icons |
| `CHANGELOG.md` | Version history |

Upload **all** of these files to the same folder of the repository.

## Put it online (GitHub Pages)
1. Create a repository and upload the files above.
2. **Settings → Pages → Build and deployment**: source **Deploy from a branch**, branch **main**, folder **/ (root)**, then Save.
3. After a minute your app is at `https://<your-username>.github.io/<repository-name>/`.

## Install it on your phone
- **Android (Chrome or Samsung Internet):** open the link, then menu → **Add to Home screen** or **Install app**.
- **iPhone (Safari):** open the link, tap Share → **Add to Home Screen**.

After the first load it opens instantly and works with no internet.

## Your data and backups
- Your records are stored only in your browser (key `mmgr-v3`). Nothing is uploaded anywhere.
- Clearing browser data, or losing the phone, erases them. In **Settings → Backup & restore** tap **Download backup** regularly and keep the file safe (Google Drive, WhatsApp to yourself).
- **Restore from file** adds any missing entries and never creates duplicates. The app reminds you when your last backup is more than two weeks old.
- Records on the website and records in the Claude copy are separate, because each address has its own storage. Download a backup from one and restore it into the other to move your data.

## Privacy
`index.html` contains personal details (your name and birthday) used for the greeting and the birthday celebration. **Keep the repository private** unless you replace them first (`BDAY` and `NAME` near the top of the script). GitHub Pages on a private repository needs a paid GitHub plan.

## Updating
Upload a new `index.html` (and `sw.js` if provided). The app picks it up the next time you open it online. In **Settings → App** tap **Get the latest version** to force it.

## What is different from the Claude version
Cloud backup and the in-app update check only exist inside Claude. This edition replaces them with file backup and offline updating. Calculations, screens, celebrations and design are identical.

## Quality checks used for each release
- Net worth cross-checked against an independent ledger over simulated months of activity.
- Special-day logic tested on simulated dates.
- Offline use, install files, backup download and restore tested in a real browser.
- Random-tap stress tests in a real browser, checking for script errors and corrupted data.

This is a personal record-keeping tool, not financial advice.
