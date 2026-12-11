# Selah

A calm, offline prayer companion. Pause, keep a prayer list, share prayers by QR code, pray with guided ACTS and Evening Examen, and remember answered prayers.

**Open it:** https://gnotesamsung7-hue.github.io/selah/

<img src="site-qr.png" alt="QR code that opens Selah" width="220">

Scan with your phone camera, then choose **Add to Home screen** in Chrome to install it. After the first visit it works offline.

**How to use it:** see the [User Guide](USER_GUIDE.md).

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app in one file. Also works opened straight from a phone's files. |
| `manifest.webmanifest`, `icon-*.png` | Lets you install it from Chrome. |
| `sw.js` | Saves the app on your phone so it opens offline. Change `CACHE` in it when you update `index.html`. |
| `site-qr.png` | QR code to the site. |

Everything is stored on the phone (`localStorage`). Nothing is sent to a server.

Version 1.1.0
