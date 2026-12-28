# 🌫️ Anti-Fog Camera

**See through the fog.** A free, open-source, browser-based app that de-fogs your phone/tablet camera view in real time — with night fog vision and dashcam-style incident recording. No app-store install, no account, nothing uploaded: everything runs on your device.

👉 **Try it now:** https://muse.ai/s/anti-fog-camera-ba7btpxyxfcyx0/mTuvkyBUrgj9uk4fCqtYS9khjIwjSA9KUVmu7st1RR0

📖 **Full user guide:** [GUIDE.md](GUIDE.md)

## Features

- ✅ **Live de-fogging** — dark-channel dehazing (WebGL) strips the white fog veil and restores contrast, colour and edge detail
- 🌙 **Night Fog Vision** — lifts shadows, tames headlight/streetlight glare, cuts noise; Natural / Green NV / Amber NV styles
- 📹 **Guard mode** — rolling dashcam buffer that auto-saves incident clips (including moments *before*) on impact jolt, loud sound, or manual INCIDENT tap; 15s aftermath, downloadable clips
- 📷 Back/front camera controls, torch & zoom where supported, photo capture
- 🎚️ Fog presets (Light mist, Dense fog, Night fog, Highway, Mountains), Auto-tune, tuning sliders
- 🔀 Split before/after compare and edges outline view for thick fog
- 🖼️ De-fog existing photos and videos
- 📱 Installable as a home-screen web app (PWA) on iOS/Android
- 🔒 On-device only — no uploads, no tracking

## Quick start

1. Open the app link in **Chrome** or **Safari**.
2. Tap **Allow** when the browser asks for camera permission (it asks on load).
3. Point the back camera at the fog — pick a preset or tap **Auto-tune**.

Install: iOS Safari → Share → **Add to Home Screen** · Android Chrome → ⋮ → **Install app**.

## Run / develop

Single-file app: [`index.html`](index.html). Camera access requires a secure context, so serve it over HTTPS or localhost:

```bash
npx serve .
# then open the http://localhost URL it prints
```

## Honest limits

Software enhancement only — it restores what your camera captures and cannot reveal what dense fog completely hides. It is not thermal imaging and not a substitute for slow, careful driving. Never handle your phone while driving; set it up before moving.

## Licence

[MIT](LICENSE) — free to use, copy, modify and share, with attribution.
