# ♠ Spades Score Keeper — Deploy & Install

Everything is in **spades.html**. One file, no dependencies.

---

## Deploy to Netlify

1. Go to [netlify.com](https://netlify.com) and log in
2. Click **"Add new site" → "Deploy manually"**
3. Drag **spades.html** into the deploy window
4. Your app is live at `https://your-site-name.netlify.app`
5. Rename under **Site settings → Site name** if you want

HTTPS is automatic — required for PWA install to work.

---

## Install on iPhone (Safari)

1. Open the URL in **Safari**
2. Tap the **Share** button (box with arrow)
3. Tap **"Add to Home Screen"**
4. Tap **Add**

Opens full-screen with no browser chrome.

## Install on Android (Chrome)

1. Open in **Chrome** → tap three-dot menu
2. Tap **"Add to Home screen"** or **"Install app"**

## Install on Desktop (Chrome / Edge)

1. Look for the **⊕ install icon** in the address bar
2. Click and confirm

---

## Files

| File | Purpose |
|------|---------|
| `spades.html` | The entire app — **only file needed to deploy** |
| `icon-192.png` | Android/PWA icon (already embedded in HTML) |
| `icon-512.png` | Large PWA icon (already embedded) |
| `apple-touch-icon.png` | iOS home screen icon (already embedded) |
| `favicon.ico` | Browser tab icon (already embedded) |
