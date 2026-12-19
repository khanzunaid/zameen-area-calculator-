# Zameen Area Calculator — PWA

## Install it on a phone or laptop

This ZIP contains the updated calculator and PWA files. A PWA must be served from an HTTPS website (or localhost); opening `index.html` directly from the ZIP will not enable app installation.

### Easiest free hosting: Netlify Drop
1. Extract this ZIP on your computer.
2. Open https://app.netlify.com/drop in Chrome.
3. Drag the extracted folder `zameen-area-calculator-pwa` onto the page (or drag its contents if prompted).
4. Wait for Netlify to publish it and copy the HTTPS website address it gives you.
5. Open that address once and test the calculator.

### Install on Android
1. Open the Netlify HTTPS address in Chrome.
2. Tap the three-dot menu (⋮).
3. Tap **Install app** or **Add to Home screen** and confirm.

### Install on iPhone / iPad
1. Open the HTTPS address in Safari.
2. Tap **Share**.
3. Choose **Add to Home Screen**, then tap **Add**.

### Install on Windows laptop / desktop
1. Open the HTTPS address in Chrome or Edge.
2. Click the install icon in the address bar, if shown; otherwise open the browser menu.
3. Choose **Install Zameen Calc** / **Install this site as an app**.

### Offline use
After the first successful visit while online, the calculator files are cached. Open the installed app again to use it offline. Google Fonts may fall back to device fonts when offline.

If you update the calculator later, upload the new folder to your host; the service worker cache version may need to be incremented in `service-worker.js` to force an update.
