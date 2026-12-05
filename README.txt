F&O Trade Calculator — installable web app

Files:
- index.html: calculator
- manifest.webmanifest: install metadata
- service-worker.js: offline app cache
- icons/: app icons

IMPORTANT:
To install as a Chrome home-screen app, publish these files on an HTTPS website.
Opening index.html directly from Downloads will run the calculator, but will not
enable full PWA installation/offline app behavior.

Free hosting option: GitHub Pages
1. Create a GitHub repository (for example: fo-trade-calculator).
2. Upload all files and the icons folder, preserving this folder structure.
3. In repository Settings > Pages, choose deploy from the main branch and root folder.
4. Wait for GitHub Pages to provide your https://...github.io/... address.
5. Open that HTTPS address in Chrome on Android.
6. Tap Chrome's ⋮ menu > Install app (or Add to Home screen).
7. Confirm. The icon will appear on your phone's home screen.

After installation, the app opens in its own app-like window and the calculator
is cached for offline use after the first successful load.
