# WiFi Drop

Chat and send files between your devices. Open the site on each device and pair them once.

Live: https://wifi-drop-sable.vercel.app (Vercel project `wifi-drop`).

Deploy the whole folder, not just `index.html`. The app only installs when these files are served next to it:
`manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`.
`vercel.json` stops browsers caching an old service worker.
