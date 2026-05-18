# SpendWise PWA — Setup Guide

## Files
- `index.html`   — The full app
- `manifest.json` — PWA metadata (name, icon, theme)
- `sw.js`         — Service worker (offline support)
- `icon.svg`      — App icon (used on home screen and browser tab)
- `README.md`     — This file

## How to deploy (free, 5 minutes)

### Option A — Netlify Drop (easiest, no account needed)
1. Go to https://app.netlify.com/drop
2. Drag the entire `expense_tracker_pwa` folder onto the page
3. Netlify gives you a live HTTPS URL instantly
4. Open that URL on your phone → install to home screen

### Option B — GitHub Pages
1. Push the folder contents to a GitHub repo
2. Go to repo Settings → Pages → set source to `main` / root
3. Your app lives at `https://<username>.github.io/<repo>`

### Option C — Local network (iPhone/Android on same Wi-Fi)
```bash
# In the expense_tracker_pwa folder:
python3 -m http.server 8080
```
Then open `http://<your-computer-IP>:8080` on your phone.
Note: Service worker requires HTTPS, so offline mode won't work this way.

---

## Add to Home Screen

### iPhone (Safari)
1. Open the app URL in **Safari**
2. Tap the **Share** button (box with arrow)
3. Scroll down → **Add to Home Screen**
4. Tap **Add** — the SpendWise icon appears on your home screen

### Android (Chrome)
1. Open the app URL in **Chrome**
2. Tap the **⋮** menu → **Add to Home Screen** (or install banner appears)
3. Tap **Add** — app icon appears like a native app

---

## Features
- 📊 Dashboard — monthly spend vs budget per category
- 🎯 Budgets — set monthly limits, see annual totals
- 📅 Year View — 12-month breakdown per category + annual summary table
- 🏠 9 categories: Home, Food, Utilities, Pragyaan, Healthcare, Travel, Transportation, Personal, Investment
- ₹ Indian Rupee currency with en-IN number formatting
- 📧 Email alerts via EmailJS when a category exceeds its budget
- 💾 Data saved to device (localStorage) — persists across sessions
- 📵 Works offline after first load (service worker caches the app)
- 🖥 Full-screen, no browser chrome when installed to home screen
- Safe area support for iPhone notch / Dynamic Island

## Icon
The app uses `icon.svg` — a scalable vector icon that works at all sizes.
It shows automatically as the browser tab favicon and the home screen icon.
To replace it, swap out `icon.svg` with your own SVG file of the same name.
