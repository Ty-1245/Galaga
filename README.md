# Starline Defense

An original retro formation-shooter built with HTML Canvas, CSS and vanilla JavaScript.
It uses original procedural enemy/player graphics rather than Galaga's artwork, sounds,
names, or exact level designs.

## Run locally
Open `index.html` in a browser. For service-worker/PWA testing, serve the folder over
localhost (service workers require HTTPS or localhost).

## Publish with GitHub Pages
1. Create a GitHub repository.
2. Upload `index.html`, `manifest.json`, `sw.js`, and `icon.svg` to the repository root.
3. In **Settings → Pages**, select the branch and `/ (root)` folder, then save.
4. Open the Pages URL. On iPhone, use Safari's **Share → Add to Home Screen**.

## Controls
- Keyboard: Left/Right or A/D to move, Space to fire, P or Escape to pause.
- Touch: left/right and FIRE buttons appear on touch devices.
- Power-ups: R = rapid fire, S = spread shot.

The game saves your best score in browser local storage. The service worker caches
the app shell after the first successful online visit.
