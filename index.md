# EMV Handbook — Privacy Policy

_Last updated: 2026-05-20_

EMV Handbook ("the app") is a reference and decoder utility for EMV payment-card
data. This policy explains what the app collects, what it does not collect, and
how to remove anything that is collected.

## TL;DR

By default, the app makes **zero network calls** and collects **zero data**.
Three optional features send data to Google services only after you explicitly
turn them on in Settings. Each can be turned off and its data deleted at any time.

## What the app does NOT collect

- No analytics, no advertising identifiers, no Performance Monitoring, no Remote Config.
- No PAN, Track 2, expiry, CVV, cryptograms, or any sensitive cardholder data
  is ever sent off-device. TLV input you paste stays on your device unless you
  opt in to history sync (below), and even then it is scrubbed for cardholder
  data before transit.
- No location, contacts, microphone, camera, or file access.
- The only Android permissions the app declares are `INTERNET` and
  `ACCESS_NETWORK_STATE`, used solely by the opt-in features below.

## What the app collects (only if you opt in)

### 1. Crash reports — opt-in via Settings → "Send crash reports"

If enabled, uncaught exceptions are sent to **Firebase Crashlytics**
(Google LLC, USA) to help diagnose stability issues. Before upload, every
exception is run through a PII scrubber that masks: 12–19 digit PAN runs,
Track 2 data, MMYY/YYMM expiry tokens, AID-shaped hex, and long TLV value
hex strings. Crashlytics receives device model, OS version, app version,
stack trace, and a randomly generated installation ID.

Default: **off**. Toggle in Settings at any time. When off, no crash data leaves the device.

### 2. Sign in with Google — opt-in via Settings → "Sign in with Google to sync history"

If you sign in, the app uses **Firebase Authentication** (Google LLC, USA)
to associate your TLV history with your Google account. Stored: email
address and the Firebase user ID. Sign-in uses Android's Credential
Manager API — no password is ever seen by the app.

Default: **off**. You can sign out at any time. Account deletion (Settings →
Delete account) permanently removes your auth record and all synced history.

### 3. TLV history sync — automatically enabled when signed in

When signed in, parsed TLV strings you save to history are synced to
**Cloud Firestore** (Google LLC, USA) so they appear on your other devices.
Each entry contains the hex string you entered and a timestamp. The
data is scoped to your user ID by Firestore security rules; no other user
can read it. Last-write-wins by server timestamp.

Default: **off** (active only while signed in). Delete individual entries
from the History screen, or delete everything via Settings → Delete account.

## Sub-processor

All three optional features are powered by **Google LLC**, 1600 Amphitheatre
Parkway, Mountain View, CA 94043, USA, acting as data processor under Google's
Firebase Data Processing and Security Terms.

## Children

The app is not directed to children under 13 and does not knowingly collect
data from them.

## Your rights

- **Access / export:** sign in to view all your synced history in the app.
- **Deletion:** Settings → Delete account wipes your Firestore data, then
  your DataStore, then your Firebase Auth record. Crash reports already
  uploaded can be deleted on request via the contact below.
- **Withdraw consent:** toggle any feature off in Settings.

## Changes

Material changes to this policy will be announced in-app and dated above.

## Contact

For data deletion requests or privacy questions:
**sigma.innovationslabs@gmail.com**
