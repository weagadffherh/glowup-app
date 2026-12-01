GLOWUP — VERSION 1 STARTER

WHAT THIS IS
A private, installable web app prototype with:
- PIN unlock
- Encrypted local app data (AES-GCM, key derived from PIN with PBKDF2)
- Daily dashboard
- Morning, night and shower checklists
- Water tracker
- Manual step tracker
- Workout logging
- Starter Australian skincare product guide
- Progress overview
- Basic offline caching

IMPORTANT PRIVACY NOTES
- Data is encrypted in this browser on this device.
- The PIN is not stored, but if you forget it your encrypted data cannot be recovered.
- Clearing browser/site data can delete your data.
- This is a personal-use starter, not a security-audited app.
- Do not use a short/easy PIN if other people can access your phone.
- Hosting the files publicly does not expose the encrypted personal entries, but anyone with the link can load the app. The PIN is the app's lock, not server-side account authentication.

HOW TO PUBLISH FOR FREE WITH GITHUB PAGES
1. On your computer, extract GLOWUP.zip.
2. Create/sign in to a GitHub account.
3. Create a new repository named glowup (Public is simplest for free GitHub Pages).
4. Upload the contents of this folder (index.html, styles.css, app.js, etc.) to the repository root.
5. In the repository, open Settings > Pages.
6. Under Build and deployment, choose Deploy from a branch.
7. Select the main branch and /(root), then Save.
8. Wait for GitHub Pages to publish. Your URL will look like:
   https://YOUR-USERNAME.github.io/glowup/
9. Open that URL in Safari on your iPhone.
10. Tap Share > Add to Home Screen > Add.
11. Open GLOWUP from your Home Screen and create your PIN.

IPHONE NOTES
- Use Safari for Add to Home Screen.
- The app needs to be served over HTTPS for install/offline features. GitHub Pages provides HTTPS.
- This web version cannot directly read Apple Health / HealthKit. Automatic Apple Health syncing needs a native iOS app or a carefully configured iOS Shortcut integration. We'll tackle that separately.
- For the best privacy, use your own device passcode and keep iOS updated.

NEXT BUILD STEPS
1. Confirm the app opens on iPhone.
2. Test PIN lock and the trackers.
3. Add backup/export and editable routines.
4. Investigate Apple Health Shortcut automation.
5. Improve product listings with current Australian retailer prices and links.


GLOWUP PLUS FEATURES IN THIS BUILD
- Drag-and-drop routine ordering (touch grip on iPhone; drag with mouse on desktop).
- Expanded routine categories: morning, night, shower, haircare, oral care and body care.
- Guided beginner workouts with exercise instructions, work/rest countdowns, pause and skip/next controls.
- Habit tracker, sleep log and private daily journal.

Workout note: these are gentle beginner movement ideas, not a personalised training or medical plan. Use comfortable ranges, take breaks, and stop if you feel pain, dizzy or unwell.


IMPORTANT: OPEN THE APP THE RIGHT WAY
Do NOT double-click index.html to run GLOWUP. The PIN uses browser encryption, which modern browsers disable on file:// pages.
For local testing on Windows:
1. Extract the GLOWUP folder.
2. Open the folder in File Explorer.
3. Click the address bar, type cmd, and press Enter.
4. In the terminal, run: py -m http.server 8000
5. In Chrome, open: http://localhost:8000
6. Create or enter your PIN there.
Or publish to GitHub Pages and use the HTTPS link. If the app is already installed on your phone, close it fully and reopen it after the website has updated. The new service-worker cache is glowup-v3.


GLOWUP v4 UPDATE
- Reminder settings with browser notifications while GLOWUP is open.
- iPhone background notifications are not guaranteed by this offline-only build. Reliable closed-app delivery needs a Web Push server or native iOS app.
- Animated movement previews are visual guides, paired with written instructions. Move gently and stop if anything hurts.
- Weekly insights, mood check-ins, personal weekly goal, breathing reset, and encrypted backup/restore.
- Backup file is encrypted app storage; keep your PIN safe and store the backup privately.
