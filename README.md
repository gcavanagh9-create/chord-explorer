# Chord Explorer — PWA

Interactive circle of fifths. Tap chords to hear them, hold for guitar/piano fingerings.

## Add to iPhone Home Screen in 3 steps

### Step 1 — Deploy to GitHub Pages (free, takes ~2 mins)

1. Go to [github.com](https://github.com) and sign in (or create a free account)
2. Click **New repository** → name it `chord-explorer` → set to **Public** → click **Create**
3. Upload all files in this folder:
   - Click **uploading an existing file**
   - Drag the entire `chord-explorer` folder contents in
   - Commit with message `initial`
4. Go to **Settings → Pages → Source** → select `main` branch → click **Save**
5. Your app is live at: `https://YOUR-USERNAME.github.io/chord-explorer`

### Step 2 — Open on iPhone

1. Open **Safari** on your iPhone (must be Safari, not Chrome)
2. Go to `https://YOUR-USERNAME.github.io/chord-explorer`
3. Wait for it to fully load

### Step 3 — Add to Home Screen

1. Tap the **Share button** (box with arrow pointing up)
2. Scroll down and tap **"Add to Home Screen"**
3. Name it **Chord Explorer** → tap **Add**

Done! The app icon appears on your home screen. Tap it — it opens full screen with no browser chrome, just like a native app. It also works offline after the first load.

---

## Files in this project

```
chord-explorer/
├── index.html      ← The app
├── manifest.json   ← PWA config (name, icons, colours)
├── sw.js           ← Service worker (offline cache)
├── favicon.ico     ← Browser tab icon
└── icons/          ← All iOS icon sizes
    ├── icon-57.png
    ├── icon-60.png
    ├── icon-72.png
    ├── icon-76.png
    ├── icon-114.png
    ├── icon-120.png
    ├── icon-144.png
    ├── icon-152.png
    ├── icon-167.png
    ├── icon-180.png  ← Primary iOS icon
    ├── icon-192.png
    ├── icon-512.png
    └── icon-1024.png
```

## Alternative: Netlify (drag-and-drop, even simpler)

1. Go to [app.netlify.com](https://app.netlify.com)
2. Sign in with GitHub
3. Drag the entire `chord-explorer` folder onto the deploy zone
4. Get an instant `https://xxxx.netlify.app` URL
5. Open in Safari on iPhone → Share → Add to Home Screen
