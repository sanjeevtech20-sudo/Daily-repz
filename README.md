# Daily Reps (installable web app)

Files: index.html, manifest.webmanifest, sw.js, icons/

## Put it online with GitHub Pages (free)
1. On github.com create a new repository named `daily-reps` (public).
2. Upload everything in this folder (keep the `icons` folder). Drag and drop works in the web page.
3. Repo Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`, Save.
4. After about a minute your app is at https://YOUR-USERNAME.github.io/daily-reps/

## Install on your phone
- Android (Chrome): open the link, menu (three dots) > Install app / Add to Home screen.
- iPhone (Safari): open the link, Share > Add to Home Screen.

It works offline after the first load. Your data is stored on that device only.

## Updating later
Change index.html, then bump `CACHE = "daily-reps-v1"` in sw.js to v2 so phones pick up the new version.

## Test on your laptop first
`python -m http.server 8000` in this folder, then open http://localhost:8000
