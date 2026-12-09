# Android scaffold — how to turn this into the real project

This folder is a **seed, not a built app**. No AAB/APK exists yet (see
../PACKAGING.md §"What this VM can and cannot build").

## Steps (on a machine with JDK 17+ and Android SDK, or in GitHub Actions)
1. `mkdir app && cd app && npm init -y` then copy `package.json` and
   `capacitor.config.json` from this folder into it.
2. Set `appId` in capacitor.config.json to the package ID **Arpit chose**
   (permanent — see ../PACKAGING.md).
3. `mkdir www` and copy the repo's `index.html` into `www/index.html`.
   (Add the in-app Privacy Policy link to the About panel first.)
4. `npm install && npx cap add android`
5. In `android/app/build.gradle` set: compileSdk 36, targetSdk 36, minSdk 24,
   versionCode 1, versionName "1.0".
6. In `android/app/src/main/AndroidManifest.xml` ensure CAMERA is declared and
   then, after the first build, **audit the merged manifest** and remove any
   of: RECORD_AUDIO, READ_MEDIA_IMAGES, READ_MEDIA_VIDEO,
   READ/WRITE_EXTERNAL_STORAGE, ACCESS_FINE_LOCATION, ACCESS_COARSE_LOCATION.
   Some of these creep back in via dependencies — re-check before every upload.
7. Verify on a real device: the WebView must grant the camera permission
   request (getUserMedia). Test: first-run prompt, Allow flow, Deny flow
   (app must show its fallback message, not a black screen), photo capture,
   Save (download) and Share — WebView downloads may need a DownloadListener;
   if Save silently fails in the wrapper, wire it to a native save/share
   intent (e.g. Capacitor Filesystem + Share plugins — if plugins are added,
   re-run the Data safety and merged-manifest checks, and note the plugins in
   ../DATA_SAFETY.md).
8. Generate the upload keystore (Arpit does/approves this — see
   ../CHECKLIST.md), configure signing for the release bundle, then:
   `./gradlew bundleRelease` → `app/build/outputs/bundle/release/app-release.aab`
9. Upload the AAB to Play Console (internal test track first), enrol in Play
   App Signing when prompted.

## GitHub Actions route (recommended)
Same steps in a workflow: ubuntu runner, setup-java 17, setup-android SDK,
npm ci, cap sync, gradle bundleRelease with signing secrets from GitHub
Secrets (keystore base64 + passwords — added by Arpit himself). Tag-triggered.
Write the workflow when the repo is public; it is not included here because
the repo location was not final when this pack was prepared.
