# Play Store checklist — who does what

## ✅ Already prepared (in this folder, 9 Dec 2026)
- [x] Listing copy: app name, 76-char short description, full description (LISTING.md)
- [x] Data safety answers, verified against the actual code (DATA_SAFETY.md)
- [x] Content rating expected answers + target audience (CONTENT_RATING.md)
- [x] Privacy policy text + hostable HTML version (PRIVACY_POLICY.md, privacy-policy.html)
- [x] Requirements research with sources (RESEARCH.md)
- [x] Packaging decision + exact build spec (PACKAGING.md)
- [x] Capacitor project scaffold to seed the build (android-scaffold/)

## 🔧 Still to build (developer work, no Arpit input needed except where noted)
- [ ] Capacitor project created from the scaffold; index.html copied in as the web asset
- [ ] Privacy Policy link added inside the app's About panel (needs the live policy URL)
- [ ] Privacy policy hosted (GitHub Pages once the repo is public) and URL verified loading
- [ ] App icon 512×512 opaque PNG, feature graphic 1024×500, 2–8 screenshots (1080×1920)
- [ ] First AAB built (targetSdk 36), merged manifest audited: CAMERA only
- [ ] AAB installed and camera flow tested on a **real Android phone**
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
6. [ ] **Create the upload keystore when the build is ready** (or approve its
       creation), and store the keystore file + passwords in his own password
       manager / vault, backed up twice. This key signs every future update.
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
