# Anti-Fog Camera — User Guide

A free, open-source, browser-based app that de-fogs your camera view in real time. No install from an app store, no account, nothing uploaded — everything runs on your device.

**Try it:** https://muse.ai/s/anti-fog-camera-ba7btpxyxfcyx0/mTuvkyBUrgj9uk4fCqtYS9khjIwjSA9KUVmu7st1RR0

---

## 1. Quick start (1 minute)

1. Open the app link in **Chrome** or **Safari** on your phone/tablet.
2. When the browser asks for camera permission, tap **Allow**. The app asks as soon as it loads.
3. The **back camera** starts with live de-fogging. Point it at the foggy road/scene.
4. If the fog is thick, tap a preset: **Light mist → Fog → Dense fog**, or tap **Auto-tune** and let the app choose.

That's it. The fog-density meter shows how foggy the scene is.

## 2. Install it like an app (optional)

- **iPhone / iPad:** open the link in **Safari → Share → Add to Home Screen**. It gets its own icon and opens full-screen.
- **Android:** open in **Chrome → ⋮ menu → Install app** (or "Add to Home screen").

## 3. Camera controls

- **Back camera / Front camera** buttons switch lenses. The badge tells you which camera is truly live.
- **Flip** button swaps front/back quickly.
- **Torch** and **zoom** appear where your device supports them.
- **Photo button** captures the de-fogged view and downloads it.
- **Split view** shows before/after with a draggable line — great for showing the difference.
- **Edges view** outlines shapes for very thick fog.

## 4. Tuning the de-fogging

- **Presets:** Light mist, Fog, Dense fog, Night fog, Highway, Mountains.
- **Auto-tune:** one tap; the app reads the scene and sets everything, including Night Fog Vision when it's dark.
- **Sliders:** fine-tune strength, contrast, colour and detail if you want manual control.

## 5. Night Fog Vision 🌙

Tap the **moon button** on the viewfinder.

- Lifts shadows so dark, foggy scenes become readable
- Softens headlight and streetlight glare
- Reduces sensor noise
- Three styles: **Natural colour**, **Green NV** (night-vision green), **Amber NV**
- Adjustable gain for how much brightening you want

Best for: night highways, foggy streets, parking areas.

## 6. Guard mode — accident & road-rage recording 📹

Guard mode is a dashcam-style safety recorder.

1. Mount the phone firmly (dashboard mount), screen on, app open.
2. Turn **Guard** on. The app keeps a rolling, time-stamped buffer of the enhanced view.
3. An incident clip — including the moments **before** the event — is auto-saved when:
   - a hard **impact jolt** is detected (accident), or
   - a **sudden loud sound** is detected (shouting, horn — road rage), or
   - you/a passenger tap the big **INCIDENT** button.
4. It records **15 seconds of aftermath**, then the clip appears with preview and **Download**.
5. Use the **sensitivity slider** and the live jolt/mic meters to tune detection. There's a **"simulate an incident"** test so you can try it safely at home.

**Important:** clips live only in the page until you download them. Download important clips before closing the app. Detection is best-effort — it cannot perfectly know an accident or road rage happened.

## 7. De-fog a photo or video you already have

Tap **Open photo / video**, choose a foggy photo or clip, and the app enhances it. No camera permission needed for this.

## 8. Camera permission problems?

Camera access needs HTTPS (the app link is HTTPS) and your permission. No website can allow the camera for you.

- **iPad/iPhone Chrome:** Settings app → Chrome → Camera → **ON**, then reload and tap Allow. Chrome can remember an old "Block" — also check Chrome ⋮ → Settings → Content settings → Camera.
- **Safari:** Settings → Safari → Camera → **Allow** (or Ask).
- **Android Chrome:** ⋮ → Settings → Site settings → Camera → allow the site.
- If the prompt doesn't appear, tap **Start my camera / Allow camera access** on the viewfinder — iPhone/iPad sometimes need that one tap first.
- Opening the downloaded `.html` file directly may block the camera (browsers require HTTPS). Use the app link or the installed home-screen app for live camera.

## 9. Privacy

- All processing is **on your device**. No video, photo or audio is uploaded anywhere.
- Guard clips stay in page memory until you download them.
- The app needs camera (live view), and microphone + motion sensors only if you use Guard mode.

## 10. Honest limits & safety

- This is **software enhancement**, not thermal imaging. It restores contrast and detail your camera captures; it cannot reveal what dense fog completely hides.
- It is **not** a substitute for slow, careful driving, fog lamps, and safe distance.
- **Never handle your phone while driving.** Set the app up before moving, use a mount, or let a passenger operate it.

## 11. For developers

- Single-file web app: `index.html` (HTML/CSS/JS, WebGL dark-channel dehazing).
- Run locally: serve over `https://` or `http://localhost` (camera requires a secure context), e.g. `npx serve .` then open the localhost URL.
- Licence: MIT — use, copy, modify and share with attribution.

---

Made with ❤️ for safer foggy mornings. Feedback and contributions welcome!
