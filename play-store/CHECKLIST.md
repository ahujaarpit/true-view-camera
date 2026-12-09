# Play Store checklist — who does what

## ✅ Already prepared (in this folder, 9 Dec 2026)
- [x] Listing copy: app name, 76-char short description, full description (LISTING.md)
- [x] Data safety answers, verified against the actual code (DATA_SAFETY.md)
- [x] Content rating expected answers + target audience (CONTENT_RATING.md)
- [x] Privacy policy text + hostable HTML version (PRIVACY_POLICY.md, privacy-policy.html)
- [x] Requirements research with sources (RESEARCH.md)
- [x] Packaging decision + exact build spec (PACKAGING.md)
- [x] Capacitor project scaffold to seed the build (android-scaffold/)
- [x] GitHub Actions build workflow (`.github/workflows/build-android.yml`):
      on manual dispatch and on every push to `main` it sets up JDK 17 +
      Android SDK, creates the Capacitor project from the scaffold, copies
      `index.html` in as the web asset, patches the project to the build spec
      (targetSdk 36, minSdk 24, CAMERA only, merged-manifest audit), and
      uploads a debug APK + a release AAB as workflow artifacts.
      ⚠️ The release AAB it builds is **UNSIGNED** — see step 6 below.
- [x] App icon artwork prepared: `play-store/assets/media-generation-true-view-camera-icon-0-aade4931-0565-42ed-9a06-5c7b13eff70a.webp`
      (monochrome lens + face, local asset). Still to do: convert it to the
      512×512 opaque PNG Play requires and upload it in Play Console.

## 🔧 Still to build (developer work, no Arpit input needed except where noted)
- [x] Capacitor project creation + index.html sync — automated in the
      GitHub Actions workflow above (first successful run still to be
      confirmed in the Actions tab; the workflow has not been run yet)
- [ ] Privacy Policy link added inside the app's About panel (needs the live policy URL)
- [ ] Privacy policy hosted (GitHub Pages once the repo is public) and URL verified loading
- [ ] App icon 512×512 opaque PNG (convert the prepared artwork in
      `play-store/assets/`), feature graphic 1024×500, 2–8 screenshots (1080×1920)
- [ ] First AAB built via the workflow (targetSdk 36, merged manifest
      audited in CI: CAMERA only) — unsigned until step 6 below is done
- [ ] Debug APK from the workflow installed and camera flow tested on a **real Android phone**
      (front camera, True View, capture, save, share, permission deny path)

## 👤 Only Arpit can do these (money, identity, accounts — in order)
1. [ ] **Choose and confirm the Google account** for the Play developer account.
       ⚠️ Identity gate: the account chosen owns the app forever (ownership
       cannot be transferred). State the exact Google account/email in chat and
       get his explicit confirmation before registering anything under it.
2. [ ] **Choose account type: Personal (recommended to start) or Organization.**
       Personal = his government ID; Organization = Zapphire's D-U-N-S +
       company documents and slower verification. Note: a NEW personal account
       triggers the 12-tester / 14-day closed test (step 7); an organization
       account does not have that personal-account gate.
3. [ ] **Register at play.google.com/console and pay the US$25 one-time fee**
       with his own card in his legal name (no prepaid cards).
4. [ ] **Complete identity verification himself** (government ID + phone;
       plus Android-device verification via the Play Console app for personal
       accounts). Never share ID documents or OTPs with the agent for this.
5. [ ] **Decide the permanent package ID** (suggestion in PACKAGING.md) and the
       public developer name + public support email shown on the listing.
6. [ ] **Create the upload keystore himself when the build is ready**, and
       store the keystore file + passwords in his own password manager /
       vault, backed up twice. This key signs every future update. Then add
       the GitHub Secrets himself (repo Settings → Secrets and variables →
       Actions): `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`,
       `KEY_PASSWORD` — only after that can the workflow's release build be
       wired to sign the AAB. The agent must never generate, hold, or see
       this keystore or its passwords.
7. [ ] **If Personal account: recruit 12+ testers** (friends/family emails or a
       Google Group), keep them opted in for **14 continuous days**, then apply
       for production access in Play Console and answer Google's questions.
8. [ ] **Final approval of the exact listing + declarations** in Play Console
       before pressing Submit for review (agent prepares everything; the
       submit click and legal declarations are his).

## ⏱️ Realistic timeline once the account exists
Build + assets: days. Account verification: typically a few days (Google's
timings vary). Closed test (personal accounts): minimum 14 days by rule.
Play review after production application: variable, days to weeks.
Nothing about this timeline is in our control except the build.
