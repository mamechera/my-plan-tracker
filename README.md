# My Plan Tracker

A simple offline-first personal plan and task tracker. The same `www` app is used by the browser/PWA version and the Android app.

## What is included

- `www/` — app, web app manifest and service worker for offline browser use
- `package.json` — Capacitor dependencies
- `capacitor.config.json` — Android app identity and web directory
- `.github/workflows/build-and-deploy.yml` — builds a debug APK and deploys the web app to GitHub Pages on pushes to `main`

## Build the Android APK locally (Windows)

Requirements: Node.js 20+, Android Studio, Android SDK and a JDK supported by your installed Android Gradle Plugin (Java 21 is used in the GitHub workflow).

1. Extract this project folder.
2. Open PowerShell in the project folder.
3. Run:

   ```powershell
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```

4. In Android Studio, allow Gradle sync and install any requested Android SDK components.
5. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. The debug APK is normally at `android\app\build\outputs\apk\debug\app-debug.apk`.

After changing `www/index.html`, run `npx cap sync android` again before rebuilding.

## Publish to your private-use GitHub Pages site and build APK automatically

1. Create a GitHub repository, for example `my-plan-tracker`.
2. Push the contents of this project folder to its `main` branch.
3. In the repository, open **Settings > Pages** and set the source to **GitHub Actions**.
4. Open the **Actions** tab. The workflow builds a debug APK and deploys the browser app.
5. When the workflow finishes:
   - Find the hosted web app URL in the Pages deployment.
   - Open the successful workflow run and download the `my-plan-tracker-debug-apk` artifact. GitHub provides it as a ZIP; extract it to get `app-debug.apk`.

The repository can be private, but GitHub Pages access controls depend on your GitHub plan and organization settings. Check the repository's Pages visibility before putting personal information in the hosted site. The app itself does not send your plan data to GitHub; browser data is stored in that browser's local storage.

## Data and backup notes

- Android APK and browser/PWA installations have separate local data stores. They do not automatically synchronize.
- Export a JSON backup regularly from the app's **Backup** tab.
- Importing a backup replaces the current plans and tasks.
- Clearing browser/app storage can erase data. Keep backups somewhere safe.
- The workflow creates a **debug APK** for personal testing, not a Play Store release. A release APK should be signed with a private signing key and that key must be protected.

## Privacy note

GitHub Pages is a hosted website. Anyone who can access the published URL may be able to open the app, but plan entries are saved locally in each visitor's browser and are not uploaded by this app. Do not assume a private GitHub repository automatically makes a Pages site private; verify the Pages visibility setting for your account.
