# Caligula 1.0.0 release checklist

## Done in this zip
- My Foods: a **+** button on each of your foods logs one serving to today (respects your day-rollover hour). The "logged N times" count updates right away, and the entry shows on Today, where it can be edited or deleted.
- Typecheck, lint, tests (11/11) and the network check all pass.
- Fixed typecheck: added `@types/node` (dev only, never shipped).
- Pinned `react` 19.1.0, `react-native` 0.81.5 and `react-native-svg` 15.12.1 to the versions Expo SDK 54 expects. expo-doctor is now clean, apart from two checks that need the internet.
- Added `package-lock.json` so EAS installs the same versions.
- Config checked: bundle ID and package `com.paxiimus.caligula`, version 1.0.0, build numbers set by EAS. Production and preview builds block INTERNET, storage and media permissions. Camera and photo prompts are written. `ITSAppUsesNonExemptEncryption: false` is set.
- Icons: the 1024×1024 icon has no transparency (Apple requires this). The adaptive icon, the splash icon, the 512 Play icon and the 1024×500 feature graphic are all present at the right sizes.

## Blockers to fix before you build
1. **The food database is empty** (`src/data/foods.json` is `[]`). I couldn't download CoFID from here. Download it from GOV.UK and run `npm run build:food-db -- CoFID.xlsx`. Otherwise the store listing's food database claim is untrue.
2. **No EAS project ID.** Run `eas login` and `eas init`, then paste the ID into `EAS_PROJECT_ID` in `app.config.ts`.
3. **Privacy site.** Make sure https://caligula.paxiimus.com/#privacy loads (GitHub Pages from `/docs` plus the DNS CNAME). Both stores need this URL.

## Google Play (only you can do these)
- Run `npm i`, then `npm run build:apk`, and do the airplane-mode test pass in RELEASE.md. That pass now includes the new + button.
- `npm run build:aab`, then create the app in Play Console and fill in the listing, Data safety and App content forms from `store/play-listing.md`.
- Take phone screenshots, at least 2.
- Set up a service account JSON key and upload it with `eas credentials -p android`. Then run `npm run submit:internal`.
- **Personal account created after 13 Nov 2023:** Google requires a closed test with 12 opted-in testers for 14 days before production. If that applies to you, today's realistic goal is internal or closed testing, not public release.

## Apple App Store (only you can do these)
- Apple Developer Program membership ($99/year). Create the App Store Connect app `Caligula: Calorie Counter` with bundle ID `com.paxiimus.caligula`.
- `eas build -p ios --profile production`, then `eas submit -p ios --latest`. Afterwards, add `ascAppId` to `eas.json`.
- App Privacy: Data Not Collected. Privacy policy URL as above. Age rating questionnaire. Category Health & Fitness.
- iPhone screenshots (6.9" size is required). Tablet support is off, so no iPad screenshots are needed.
- Fill in review notes: no login is needed, and all data stays on the device.
