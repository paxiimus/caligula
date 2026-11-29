# Caligula 1.0.0 store submission kit

Everything except screenshots. The images are in `store-assets/` next to this file.

| File | Use |
| --- | --- |
| `store-assets/app-store-icon-1024.png` | App Store Connect icon. 1024×1024, no transparency. EAS also builds the icon in from `assets/icon.png`. |
| `store-assets/play-icon-512.png` | Play Console app icon. 512×512, 32-bit PNG. |
| `store-assets/play-feature-graphic-1024x500.png` | Play Console feature graphic. 1024×500, no transparency. |

The Android adaptive icon (`assets/adaptive-icon.png`) and the splash image are already in the repo and are built in automatically.

> **Before you paste:** both descriptions mention a built-in UK food database. That is only true once you've run `npm run build:food-db` with the CoFID file. Otherwise, delete that line from both descriptions.

---

## Shared details

- **Name:** `Caligula: Calorie Counter`
- **Category:** Health & Fitness. On Apple, set Food & Drink as the secondary category.
- **Privacy policy URL:** https://caligulaprivacy.paxiimus.com/#privacy
- **Support / website URL:** https://caligulaprivacy.paxiimus.com. The page includes the contact email, which Apple requires on a support page.
- **Contact email:** contact@paxiimus.com
- **Price:** Free, with no in-app purchases.

---

## Apple App Store Connect

**Subtitle** (30):
```
Offline. No account, no ads.
```

**Promotional text** (170):
```
Count calories without giving anything away. No account, no ads, no tracking, and the app never connects to the internet. Your data stays on your phone.
```

**Keywords** (100, comma-separated, no spaces; don't repeat words from the name):
```
tracker,diet,weight,loss,kcal,food,log,offline,private,goal,trend,progress,photo,intake,nutrition
```

**Description** (4,000):
```
Caligula is a calorie counter that keeps everything on your phone.

Tap today's total, type what you ate, done. There is no account to create, no ads, no analytics and no AI, and the app never connects to the internet.

WHAT IT DOES
• Quick add: tap the daily number, type the calories and an optional label
• Log any saved food in one tap with the + in My Foods
• One daily target, or different targets on different days such as training or work days
• Frequent foods fill in from what you log, and usual meals that fit what you have left are suggested
• Search your own foods and a built-in UK food database
• Weight trend, progress and an estimated goal date
• A reminder to lower your targets as you lose weight
• Weekly progress photos with side-by-side compare, stored privately inside the app
• Export and import your data as a file

PRIVACY
Caligula collects nothing. Your data never leaves your device unless you export it yourself. Export regularly if you want a copy.

OPEN SOURCE
Free and open source under the MIT licence: github.com/paxiimus/caligula

Calorie counts, trends and goal dates are estimates, not medical advice.
```

**What's New** (1.0.0):
```
First release. Count calories offline, track weight to an estimated goal date, and keep weekly progress photos. No account, no ads, no tracking.
```

**Copyright:** `2026 Paxiimus`. Change this to your legal name or company.

**App Privacy (nutrition label):** Data Not Collected. Answer "No, we do not collect data from this app."

**Age rating questionnaire:** Answer None or No to every content question, including violence, sexual content, profanity, gambling, horror, drugs, alcohol and tobacco, contests, unrestricted web access and user-generated content. Answer No for medical or treatment information: the app gives calorie estimates, not medical advice. If the questionnaire asks about health or wellness topics, answer Yes, since the app is about weight loss. The rating Apple works out from your answers is fine.

**Export compliance:** handled already. `ITSAppUsesNonExemptEncryption: false` is set in the config, so you won't be asked.

**Content rights:** Answer Yes, the app contains third-party content and you have the rights. The food data is UK CoFID under the Open Government Licence, and the fonts are under the SIL OFL.

**App Review notes:**
```
No account or login. All features work offline and all data stays on the device. Camera/photo access is only used for optional weekly progress photos, stored in the app's private storage. To see data quickly: tap the large number on Today and enter a calorie amount.
```

**Screenshots:** iPhone 6.9" is required, and Apple scales it down for smaller iPhones. iPad screenshots aren't needed because tablet support is off.

---

## Google Play Console

**Short description** (80):
```
Offline calorie counter. No account, no ads, no tracking. Your data stays put.
```

**Full description** (4,000): use the same text as the Apple description above, but change the PRIVACY paragraph to:
```
PRIVACY
Caligula collects nothing. Your data never leaves your device unless you export it yourself. Android backup is turned off for the app, so export regularly if you want a copy.
```

**Release notes:** same as Apple's What's New.

### App content forms

| Form | Answer |
| --- | --- |
| Privacy policy | https://caligulaprivacy.paxiimus.com/#privacy |
| App access | All functionality is available without special access |
| Ads | No |
| Content rating (IARC) | Category "All other app types". Answer No to violence, sexual content, language, controlled substances, gambling, user interaction or sharing, location sharing and digital purchases |
| Target audience | 18 and over, so the app stays out of the Families policy |
| News app | No |
| Health apps | Health and fitness, then Nutrition and Weight Management |
| Financial features | None |
| Government app | No |
| Data safety | Does the app collect or share any required user data types? **No.** The app has no internet permission and sends nothing. |

### Play account note
If your Play developer account is a personal account created after 13 Nov 2023, Google requires a closed test with 12 opted-in testers for 14 days before you can release to production.
