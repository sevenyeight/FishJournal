# 🎣 Cast Log — Personal Fishing Journal

A mobile-first PWA (Progressive Web App) fishing journal. Log your outings, track catches, and view stats — all stored on your device, works offline.

## Features

- 📋 **Log outings** — date, location, weather, water conditions
- 🪝 **Track tackle** — lure name, color, size
- 🐟 **Record catches** — species, length, weight, kept/released
- ⭐ **Rate sessions** — 1–5 star vibe check
- 📊 **Stats** — catch rate, top species, favorite lures & spots
- 📱 **Install to homescreen** — works like a native app
- ✈️ **Offline support** — no internet required after first load

---

## Deploy to GitHub Pages (free hosting)

### 1. Create a GitHub repo

1. Go to [github.com](https://github.com) → **New repository**
2. Name it `fishing-journal` (or anything you like)
3. Set it to **Public**
4. Click **Create repository**

### 2. Upload the files

**Option A — GitHub website (easiest):**
1. Open your new repo
2. Click **Add file → Upload files**
3. Drag in all these files:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icons/` folder (with both PNG files)
4. Click **Commit changes**

**Option B — Git CLI:**
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/fishing-journal.git
git push -u origin main
```

### 3. Enable GitHub Pages

1. In your repo, go to **Settings → Pages**
2. Under **Source**, select **Deploy from a branch**
3. Choose **main** branch, **/ (root)** folder
4. Click **Save**
5. Wait ~1 minute — your URL will be: `https://YOUR_USERNAME.github.io/fishing-journal/`

---

## Add to iPhone homescreen

1. Open your GitHub Pages URL in **Safari**
2. Tap the **Share** button (box with arrow)
3. Scroll down and tap **Add to Home Screen**
4. Name it **Cast Log** → tap **Add**

Done! It'll appear as a full-screen app with no browser chrome.

## Add to Android homescreen

1. Open your GitHub Pages URL in **Chrome**
2. Tap the **⋮ menu** (three dots)
3. Tap **Add to Home screen**
4. Confirm → **Add**

---

## Data & Privacy

All your data is stored locally on your device using `localStorage`. Nothing is sent to any server. If you clear your browser data, your entries will be deleted — so back them up if needed (export feature coming soon).
