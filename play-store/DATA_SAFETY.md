# Data safety form — exact answers for Play Console

Basis (verified from the app's code, 9 Dec 2026): `index.html` makes **no network
requests at all** (it contains no external URLs), uses **no storage APIs**
(no localStorage / cookies / IndexedDB), **no analytics or third-party SDKs**,
and its only device access is `getUserMedia` with **video only — no audio**.
The camera feed is processed on-device; a photo exists only when the user taps
the shutter, and leaves the app only if the user themselves saves/shares it
through the system. The Android wrapper specified in PACKAGING.md adds no SDKs
and no permissions beyond CAMERA, so these answers stay true for the wrapped
app. **If the wrapper or any SDK changes, these answers must be re-done.**

## Form answers

**Does your app collect or share any of the required user data types?**
→ **No.**

**Data collection:** None. No data type is collected — not location, not
personal info, not photos, not device IDs, nothing. Camera frames are processed
in memory on the device and are never transmitted or stored by the app.

**Data sharing:** None. No data is shared with any third party. There are no
third-party SDKs in the app.

**Photos note (for reviewer questions):** Play's definition of "collection"
means transmitting data off the device. This app never transmits camera data.
A photo the user deliberately saves or shares through Android's system
save/share UI is a user-initiated action, not app collection or sharing.

**Security practices section:**
- Data encrypted in transit: **Not applicable / No data collected** (answer
  "No data collected" path in the form; there is no transmission to encrypt).
- User can request data deletion: **Not applicable** — the app holds no user
  data and has no accounts, so there is nothing to delete. (Account deletion
  requirements do not apply: the app offers no account creation.)

**Privacy policy URL:** required even with zero collection — use the hosted
PRIVACY_POLICY text (see PRIVACY_POLICY.md for hosting options and the exact
URL to confirm once the GitHub repo is public).

## Consistency check (Play compares these three — they must agree)
- [x] This form: no collection, no sharing
- [x] PRIVACY_POLICY.md: says the same, and names the camera use explicitly
- [x] LISTING.md full description: "No data collected or shared" — matches
- [x] App behaviour: matches (no network, no storage, video-only getUserMedia)
