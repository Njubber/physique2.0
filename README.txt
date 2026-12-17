PHYSIQUE 2.0 — PWA starter

CONTENTS
- index.html: fitness tracker
- manifest.webmanifest: installable app metadata
- sw.js: offline app-shell cache
- icon-192.png, icon-512.png, maskable-512.png, apple-touch-icon.png: app icons

IMPORTANT
This is an installable Progressive Web App starter. Food, workout and progress entries
currently use browser-local storage on the device. They do not automatically sync
between your iPhone and computer. Export a backup from History > Export backup and
restore it from History > Restore backup.

TO PUT IT ONLINE
The app must be hosted over HTTPS for installation and service-worker/offline support.
A simple free route is GitHub Pages:
1. Create/sign in to a GitHub account.
2. Create a new public repository named physique20 (or another name).
3. Upload the CONTENTS of this folder to the repository root (index.html, manifest,
   sw.js and the PNG icon files — not the outer folder itself).
4. In repository Settings > Pages, choose Deploy from a branch, select main and /(root),
   then Save.
5. Wait for GitHub Pages to publish the site. Open the HTTPS address in Safari on iPhone.
6. In Safari tap Share > Add to Home Screen. If offered, enable Open as Web App, then Add.

Do not open index.html as a local file if you want to test PWA installation; use the
published HTTPS address.

NEXT BUILD PHASE
Add cloud sync/authentication and scheduled reminders only after the first install works.
