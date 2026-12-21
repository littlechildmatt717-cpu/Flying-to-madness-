# Flying to Madness

A first-person horror escape game for phones and browsers. You wake up in a haunted house, find clues and items, and try to escape **without Tod seeing you**.

- 5 chapters across 4 floors (basement, ground floor, level one, level two)
- 3D graphics (WebGL) with an automatic fallback if 3D is not available
- Story videos between chapters, background music and voices

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole game in one file (graphics, code, videos and audio are all inside it) |
| `manifest.webmanifest` | Lets the game be installed like an app, with the Tod logo as its icon |
| `sw.js` | Saves the game on the device so it can run offline after the first load |
| `icons/` | App icons made from the Tod logo (192, 512, maskable 512, Apple touch icon, favicon) |
| `favicon.ico` | Browser tab icon |
| `.nojekyll` | Tells GitHub Pages to serve the files exactly as they are |

## Put it online with GitHub Pages

1. Create a new repository on GitHub and upload every file in this folder (keep the `icons` folder).
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, then **Save**.
4. After a minute your game is live at `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`.

`index.html` is about 13 MB. That is fine for GitHub (the limit for a normal file is 100 MB, and 25 MB for uploading through the website).

## Install it as an app

- **Android (Chrome):** open the live link, tap the menu (three dots), then **Add to Home screen** or **Install app**. The Tod icon appears on your home screen and the game opens full screen.
- **iPhone (Safari):** open the link, tap **Share**, then **Add to Home Screen**.

## Make an Android app file (.apk / .aab)

1. Go to https://www.pwabuilder.com and paste your live GitHub Pages link.
2. Choose **Package for stores > Android** and follow the steps.

The icon, name and full-screen settings are already set in `manifest.webmanifest`.

## Notes

- The game needs a phone or browser with WebGL for the 3D mode. The **3D graphics** tick box on the start screen switches to the older flat-style graphics if 3D runs slowly.
- To change the icon, replace the images in `icons/` (keep the same file names and sizes) and `favicon.ico`.
- Add a licence file before sharing the repository publicly, so people know how they may use it.
