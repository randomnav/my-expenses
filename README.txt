MY EXPENSES - INSTALLABLE PWA

Files:
- index.html: your expense tracker
- manifest.webmanifest: app name, icon and install settings
- service-worker.js: offline caching
- icons/: app icons

IMPORTANT:
A downloaded HTML file cannot be installed as a PWA directly.
These files must be hosted on an HTTPS website. GitHub Pages is a free option.

PHONE SETUP USING GITHUB PAGES:
1. Create/sign in to a GitHub account in Chrome.
2. Create a new PUBLIC repository named my-expenses.
3. Use Add file > Upload files and upload the CONTENTS of this folder
   (index.html, manifest.webmanifest, service-worker.js and icons folder).
4. Commit the uploaded files.
5. Open repository Settings > Pages.
6. Under Build and deployment, choose Deploy from a branch.
7. Choose branch main and folder /(root), then Save.
8. Wait for GitHub Pages to publish. Open the HTTPS URL it gives you.
9. In Chrome, open the published URL, tap ⋮, then Install app
   (or Add to Home screen, depending on Chrome version).

DATA:
The tracker stores expenses in the browser's local storage on that device.
Use Backup & restore inside the tracker to keep a separate backup.
