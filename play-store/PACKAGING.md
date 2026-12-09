# Packaging route — assessment (9 Dec 2026)

The app is one self-contained `index.html` (48.6 KB, zero external requests)
that uses `getUserMedia` (video only). Three routes to an Android package:

## Route A — Capacitor wrapper (RECOMMENDED)
- Bundles `index.html` **inside** the APK/AAB as a local asset and loads it in
  a WebView. Works fully offline, no hosting or domain needed, no dependency on
  the GitHub repo being live. This matters: the repo/hosting is not public yet.
- Camera: Capacitor's WebView (system Chrome WebView) supports getUserMedia,
  but the native side must grant the WebView's permission request
  (`onPermissionRequest` → CAMERA). Capacitor handles the runtime permission
  flow for camera in current versions; this must be verified on a real device
  with the first build (flagged in CHECKLIST.md — cannot be tested in this VM).
- Full control of the Android manifest: declare **CAMERA only** (plus the
  auto-added INTERNET Capacitor includes — note: the app makes no network
  calls; INTERNET in a WebView wrapper manifest is standard and is not data
  collection, but if it can be removed without breaking the WebView it should
  be — check merged manifest before upload).
- Build outputs a signed AAB with `targetSdk 36` (Play requirement, Dec 2026).
- Cost: free, open source. Build needs JDK 17+ and Android SDK (see §VM below).

## Route B — TWA (Trusted Web Activity) via PWABuilder / Bubblewrap
- Smallest, most "native-feeling" package, and PWABuilder's cloud service can
  generate a signed AAB without a local SDK.
- **Blocked right now**: a TWA requires the web app hosted on a public **HTTPS**
  origin with a valid PWA manifest, 512px icon, service worker, and Digital
  Asset Links (`assetlinks.json`) proving domain ownership. The app currently
  has **no public hosting and no domain** (GitHub repo not yet published).
- Also the app would load from the network origin at runtime (offline depends
  on the service worker, which the current single file does not include — it
  would need one added).
- Verdict: good **later** route once GitHub Pages (or another host) is live;
  not the first-release route.

## Route C — Hand-written native WebView wrapper
- Same result as Capacitor with less tooling, but we would own all the edge
  cases Capacitor already handles (permission bridging, file download/save of
  photos from the WebView, share intents, lifecycle). The app's Save-photo
  flow (download link) and Share button need explicit native handling in any
  WebView route — Capacitor gives the best starting point, plus plugins if
  needed. Verdict: fallback only.

## Policy risk that applies to every route (be honest about it)
Google Play's Spam / minimum-functionality policies reject apps that are just
a website in a wrapper ("Webview spam") **when the content is a third-party
website or adds nothing**. Mitigations for this app, all true: the content is
**our own** (MIT, our repo), it is **bundled locally**, it works **offline**,
and it uses a **device capability (the camera)** as its entire function — it is
an app, not a bookmark. Still, review is discretionary; this is a residual risk
to flag to Arpit, not a guarantee of approval.

## Build spec (use exactly this for the first build)
- Package ID: **DECISION FOR ARPIT — permanent, cannot be changed later.**
  Suggestion: `in.arpitahuja.trueviewcamera` or `com.ahujaarpit.trueviewcamera`
  (package IDs are unique on Play; availability is only proven when the app is
  created in Play Console — UNVERIFIED until then). Do not let a tool default
  to `io.ionic.starter` or similar.
- versionCode 1, versionName "1.0"
- compileSdk 36, **targetSdk 36**, minSdk 24 (covers the overwhelming majority
  of active devices while keeping modern camera/WebView behaviour; minSdk is
  our choice — Play only mandates targetSdk).
- Permissions in the FINAL merged manifest: `android.permission.CAMERA` only,
  plus `android.hardware.camera` uses-feature marked `required=true`
  (front camera is the core feature; note some devices lack a front camera —
  alternatively mark the camera feature not required and let the app show its
  existing "no camera" fallback; decide at build time and test).
  **Must NOT appear**: RECORD_AUDIO, READ_MEDIA_*, WRITE/READ_EXTERNAL_STORAGE,
  ACCESS_FINE/COARSE_LOCATION. Templates/SDKs add these by default — audit the
  merged manifest (Android Studio "Merged Manifest" view or
  `aapt2 dump permissions`) before uploading.
- Signing: enrol in **Play App Signing** (default for new apps). Generate ONE
  upload keystore, back it up in two places Arpit controls. Losing it means a
  key-reset request to Google; losing the Play app-signing key is not an option
  (Google holds that one).
- In-app addition needed before build: a **Privacy Policy link inside the
  app's About panel** (Play requires the policy in-app, not only in Console),
  pointing to the hosted policy URL once it exists.

## What this VM can and cannot build (checked 9 Dec 2026)
Checked directly on this machine:
- Node v24 present (also a Node 22 install under ~/workspace), npm/npx present,
  Python 3, curl, zip/unzip present. 226 GB free disk.
- **Absent: Java/JDK (`java: command not found`), Gradle, Android SDK /
  sdkmanager / adb, ANDROID_HOME unset.**
- An attempt to start installing the JDK via apt was begun; the approval for
  that step **timed out unanswered and the install was not performed** — per
  instructions it was not retried. So **no AAB/APK was built in this VM**, and
  none is claimed anywhere in this pack.
- Realistic build paths from here, in order:
  1. **GitHub Actions on the public repo** (recommended) — **NOW BUILT**:
     `.github/workflows/build-android.yml` runs on manual dispatch and on
     every push to `main`. It sets up JDK 17 + Node + Android SDK, creates
     the Capacitor project from `android-scaffold/`, copies `index.html` in
     as the web asset, syncs, patches the generated project to the build
     spec above (compileSdk/targetSdk 36, minSdk 24, versionCode 1,
     versionName "1.0", CAMERA permission, camera feature not
     hard-required), runs a merged-manifest audit that fails the build if
     any forbidden permission appears, and uploads two artifacts: a debug
     APK (real-device testing) and a release AAB.
     **Signing is the one step the workflow deliberately does NOT do:**
     the AAB artifact is unsigned and Play will reject it as-is. The upload
     keystore must be created and kept by Arpit himself; only after he adds
     the GitHub Secrets (`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`,
     `KEY_ALIAS`, `KEY_PASSWORD`) can a signing config be wired in and the
     bundle enrolled in Play App Signing. The workflow has been committed
     but not yet run — its first run in the Actions tab is the proof it
     builds cleanly.
  2. **Arpit's own computer** with Android Studio (bundles JDK + SDK): build
     and sign locally, ~30–60 min first time.
  3. This VM, **if** a JDK+SDK install is approved and completed later
     (several hundred MB of downloads; Gradle builds are heavy for this VM's
     shared CPU/RAM but a single small WebView app is feasible).
  4. PWABuilder cloud (Route B) once public HTTPS hosting exists.
