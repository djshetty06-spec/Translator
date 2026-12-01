# Two-Way Translator: phone web app (installable)

Works on Android Chrome (best) and iPhone Safari. It must be served over https to install and to use the mic.

## Put it online (free, about 5 minutes)
GitHub Pages:
1. Create a GitHub repository and upload the files in this folder (index.html, manifest.webmanifest, sw.js, both icons).
2. Settings > Pages > Deploy from a branch > main / (root) > Save.
3. After a minute your app is at https://YOUR-NAME.github.io/REPO-NAME/

(Or drag this folder onto https://app.netlify.com/drop.)

## Install on your phone
- Android Chrome: open the link, tap the Install app chip (or the 3-dot menu > Install app).
- iPhone Safari: Share > Add to Home Screen. Typing and translation work; Safari has limited speech recognition.

## Notes
- Phones don't have Chrome's on-device translator, so text is sent to the free MyMemory translation service
  (about 5,000 characters per day without a key). Don't type anything private.
- Without internet the app still opens, but translation falls back to a few demo phrases.
- Conversations are saved only on your phone (browser storage).
