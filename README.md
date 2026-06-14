# Cowbell — install on Android

This folder is a complete installable web app (PWA). Below are three ways to get it
onto your Android phone, from easiest to most "real app."

A web app like this **cannot make sound while it's minimized/backgrounded** — phones
suspend audio and timers when the app isn't on screen. It works great with the app open.
True background ringing needs a native build (see Option C).

---

## Option A — Install directly (no APK, ~2 min) ✅ easiest

You need to put these files on the web over HTTPS, then install from Chrome.

1. Create a free GitHub account and a new repository.
2. Upload **all** files in this folder (index.html, manifest.webmanifest, sw.js,
   and every .png) to the repo.
3. In the repo: **Settings → Pages → Build from branch → main → /(root) → Save.**
   After a minute GitHub gives you a URL like `https://yourname.github.io/cowbell/`.
4. Open that URL in **Chrome on your Android phone.**
5. Tap the gold **"Install app"** button (or Chrome menu ⋮ → **Install app / Add to Home screen**).

You now have a Cowbell icon on your home screen that opens full-screen, like an app.

> Other free hosts that work the same way: Netlify Drop (drag-and-drop the folder at
> app.netlify.com/drop) or Cloudflare Pages. Any HTTPS URL is fine.

---

## Option B — Turn it into a real .apk file 📦

Once the app is hosted at an HTTPS URL (from Option A):

1. Go to **https://www.pwabuilder.com**
2. Paste your URL and let it scan.
3. Choose **Android → Generate Package.**
4. Download the **.apk** (or .aab). Copy the .apk to your phone and tap it to install
   (you may need to allow "Install unknown apps" for your file manager).

This wraps the same web app in an Android package. It still follows the
background-audio limit above.

---

## Option C — Native app with real background ringing 🔔 (advanced)

To have it chime while minimized, it needs a native shell with a foreground service.
The usual path is **Capacitor**:

```bash
npm create @capacitor/app cowbell
# copy index.html + assets into the web folder
npm i @capacitor/local-notifications
npx cap add android
npx cap open android   # builds an APK in Android Studio
```

You'd schedule the random chimes with local notifications / a foreground service so
they fire even when the screen is off. This requires Android Studio and some native
wiring — happy to walk you through it if you want to go this route.

---

## Files
- `index.html` — the app
- `manifest.webmanifest` — makes it installable
- `sw.js` — offline caching
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` — app icons
- `apple-touch-icon.png`, `favicon.png` — extra icons

To change the interval, edit the first line of the script in `index.html`:
`const MIN=5, MAX=120;` (seconds).
