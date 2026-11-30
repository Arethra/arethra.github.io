# The Museum — Android-ready Progressive Web App

## What is included
- `index.html`: the app
- `manifest.webmanifest`: install metadata
- `service-worker.js`: offline application-shell caching
- `icons/`: locally bundled app icons

## Install on Android
1. Upload the contents of this folder to a static HTTPS host. Examples include GitHub Pages, Netlify or Cloudflare Pages.
2. Open the deployed HTTPS address in Chrome on your Android phone.
3. Wait for the app to finish loading once while online.
4. Open Chrome's menu (⋮) and choose **Install app** or **Add to Home screen**.
5. Launch **The Museum** from the Android home screen. It opens in standalone app mode and the cached app shell works offline.

A PWA service worker requires HTTPS (or localhost during development). Opening `index.html` directly from a file manager (`file://`) will not enable installation or offline caching.

## Storage and backup
The app continues to use browser `localStorage` under the key `museum`. Data stays on that device and in that browser's app storage; it is not synced to another phone or browser. Clearing the app's site data, uninstalling in some browser/device configurations, or resetting the browser can erase it. Export/backup is not currently built into the supplied app, so keep a separate copy of important material.

## Offline behaviour
The app shell and icons are cached on first successful load. The external Google Fonts stylesheet was removed so the app does not depend on a network request for fonts; it uses its existing local serif fallbacks offline. All core app functionality and localStorage data operations are local.
