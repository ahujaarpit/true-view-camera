# Google Play publishing requirements — researched 9 Dec 2026

All facts below were checked on 9 Dec 2026 against Google's own Play Console Help
(support.google.com/googleplay/android-developer) unless marked otherwise.
Policy pages change; re-check each one in Play Console at submission time.

## 1. Developer account — $25, one time
- Register in Play Console, accept the Developer Distribution Agreement, pay a
  **US$25 one-time registration fee** (Mastercard / Visa / Amex; Discover US only;
  Visa Electron outside US only; **prepaid cards not accepted**).
- Choose account type: **Personal** or **Organization**. This choice is effectively
  permanent for the account.
- Source: "Get started with Play Console",
  https://support.google.com/googleplay/android-developer/answer/6112435

## 2. Identity verification — mandatory for everyone
- Google may ask for a **valid government ID and a credit card, both under your
  legal name**; if the information is invalid, the registration fee is not refunded.
- Organization accounts additionally need a **D-U-N-S number** and organisation
  verification. Personal accounts verify personal identity + phone.
- Source: same page as above (Step 5).

## 3. NEW personal accounts: closed testing gate — STILL APPLIES (verified)
- Personal accounts **created after 13 Nov 2023** must run a **closed test with at
  least 12 testers opted in continuously for at least 14 days**, then **apply for
  production access** and answer questions about the app and the test.
- Production and Pre-registration stay disabled until this is met.
- (The requirement was originally 20 testers; Google reduced it to 12 in Dec 2024.)
- New personal accounts must also **verify access to an Android device** using the
  Play Console mobile app before the app can go live.
- Organization accounts are not subject to this personal-account testing gate.
- Source: "App testing requirements for new personal developer accounts",
  https://support.google.com/googleplay/android-developer/answer/14151465

## 4. Format: Android App Bundle (AAB) — APK is not accepted for new apps
- New apps must be uploaded as a signed **Android App Bundle (.aab)**; Play
  generates device-specific APKs from it. New apps use **Play App Signing**: you
  sign uploads with your own upload key; Google holds the app signing key.
- AAB has been mandatory for new apps since Aug 2021. (Long-standing rule;
  corroborated by multiple current publishing guides — treat the AAB-only rule as
  settled, and Play Console enforces it at upload.)

## 5. Target API level — API 36 (Android 16) for a new app submitted now
- From **31 Aug 2026**: "New apps and app updates must target Android 16
  (API level 36) or higher." The previous bar (API 35, from 31 Aug 2025) no longer
  passes for a new submission in Dec 2026.
- Source (read in full 9 Dec 2026): "Target API level requirements for Google
  Play apps", https://support.google.com/googleplay/android-developer/answer/11926878
- Build consequence: `targetSdk = 36`, `compileSdk = 36`. minSdk is our choice
  (see PACKAGING.md — 24 recommended).

## 6. Privacy policy — required for ALL apps, even ones that collect nothing
- Every app must post a privacy policy **link in Play Console** AND a privacy
  policy **link or text within the app itself**.
- Even developers whose apps collect **no** user data must complete the Data
  safety form and provide a privacy policy link stating that.
- The developer named in the store listing must appear in the privacy policy, or
  the app must be named in it. Ours names both (see PRIVACY_POLICY.md).
- Sources: "User Data" policy,
  https://support.google.com/googleplay/android-developer/answer/10144311 and
  "Provide information for Google Play's Data safety section",
  https://support.google.com/googleplay/android-developer/answer/10787469

## 7. Data safety section — mandatory form for every app
- All developers must complete the Data safety form in Play Console (App content),
  covering data collected/shared **including by any SDKs** in the app. It must
  match the privacy policy. Our completed answers: DATA_SAFETY.md (no data
  collected, no data shared — true for this app and for the wrapper as specified).
- Source: https://support.google.com/googleplay/android-developer/answer/10787469

## 8. CAMERA permission — what the rules actually are
Policy: "Permissions and APIs that Access Sensitive Information",
https://support.google.com/googleplay/android-developer/answer/9888170
- You may **only** request permissions necessary to implement **current features
  promoted in your store listing**; never for undisclosed/unimplemented purposes;
  personal/sensitive data accessed this way may **never be sold**.
- Request permissions **incrementally, in context**, so the user understands why.
  This app does exactly that (Android runtime prompt when the camera opens).
- **CAMERA is NOT one of Play's "restricted permissions"** that require a Play
  Console Permissions Declaration Form (those are e.g. SMS/Call Log, background
  location, READ_MEDIA_IMAGES/VIDEO broad access, All Files Access,
  QUERY_ALL_PACKAGES, Accessibility). **No separate declaration form exists for
  CAMERA.** What CAMERA does require: it must be core functionality (here it is
  the entire app), declared in the Data safety / privacy disclosures as camera
  use, and justified in the listing — all covered in this pack.
  (This point is an inference from the restricted-permissions list on the policy
  page, which does not include CAMERA — flagged as such; Play Console will show
  any form it requires for the uploaded build, which is the final check.)
- Traps to avoid in the wrapper build (each would create extra review burden):
  do NOT declare RECORD_AUDIO (this app never records audio — its getUserMedia
  call requests video only), READ_MEDIA_IMAGES / READ_MEDIA_VIDEO, storage, or
  location. Some WebView templates add these by default; they must be removed
  from the merged manifest.
- Photos: the app processes the camera feed on-device and only creates a photo
  when the user taps the shutter; saving/sharing is user-initiated via the
  system. No background camera use, ever.

## 9. Content rating — IARC questionnaire, mandatory
- Every app must complete the content-rating questionnaire in Play Console
  (run by IARC); unrated apps may be removed. Expected answers for this app:
  CONTENT_RATING.md (expected outcome: Everyone / 3+ in most systems — the
  rating is assigned by IARC from the answers, not chosen by us).

## 10. Other App content declarations this app will face
- Ads declaration: **contains no ads** (true).
- App access: all functionality available without any login/special access.
- Target audience: 18+ recommended (see CONTENT_RATING.md for why not under-13 —
  choosing child audiences triggers the Families policy and extra requirements).
- News app: No. Government app: No. Health apps declaration: the app makes no
  health claims (position it as a camera/utility, not a medical/physio tool, in
  the listing — the listing copy in this pack is written that way).
- Advertising ID: the wrapper as specified contains no ad SDK and does not use
  the Advertising ID — declare accordingly (re-check the form's exact wording at
  submission).

## 11. Store listing asset specs (needed before submission)
- App icon: 512×512 PNG, 32-bit, opaque (no transparency).
- Feature graphic: 1024×500 PNG/JPG.
- Phone screenshots: minimum 2, up to 8 (1080×1920 portrait recommended).
- These still need to be produced — see CHECKLIST.md. NOT yet prepared.
