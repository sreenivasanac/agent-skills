---
name: macos-app
description: Checklist and known traps for building, signing, testing, shipping and launching a native macOS app (Swift, AppKit or SwiftUI, menu bar apps, apps that need Accessibility, Screen Recording or other privacy permissions, keychain secrets, Sparkle updates, notarized direct downloads, Mac App Store questions, a landing site and a launch on Mac app directories). Use when starting a new Mac app, when adding permissions, signing, release or update code to one, when a rebuilt app loses its permission grant or keeps raising keychain prompts, and before a Mac app's first release or launch.
---

# Building a Mac app

Lessons from shipping a menu bar app from first commit to a notarized, auto-updating release and a paid directory launch. Each item is a trap that cost time once. Read the phase you are in before starting it.

## 1. Decide distribution first

The choice changes the code you can write, so settle it before the first feature.

- **Mac App Store** needs the App Sandbox. The sandbox blocks control of other apps through Accessibility, and review guideline 2.5.1 rejects private frameworks (SkyLight, CoreDisplay, `_AX…` calls). A window manager, automation tool, focus monitor that reads other apps, or anything that moves windows between Spaces cannot go there. Check this against the feature list on day one.
- **Direct download, notarized** (Developer ID) is the route for those apps. It needs a paid Apple Developer Program membership under the maker's own team, a "Developer ID Application" certificate in the login keychain, the hardened runtime and `notarytool`.
- **Direct download, not notarized** works for a first test release, but every user meets a Gatekeeper warning and must right-click → Open or allow it in System Settings. The site and README then need install notes. Move to notarized before any public launch.
- Ask the owner which Apple team to use. Never assume an employer's team.

## 2. Project setup

- A Swift Package plus a build script that assembles the `.app` bundle works and keeps the repo small; Xcode is optional. The script writes `Info.plist`, copies resources and frameworks, signs and installs.
- Menu bar app with no Dock icon: `LSUIElement = true` in `Info.plist`.
- Set `LSMinimumSystemVersion` to what you test on (macOS 14 was a reasonable floor in 2026).
- Keep the app name, bundle id, version, site URL and repo URL as constants at the top of the build script and in one Swift config file, and note that the two must stay in sync.
- Give the app hidden CLI modes (`--dump`, `--save NAME`, `--show Pane`, `--shot file.png`) from the start. They make automated tests and screenshots possible later (section 4).
- Universal binary for release: `swift build -c release --arch arm64 --arch x86_64`, then confirm with `lipo -archs`.

## 3. Signing, permissions and the keychain

- **Privacy grants (Accessibility, Screen Recording, Input Monitoring) are tied to the code signature.** Ad hoc signing (`codesign -s -`) gives each build a new identity, so the user re-grants after every rebuild. Sign development builds with a stable identity: a self-signed code-signing certificate in the login keychain is enough. The build script should pick a Developer ID certificate if present, else the first code-signing identity, else ad hoc.
- **Hardened runtime only with a Developer ID.** With the hardened runtime on, the app loads only libraries signed by the same team. A self-signed or ad hoc build has no team, so it refuses its own embedded framework (Sparkle) and does not launch. Add `--options runtime --timestamp` only when signing with Developer ID.
- **Sign inside out**: nested helpers and XPC services, then the framework, then the app. Pass `--preserve-metadata=entitlements` where the framework's docs say so.
- **Every `codesign` call can raise a keychain prompt** for the signing key until the owner clicks "Always Allow". A build that signs six items means six prompts. Batch builds and warn the owner before one; end users never see these.
- **Keychain items pin the binary.** An item created by one build is readable without a prompt only by that signature. With a self-signed app, each rebuild makes macOS ask for the login keychain password the first time the app reads the secret. So:
  - never read a secret at launch or to draw UI; check presence with an attributes-only query (`kSecReturnAttributes`, no `kSecReturnData`), which raises no prompt;
  - let the app create its own items (for example a `--store-key` CLI mode reading an environment variable). An item added with the `security` CLI belongs to `security`, and the app gets a prompt for it;
  - agents must never answer keychain or permission dialogs for the owner.
- Keep API keys in the keychain, never in a file in the app or repo.
- Installing a LaunchAgent or other system-wide change is the owner's step; give the exact command.

## 4. Testing on a real Mac

- **Test through the installed bundle**, not the `.build` binary: grants and keychain access belong to the bundle. `open -W -n -a App --args --dump --out /tmp/x.json`.
- `open -W` waits forever if the app stops on a dialog. Wrap every run in a watchdog with a timeout.
- **Back up the owner's real data** (profiles, settings in `~/Library/Application Support/<App>/`) before any test that writes, and restore it afterwards, even on failure.
- Write one live test script that drives a harmless app (TextEdit) through the real feature, asserts the result and restores state. Run it before each release.
- Private APIs and undocumented behaviour (Spaces, window ids, display info) can change in any macOS update. Record which macOS version you verified them on, and re-verify after an OS upgrade.
- Real hardware lies. A monitor can report a placeholder serial number (`0x01010101`), so two of the same model look identical; the CoreGraphics display UUID is the persistent id macOS uses. Apps differ in what they expose through Accessibility (Electron leaves `AXDocument` empty; some apps report a minimized window as `AXDialog`). Test with several real apps.
- Computer-use agents may not be able to drive a menu bar app; the CLI modes are the reliable test path.
- Before release, check a cold start: count the password, keychain and permission prompts a new user sees, and remove every one that is not a one-time grant.
- State in the report what was not tested (real display plug and unplug, launch at login, Intel, a second Mac's download and Gatekeeper flow).

## 5. Screenshots

- Use demo data. Swap a demo data file in, capture, restore the real one.
- Capture one window with `screencapture -l <windowID>`, or render a view offscreen to PNG from a `--shot` CLI mode.
- Capture only while the app is in front (`lsappinfo front`), or windows come out greyed as inactive.
- An open menu bar menu usually cannot be captured this way (it reports off-screen coordinates); draw or describe it instead.

## 6. Release

- **Zip with `ditto -c -k --norsrc --noextattr --keepParent App.app App.zip`.** Plain `zip` breaks framework symlinks. Without `--noextattr`, other unarchivers leave `._name` files inside the framework and macOS rejects the app as damaged.
- Notarize: one-time `xcrun notarytool store-credentials <profile> --apple-id … --team-id …` (app-specific password, stored in the keychain), then `notarytool submit App.zip --keychain-profile <profile> --wait`, `xcrun stapler staple App.app`, and zip again so the stapled ticket ships (first launch then works offline).
- **Verify the archive the way a stranger gets it**: unzip into a temp folder, `codesign --verify --deep --strict`, `spctl --assess --type execute -v`. Then download the real release asset on a clean account or second Mac and open it by double-click.
- Use one asset name for every version (`App.zip`) so `github.com/<owner>/<repo>/releases/latest/download/App.zip` never changes on the site and README.
- Release order: bump the version, write release notes, build and notarize, commit, push, create the GitHub release with the asset, then deploy the site. The update feed must not go live before the asset it points to exists.

## 7. Updates (Sparkle)

- Add Sparkle as a Swift Package dependency and embed `Sparkle.framework` in `Contents/Frameworks`.
- Create the EdDSA key pair once with Sparkle's `generate_keys`. The private key stays in the release Mac's keychain; the public key goes into `Info.plist` (`SUPublicEDKey`) with `SUFeedURL`.
- The build script can write `appcast.xml` on each notarized release with `sign_update`, the versioned release asset URL as the enclosure, and release notes as HTML.
- Host the appcast on the product site, deployed after the release asset exists.

## 8. Privacy and support

- Store as little as possible and say exactly what in a privacy page that matches the code. Update the privacy and terms pages in the same change whenever what the app stores or sends changes, including third-party assets on the website (fonts, badges, analytics).
- Support without telemetry: "Report Bug" opens a prefilled GitHub issue, "Send Feedback" opens mail, "Copy Diagnostics" puts details on the clipboard for the user to paste.
- An About pane with the maker's links and the licence. Add a `LICENSE` file to the repo; don't assume one exists.

## 9. Website

- One static page is enough: what it does, a screenshot, one download button, a comparison with the known alternatives, install notes, privacy and terms pages.
- Most visitors from social posts arrive on a phone, where they cannot install a Mac app. The page should still sell it on a phone and give them a way to come back on the Mac (the repo link, a clear "for Mac" line).
- Count download clicks as an analytics event, and read GitHub's release asset `download_count` through the API; the two together show where installs come from.
- The README carries the same live links at the top, screenshots, a comparison and install notes.

## 10. Launch

- Directories such as MacPip have a submission coach. What made its checks pass:
  - a one-line tagline that contains the main keyword (for a window tool, "window");
  - a Google title "App for Mac: one line" within 65 characters;
  - a description with one feature per "- " line;
  - at least three FAQ entries (offline use, privacy, supported Macs, free trial, why a permission is needed);
  - the right primary category plus secondary ones, minimum macOS, native or not, works offline, languages, pricing;
  - the named alternatives the app replaces;
  - the maker's name and social handle, and a reviewer download link;
  - a real app screenshot as the main image, not the social card.
- Put the directory's badge on the site and in the README as a followed, visible link. Some directories give extra placement for it, and their checker looks for the link.
- Launch days run on the directory's time zone; note when the launch opens locally.
- Paid featured slots are the maker's own checkout; agents prepare the listing, the owner pays.
- Post on LinkedIn and X with a short demo, then read analytics after a day by source and device. In this launch, social posts brought single-digit visitors and most were on phones, so the directory launch and search matter more than the posts.
