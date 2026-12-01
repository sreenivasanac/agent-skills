---
name: ios-app
description: Checklist and known traps for building, testing and shipping an iPhone app to the App Store, especially a web app wrapped with Capacitor (also useful for Expo or native Swift). Covers choosing PWA vs Capacitor vs native, project setup, signing without registered devices, notifications and other permissions, offline bundles, Simulator and real-device testing, the Apple Developer Program, App Store Connect setup, TestFlight, screenshots, the App Privacy label, export compliance, App Review questions and rejections (guideline 2.1 information requests, 4.2 minimum functionality), manual or automatic release, and shipping updates. Use when starting an iOS app, before the first App Store submission, when a review comes back with questions, and for every update after launch.
---

# Shipping an iPhone app

Lessons from taking a web app to the App Store as a Capacitor app: first build, a review that came back with questions, approval, release and the first update. Each item is a trap that cost time once. Read the phase you are in before starting it.

## 1. Choose the stack

- **A PWA alone is not on the App Store.** If people should find it in the store, or it needs reliable local notifications, it has to be a native binary.
- **Capacitor** wraps an existing Vite/React (or any static) build. The website and the app ship from one codebase, and native plugins cover notifications, keep-awake and the rest. It is the cheapest route when a web app already exists.
- **Expo / React Native** suits a new app with heavy native UI. **Swift** suits an app that is mostly native features.
- **A wrapped website risks guideline 4.2 (minimum functionality).** Give the app things a website can't do and say so in the review notes: everything bundled and working offline, local notifications, the screen staying on, no login wall. That answer got a wrapped app approved.

## 2. Project setup

- Bundle id, display name, version and minimum iOS live in `capacitor.config.ts` and the Xcode project. Keep one constants file for name, URLs and ids, and note what must stay in sync.
- The App Store name must be unique across the store. Check the name early and have a fallback ("<Name> Guide").
- **Bundle everything.** Text, images and audio inside the app make it work offline and help with 4.2. Fetch nothing at launch that the core flow needs.
- **Switch off the service worker in the native build.** It is useless inside the app shell and can serve stale files after an update. Use a build flag (`pnpm ios` builds without it, then `cap sync`).
- **Anything that checks `location.hostname`** (analytics, "is this production") breaks in the app, whose origin is `capacitor://localhost`. Branch on `Capacitor.isNativePlatform()` and use absolute URLs to your server. The server must allow that origin through CORS.
- Safe areas: pad for the notch and home indicator with `env(safe-area-inset-*)` and check fixed headers, bottom bars and sheets.
- iPhone only and portrait only unless you will test iPad and landscape. Each one you enable needs its own screenshots and review checks.
- Set `ITSAppUsesNonExemptEncryption = NO` in `Info.plist` when the app uses only HTTPS through the system. Then App Store Connect stops asking the export compliance question on every build.

## 3. Permissions and notifications

- **Every permission is a review question and a privacy-label line.** Drop the ones you can design away. Example: sunrise times worked out from the phone's time zone, or from a city the user picks, need no location permission. Removing it also removed a review risk and a privacy answer.
- Ask for notification permission when the user turns reminders on, not at first launch. Handle "denied" with a short line telling them where to allow it in Settings.
- Local notifications need no server and no push certificate. Use them for reminders; reschedule after the app changes the times.
- Keep the screen on with a keep-awake plugin only while the relevant screen is open.

## 4. Testing

- **Simulator first, headless:** build with `xcodebuild -sdk iphonesimulator ... CODE_SIGNING_ALLOWED=NO`, install, launch and screenshot. That is enough to check flows, analytics events and layout.
- **A real iPhone before the first submission.** The Simulator misses safe-area quirks, notification prompts, keep-awake and performance. Use TestFlight (below) when the team has no registered devices.
- Check analytics or any network call from the native build against the server, not only from the website. The origin differs (section 2).
- Before submitting, do a cold start as a new user: count every permission prompt and make sure each one appears only when it is needed.

## 5. Accounts and signing

- **The Apple Developer Program (paid, yearly) is required even for a free app**, for TestFlight and the App Store. Individual enrolment shows the person's legal name as the seller and needs only an Apple ID with two-factor sign-in and an ID document. Organization enrolment shows a company name but needs a registered entity and a D-U-N-S number. Enrolment can take up to two days after payment; certificate errors in Xcode before then usually mean it is not active yet.
- **No registered devices means Xcode cannot make a development profile.** Archive unsigned and let the export step sign for distribution:
  ```bash
  xcodebuild -project App.xcodeproj -scheme App -configuration Release \
    -destination 'generic/platform=iOS' -archivePath build/App.xcarchive \
    CODE_SIGNING_ALLOWED=NO archive
  xcodebuild -exportArchive -archivePath build/App.xcarchive \
    -exportOptionsPlist ExportOptions.plist -exportPath build/upload -allowProvisioningUpdates
  ```
  With `destination: upload` in `ExportOptions.plist`, the export uploads straight to App Store Connect.
- **Raise `CURRENT_PROJECT_VERSION` (build number) before every upload** and `MARKETING_VERSION` for each new release. A duplicate build number is refused after the upload.
- The App Store Connect web session expires often. An agent driving it in a browser should expect to ask the owner to sign in again.

## 6. App Store Connect record

Fill these before the first submission. Each one blocks "Add for Review" until it is done.
- Name, subtitle, categories, description, keywords, promotional text, support URL, marketing URL, copyright.
- **Privacy policy URL:** a real page that matches the code (section 8). Publish it on the web before you submit.
- **Age rating questionnaire,** price, and **availability.** Starting with a few countries avoids extra paperwork: the EU needs trader-status details under the Digital Services Act, and some other countries have their own requirements. Widen availability later from Pricing and Availability.
- **Content Rights** (App Information): answer honestly whether the app shows third-party content (text compiled from books, a voice model, fonts) and confirm you have the rights.
- **App Review information:** contact name, phone and email; "sign-in required" off if there is no account; notes saying how to reach every feature.
- **Release option:** "Manually release" for the first version, so you control launch day. "Automatically release" is fine for small updates.

## 7. Screenshots

- Capture from the running app with demo data: the Simulator at the largest iPhone size, or an offscreen render.
- **The slot's exact pixel size matters.** The slot used here wanted 1206 × 2622, but the Simulator captured 1320 × 2868. Resize to the size the upload slot states rather than trusting the Simulator's native size.
- Screenshots and listing text carry over to the next version. Replace them only when the screens change.

## 8. Privacy label

- **The App Privacy label is app-wide, not per version, and it publishes the moment you save it.** When an update adds data collection, publishing the new label shows it on the live version too. Saying slightly more than the live version collects is allowed; saying less than the new build collects is not. Update the label before you submit the update.
- Self-hosted, cookie-less analytics still counts as collection: Usage Data → Product Interaction. If the analytics server derives a city or region from the IP address, add Location → Coarse Location. Mark both "not linked to the user" and "not used for tracking" only if that is true: no account, no device or advertising id, no data shared with anyone.
- An optional feedback form where the user types an email can count as optional disclosure. Say so in the review notes.
- Keep the privacy page, the label, the review notes and any "no data collected" line in the app saying the same thing. A mismatch is a rejection reason.

## 9. TestFlight

- Builds appear about 10–30 minutes after upload ("Processing"). Internal testers (App Store Connect users) get them at once; external testers need a short beta review.
- Use TestFlight to run the build on a real iPhone while review is pending. Swap a newer build into the submitted version only before review starts.

## 10. App Review

- Each review round took about a day or two, for the first version and for updates. A first version that gets a 2.1 request (below) needs two rounds.
- **Expect a guideline 2.1 "information needed" request** for a niche or wrapped app. It marks the version as rejected, but it is a questionnaire, not a verdict. It asked for:
  1. a screen recording on a **physical** iPhone, starting from launch, through the main flow, showing any account creation or deletion, permissions and purchases;
  2. the app's purpose and audience;
  3. setup steps and the main features;
  4. external services the app uses;
  5. regional differences;
  6. regulated or third-party material and the rights to it.

  Answer each one in the App Review reply with the recording attached. Put the same text in the review notes, and send a fixed build at the same time if you have one.
- Write review notes as if for a stranger: what the app does, how to reach each feature, that no login is needed, what goes over the network and why.
- **After approval with manual release,** nothing is public until someone clicks "Release This Version". Check that it is live with the public lookup API:
  ```bash
  curl -s "https://itunes.apple.com/lookup?id=<app id>&country=<cc>"
  ```
  It returns the live version and its release date.

## 11. Updates

- Every new binary goes through App Review. There is no way to ship code without review.
- Per update: raise the build and marketing versions, build, upload, then create the new version (the "+" next to iOS App). Write "What's New", attach the build once it has processed, update the review notes and the privacy label if data handling changed, choose the release option, then submit.
- Re-record the review video only when the reviewer would see a new flow or a new permission.

## 12. Driving App Store Connect from an agent

- React text areas ignore plain `value =` assignments. Set the value through the native setter, dispatch an `input` event, then click Save, and reload to confirm it stuck.
- Another browser extension (a password manager overlay) can block automation on the page. Ask the owner to close it, and don't navigate away with unsaved edits.
- Radio buttons and checkboxes are more reliable through element refs or label text than through screen coordinates. The layout shifts between visits.
