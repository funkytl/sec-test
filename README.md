# Sec+ SY0-801 Practice App for iPhone

A lightweight Progressive Web App you can install on your iPhone for SY0-801 practice.

## Files
- `index.html` – quiz UI
- `manifest.json` – PWA manifest
- `icon.png` – app icon

## How to use on iPhone
1. Open the folder on your computer and serve it locally, or copy `index.html`, `manifest.json`, `icon.png` to a cloud host like GitHub Pages, Netlify Drop, or iCloud Drive via a web server.
2. On iPhone Safari, open the URL.
3. Tap Share → Add to Home Screen.
4. Launch from Home Screen – it runs like a native app, offline-capable.

## Features
- 30 sample SY0-801 questions across all domains
- Instant feedback with explanations
- Score tracking
- Standalone iOS appearance

## Expand
Edit `index.html` and add more objects to the `QUESTIONS` array. Each question:
```js
{domain:"...", q:"...", options:["...","..."], a:0, e:"..."}
```
`a` is zero-based index of correct option.

Want a bigger question bank, spaced repetition, or export to Anki? I can generate it.
