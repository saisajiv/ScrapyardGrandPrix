# Scrapyard Grand Prix — iOS

Native iOS shell (Swift + WKWebView) with the whole game bundled inside.
Works offline, landscape fullscreen, no internet needed.

- Bundle ID: `com.saisajiv.scrapyardgrandprix`
- Version: 1.0
- Minimum iOS: 15

## Getting the IPA

Pushing this project to GitHub runs the **Build unsigned IPA** workflow
(GitHub Actions, macOS runner). Download `Scrapyard-Grand-Prix-unsigned.ipa`
from the workflow run's Artifacts. You can also run it manually:
repo **Actions** tab → **Build unsigned IPA** → **Run workflow**.

## Important: unsigned means it will not install directly

Apple only lets signed apps install on iPhone/iPad. The IPA from CI is
**unsigned**, so tapping it on the phone will not work. Pick one:

1. **Sideloadly / AltStore (easiest)** — on a computer, sign the IPA with
   your own Apple ID and install to your phone.
   - Free Apple ID: app works for **7 days**, then re-sign/reinstall.
     Max 3 sideloaded apps at a time.
   - Paid Apple Developer account ($99/year): **1 year** validity.
   - Ask a parent before using an Apple ID for this.
2. **Add to Home Screen (no signing at all)** — open
   https://saisajiv.github.io/ScrapyardGrandPrix/ in Safari, tap Share →
   Add to Home Screen. Same game, icon on home screen, no expiry.
3. **App Store / TestFlight** — needs the paid Apple Developer account and
   a signed archive build.

## Building locally (Mac)

Open `ScrapyardGrandPrix.xcodeproj` in Xcode, pick your team under
Signing & Capabilities, and run on your device.
