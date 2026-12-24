# TripTab – Trip Expense Ledger (PWA)

Fair trip expense app: advances to organiser, category splits, hard drinks selective split, ledgers, PDF & WhatsApp.

## Quick start – host on GitHub Pages

1. Create a new **public** GitHub repository (e.g. `TripTab`).
2. Upload **all files from this folder** to the **root** of the repo.
3. Repo **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)**
   - Save
4. Open: `https://YOUR_USERNAME.github.io/TripTab/`

## Build a downloadable APK

### Method A – PWABuilder (easiest)

1. Open https://www.pwabuilder.com  
2. Paste your GitHub Pages URL  
3. Start → Package for Stores → **Android** → Download APK  

### Method B – freewebtoapk.com

Paste the same Pages URL and generate APK.

## Contact picker

- Works in **Chrome / Edge** on the **HTTPS** GitHub Pages site (Android).
- Most free APK wrappers use WebView and **block** the Contact Picker API.
- For contacts inside a real native APK, use **Capacitor** (see CAPACITOR.md).

## Files

| File | Role |
|------|------|
| index.html | Full app |
| manifest.json | PWA manifest |
| sw.js | Service worker |
| icon-192.png / icon-512.png | Icons |

Default password is set on first launch (min 10 chars with letter, number, special).
