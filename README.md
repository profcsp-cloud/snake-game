# Neon Coil

A touch-friendly neon Snake game, packaged as an installable Progressive Web App (PWA).

- **Swipe anywhere** to steer (arrow keys / WASD on desktop, Space to pause)
- **Wraparound edges**: only your own tail can end the run
- **Pink energy orbs**: +10 points, the snake grows and speeds up
- **Blue slow-mo power-up**: +5 points and 5 seconds of slowed time
- Synth sound effects and vibration (one toggle mutes both)
- Personal best saved on the device
- Installable to the home screen, and playable offline after the first visit

## Project layout

```
index.html              The whole game (HTML, CSS, JS, no build step)
manifest.webmanifest    PWA manifest (name, colours, icons, display mode)
sw.js                   Service worker: offline app shell + cached fonts
icons/                  App icons (SVG source, PNG sizes, maskable, Apple touch icon)
vercel.json             Vercel headers (service worker + manifest caching)
```

## Run locally

```bash
npm run dev        # serves the folder at http://localhost:3000
```

Any static file server works. The service worker only registers over `http://localhost` or HTTPS.

## Deploy to Vercel

It is a static site with no build step.

1. In Vercel, choose **Add New → Project** and import `profcsp-cloud/snake-game`.
2. Leave **Framework Preset** as *Other*, with no build command and the output directory set to the repo root.
3. Deploy. Pushes to `main` will redeploy automatically.

Or from the command line: `npx vercel --prod`.

## Installing the app

- **Android / desktop Chrome or Edge:** tap **Install app** on the start screen, or use the browser's install menu.
- **iPhone / iPad (Safari):** tap **Share**, then **Add to Home Screen**.

## Releasing updates

When you change any file, bump `VERSION` in `sw.js` (for example `neon-coil-v2`) so installed copies drop their old cache.
