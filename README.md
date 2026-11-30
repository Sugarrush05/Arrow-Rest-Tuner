[README.md](https://github.com/user-attachments/files/35613807/README.md)
# Arrow Rest Tuner (installable web app)

Everything is in this folder. There is nothing to build and no external requests: the fonts are included, so it works offline after the first visit.

## Put it online (pick one, all free)

**Netlify Drop (easiest, about 1 minute)**
1. Open https://app.netlify.com/drop
2. Drag this whole folder (the unzipped `arrow-rest-tuner-app` folder) onto the page.
3. Netlify gives you an https link. Open it on your phone.

**GitHub Pages**
1. Create a repository and upload all files in this folder, keeping the `fonts` and `icons` folders.
2. Settings, Pages, deploy from the `main` branch, root folder.
3. Open `https://<your-name>.github.io/<repository>/` on your phone.

**Cloudflare Pages** works the same way: create a project and upload this folder.

It must be served over https (all three do this). Opening `index.html` straight from your computer works as a normal page but cannot be installed.

## Install on the phone

- **iPhone (Safari):** open the link, tap Share, then "Add to Home Screen".
- **Android (Chrome):** open the link, tap the menu (three dots), then "Install app" or "Add to Home screen".

It then opens full screen with its own icon, with no browser bar.

## Good to know

- Entries are saved on the device you enter them on. Phone and computer do not sync, and clearing the browser's site data erases them.
- To publish an update, replace the changed files on your host and raise `VERSION` in `sw.js` (for example `v1` to `v2`). Phones pick up the new version the next time the app is opened after it has been online.
- Fonts: Inter (SIL Open Font License, see `fonts/Inter-LICENSE.txt`).
