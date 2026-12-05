# The Tall Man's House

A 2D horror escape game. Plain HTML/JS, no build step, no dependencies. Works offline as a PWA.

## Put it on GitHub Pages
1. Create a new GitHub repo and upload everything in this folder (keep the `icons` folder).
2. Repo **Settings > Pages**: Source = "Deploy from a branch", Branch = `main`, folder = `/ (root)`. Save.
3. After a minute your game is live at `https://YOURNAME.github.io/REPONAME/`.
4. Open it once while online. After that it works with no internet.

## Make an APK with PWABuilder
1. Go to https://www.pwabuilder.com and paste your GitHub Pages URL.
2. It should show the manifest and service worker as found.
3. Click **Package for stores > Android**, then download the package.
4. The zip contains an unsigned/signed `.apk` for installing directly, plus an `.aab` for Google Play.
5. Copy the `.apk` to your phone and install it (allow "install unknown apps").

## Multiplayer
Works with no internet, just the same Wi-Fi: one player hosts and sends a code, the other pastes it and sends back a reply code.

## Updating
After changing `index.html`, bump the version in `sw.js` (`tallman-v1` to `tallman-v2`) so phones fetch the new files.
