# Play Store pack — True View Camera

Prepared 9 Dec 2026. **Preparation only: nothing has been submitted to Google
Play, no developer account has been created, and no money has been spent.**

| File | What it is |
|---|---|
| RESEARCH.md | Current Play requirements, verified against Google's own help pages, with sources |
| LISTING.md | Paste-ready store listing (name, short + full description), plus asset specs still needed |
| DATA_SAFETY.md | Exact Data safety form answers (no data collected / shared), tied to the code |
| CONTENT_RATING.md | IARC questionnaire expected answers, target audience, other App content declarations |
| PRIVACY_POLICY.md | Privacy policy text + hosting instructions (URL must exist before submission) |
| privacy-policy.html | The same policy as a standalone page, ready to host (e.g. GitHub Pages) |
| PACKAGING.md | Route decision (Capacitor recommended), build spec (targetSdk 36, CAMERA only), honest VM build assessment |
| CHECKLIST.md | What is done, what is left to build, and the steps only Arpit can do (account, $25, ID, keystore, testers) |
| android-scaffold/ | Capacitor seed files + build notes (not a built app) |

## Bottom line
- The listing, policy, data-safety and rating packs are **done**.
- **No AAB exists yet**: this VM has no Java/Android SDK (checked directly;
  a JDK install attempt's approval timed out and was not retried). Build via
  GitHub Actions on the public repo, or Android Studio on a local machine.
- Biggest schedule item is not technical: a **new personal** Play account must
  run a **closed test with 12+ testers for 14 continuous days** before
  production — verified as still in force (RESEARCH.md §3).
