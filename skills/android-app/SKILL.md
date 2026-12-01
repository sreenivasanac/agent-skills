---
name: android-app
description: Checklist and known traps for building, testing and shipping an Android app on Google Play, especially a web app wrapped with Capacitor (also useful for Expo or native Kotlin). Covers choosing PWA vs Capacitor vs native, project setup, the upload keystore and Play App Signing, notifications and exact-alarm permissions, offline bundles, emulator and real-device testing, the Play developer account (personal vs organization), the 12-tester 14-day closed test, managing tester lists, the store listing and graphics, Data safety, content rating and declarations, review times, and shipping updates. Use when starting an Android app, before the first Play upload, when inviting testers, and for every update after launch.
---

# Shipping an Android app

Lessons from taking a web app to Google Play as a Capacitor app on a new personal developer account: first bundle, closed test with about 90 testers, Data safety, and the first update. Each item is a trap that cost time once. Read the phase you are in before starting it.

## 1. Choose the stack

- **A PWA can be installed from Chrome but is not in the Play Store.** People searching Play won't find it, and its reminders are unreliable. For either, ship a native binary.
- **Capacitor** wraps an existing static web build, so the website, iOS and Android ship from one codebase. Native plugins cover local notifications and keep-awake. It is the cheapest route when a web app already exists.
- **Expo / React Native** suits a new app with heavy native UI; **Kotlin** suits an app that is mostly native features.

## 2. Project setup

- Package name, app name and version live in `capacitor.config.ts`, `android/app/build.gradle` (`applicationId`, `versionCode`, `versionName`) and `android/variables.gradle` (`minSdkVersion`, `targetSdkVersion`). Keep the shared values in one constants file and note what must stay in sync with iOS.
- **Target the API level Play currently requires** (check Play's target API policy before each upload; new apps and updates are refused below it). A `minSdkVersion` around 24 (Android 7) covers nearly every phone in use.
- Build with a current JDK set explicitly (`JAVA_HOME`) and `ANDROID_HOME` pointing at the SDK. Gradle picks up whatever is on `PATH` otherwise.
- **Bundle everything** (text, images, audio) so the app works offline.
- **Switch off the service worker in the native build.** Inside the app shell it can serve stale files after an update.
- **Anything that checks `location.hostname`** (analytics, "is this production") breaks in the app. Branch on `Capacitor.isNativePlatform()`, use absolute URLs to your server, and allow the app's origin through CORS on that server.
- Keep the app portrait-only unless you will test landscape and tablets.

## 3. Permissions and notifications

- **Every permission shows on the listing and may need a declaration.** Design them away where you can. Example: work sunrise out from the time zone, or from a city the user picks, instead of asking for location.
- Android 13 and later need `POST_NOTIFICATIONS` at run time. Ask when the user turns reminders on, and handle "denied" with a line telling them where to allow it.
- **Exact alarms need a special permission.** Play restricts `SCHEDULE_EXACT_ALARM` / `USE_EXACT_ALARM` to alarm-clock and calendar apps, and users must grant it by hand. For daily reminders, schedule inexact alarms and remove the permission the notifications plugin adds:
  ```xml
  <uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM" tools:node="remove" />
  ```
  Reminders then arrive a few minutes late. Say so in the app rather than chasing exactness.
- Reschedule notifications after a reboot (`RECEIVE_BOOT_COMPLETED`, usually handled by the plugin).
- Check the final merged manifest after a build. Plugins add permissions you never asked for.

## 4. Signing

- **Play App Signing holds the real app key; you sign uploads with an upload key.** Create the upload keystore once with `keytool`, keep the keystore file and a `keystore.properties` with its passwords on the build machine only, and add both to `.gitignore`. Back them up. If the upload key is lost, Play can reset it, but that takes a support request and days.
- `./gradlew bundleRelease` makes the signed `.aab` for Play; `./gradlew assembleDebug` makes an `.apk` for the emulator.
- **A build installed from the computer and the Play build are signed with different keys.** Play cannot update over a sideloaded copy and keeps opening the old one. Uninstall the sideloaded app before testing the Play version on the same device.
- **Raise `versionCode` before every upload.** Play refuses a code it has already seen, even from a discarded release.
- The "no deobfuscation file" warning on upload is harmless when the code isn't minified with R8/ProGuard.

## 5. Testing

- **Emulator first:** create an AVD (a recent Pixel image), install with `adb install -r`, and drive it with `adb shell`. Check reminders, notification taps opening the right screen, and analytics events reaching the server.
- **When a phone is plugged in by USB, `adb` may pick the phone.** Always target the device: `adb -s emulator-5554 …`. An install meant for the emulator once went to the owner's phone.
- Test on a real phone before inviting testers: notification permission prompts, keep-awake, back-button behaviour and performance differ from the emulator.
- Before the closed test opens, do a cold start as a new user and count the permission prompts.

## 6. Play developer account

- **Personal account:** a one-time registration fee, legal name and address from the payments profile, and ID verification. No company or D-U-N-S number is needed. The developer's legal name is shown on the listing.
- **Organization account:** shows a company name and skips the closed-test rule below, but needs a registered entity and a D-U-N-S number.
- **New personal accounts must run a closed test with at least 12 testers who stay opted in for 14 days in a row** before applying for production access. Production access is then a separate Google review. Plan launch dates around this; it can't be shortened.

## 7. Closed testing and testers

- Create the closed track, a tester **email list**, and set a feedback URL or email.
- **Each tester address must be the email of a Google account,** the one signed in to the Play Store on their phone. Work addresses and Outlook addresses usually fail silently: the person is "invited" but can't install. Ask for a Gmail address up front.
- Being on the list is not enough. Each tester must open the **opt-in link** (Testers tab → "Join on Android" / "Join on the web") while signed in with that account, accept, then install from Play. Put the link and these steps in the invite email.
- The list editor refuses addresses that are already on it. Before adding someone, check whether they are already there.
- **Invite emails:** a new sending domain is often throttled by Gmail for hours; mail from an established personal account arrives faster. Several large image attachments slow delivery further. Keep a log of who was sent what, so a later "did everyone get it?" check is a diff, not a guess.
- A sign-up form (name, phone type, Google account email, consent to contact) feeds both the tester list and the invites. Expect typos and blank emails; follow those up by phone.

## 8. Store listing

- App name, short description (80 characters), full description, app icon 512 × 512, **feature graphic 1024 × 500**, at least two phone screenshots from the running app with demo data, category, contact email and website.
- **Privacy policy URL:** required. A real page that matches the code.
- **Content rating:** the IARC questionnaire. Accepting its terms is part of the form.
- **App content declarations:** ads, sign-in/app access (say no login is needed), advertising ID, government, financial and health features, and target audience. A general-audience app lands at 13+. The under-13 options are often greyed out unless you opt into the Families policy.

## 9. Data safety

- Self-hosted analytics with no cookies is still "collected": App activity → App interactions. If the server derives a city or region from the IP, add Location → Approximate location.
- For each type, answer: collected (yes), shared (no, if only your own server sees it), processed ephemerally, required or optional, and the purpose (Analytics). Also answer encrypted in transit (HTTPS: yes) and account deletion (not applicable without accounts).
- **Update Data safety in the same release that changes data handling.** Submit the form before or together with the new bundle; a mismatch with the declared SDKs or permissions can block review.
- Keep the privacy page, Data safety, the iOS privacy label and any "no data collected" line in the app saying the same thing.

## 10. Review and releases

- Automated checks run within minutes of sending a release for review; then a human review, which Google says usually finishes within 7 days. Closed-test updates in practice cleared in about a day.
- Per update: raise `versionCode` and `versionName`, build the bundle, create a new release on the track, upload, write release notes, update Data safety if needed, then "Send changes for review" (the Publishing overview page lists every pending change).
- Testers get updates through the Play Store like any app. Ask them to update manually if they report an old version.

## 11. Driving Play Console from an agent

- Element refs and text are more reliable than coordinates; the layout shifts between visits and a notifications panel can cover the page.
- **Uploading a large `.aab` through a browser tool** can hit the tool's file-size limit. One workaround: split the file into chunks under the limit, upload each into a hidden file input, join them in page JavaScript, check the SHA-256, then set the joined file on Play's own input with a `DataTransfer`. Fetching from a local server into the Console page fails, because Chrome's Private Network Access blocks it.
- Read counts back after saving (for example the tester list's user count) to confirm a change took.
