# Flying to Madness

A first-person horror escape game for phones and browsers. You wake up in a haunted house, find clues and items, and try to escape **without Tod seeing you**.

- 5 chapters across 4 floors (basement, ground floor, level one, level two)
- 3D graphics (WebGL) with an automatic fallback if 3D is not available
- Story videos between chapters, background music and voices

## Files

| File | What it is |
| --- | --- |
| `index.html` | The game itself (graphics and code) |
| `media/videos/` | The story videos: `intro.mp4`, `after-chapter-1.mp4`, `after-chapters-2-to-4.mp4`, `outro.mp4` |
| `media/sounds/` | Music, voices and sound effects (background music, the Fly to Madness boss song, Tod, ghost, skeleton kid, zombie, doll, baby crying, rain, thunder, lightning) |
| `media/images/` | The start-screen poster and the four blue lightning bolts |
| `manifest.webmanifest` | Lets the game be installed like an app, with the Tod logo as its icon |
| `sw.js` | Saves the game, sounds and videos on the device so it runs offline after the first load |
| `icons/` | App icons made from the Tod logo (192, 512, maskable 512, Apple touch icon, favicon) |
| `favicon.ico` | Browser tab icon |
| `.github/workflows/build-game.yml` | Puts the game online and builds the Android app automatically |
| `.nojekyll` | Tells GitHub Pages to serve the files exactly as they are |

## Put it online and build the Android app (automatic)

The file `.github/workflows/build-game.yml` does everything for you each time you change files on the `main` branch:

1. Puts the game online with GitHub Pages.
2. Builds an Android test app, `flying-to-madness-test.apk`, that you can install on your phone.
3. Builds a Google Play bundle, `flying-to-madness-play-store.aab`, once you have added your signing key (see below).

**Set up once**

1. Upload every file in this folder to your repository's `main` branch. Keep the `icons`, `media` and `.github` folders exactly as they are.
2. Go to **Settings > Pages** and under **Build and deployment > Source** choose **GitHub Actions**.
3. Open the **Actions** tab. When **Build Flying to Madness** has a green tick, the game is live at `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`.

**Get the app**

Open the newest **Build Flying to Madness** run in the **Actions** tab and download **flying-to-madness-android** from **Artifacts** at the bottom. Unzip it and open `flying-to-madness-test.apk` on your phone (allow installing from this source when Android asks).

**Google Play bundle**

Go to **Settings > Secrets and variables > Actions > New repository secret** and add these 4 secrets from your upload key (.jks file):

| Secret | What to put in it |
| --- | --- |
| `ANDROID_KEYSTORE_BASE64` | Your .jks file turned into base64 text |
| `ANDROID_KEYSTORE_PASSWORD` | The keystore password |
| `ANDROID_KEY_ALIAS` | The key alias |
| `ANDROID_KEY_PASSWORD` | The key password (often the same as the keystore password) |

After that, every build also makes `flying-to-madness-play-store.aab`, signed and ready to upload to Play. The version code goes up by one on every build automatically.

The app ID is `com.flyingtomadness.game`. To use a different one, change `APP_ID` near the top of the workflow file **before** your first upload to Google Play, because it can never be changed afterwards.

All files are small enough for GitHub. The biggest is `media/videos/after-chapter-1.mp4` at under 3 MB (the limit for uploading through the website is 25 MB per file).

## Install it from the website instead

- **Android (Chrome):** open the live link, tap the menu (three dots), then **Add to Home screen** or **Install app**.
- **iPhone (Safari):** open the link, tap **Share**, then **Add to Home Screen**.

## Notes

- The game needs a phone or browser with WebGL for the 3D mode. The **3D graphics** tick box on the start screen switches to the older flat-style graphics if 3D runs slowly.
- To change the icon, replace the images in `icons/` (keep the same file names and sizes) and `favicon.ico`.
- To swap a video or sound, replace the file in `media/` with a new one using exactly the same name.
- Add a licence file before sharing the repository publicly, so people know how they may use it.
