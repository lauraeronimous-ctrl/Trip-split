# Mezzo

Split trip costs with friends. No accounts, just share the link.

- Add expenses, split evenly or by custom amounts
- Itemize a bill (with tax and tip), or scan a receipt
- Add expenses in US dollars, euros or Mexican pesos (live exchange rates), and view totals in any of them
- Share a trip summary or download it as a spreadsheet
- See who owes who, and whose card should go down next
- Install it on your phone: Safari → Share → Add to Home Screen

One file, `index.html`, with a Supabase backend.

## iPhone app (App Store)

The same `index.html` is wrapped as a native iPhone app with Capacitor. In the app it adds the native camera for receipt scans, the iOS share sheet for invites and haptic taps. The web version on GitHub Pages works as before.

**No Mac needed:** the Actions tab has a "Build iPhone app" workflow that builds on GitHub's Macs and uploads to TestFlight. It needs these repo secrets: `APPLE_TEAM_ID`, `APPSTORE_KEY_ID`, `APPSTORE_ISSUER_ID`, `APPSTORE_KEY_P8` (App Store Connect API key, Admin role).

Or build locally on a Mac with Xcode (needs ~40GB free) and an Apple Developer account ($99/year).

```
npm install
npm run ios        # copies index.html into the app and opens Xcode
```

In Xcode: choose your team under Signing & Capabilities, then Product → Archive → Distribute to App Store Connect.

- App ID: `com.lauraeronimous.mezzo`
- Icon source: `assets/icon.png` (regenerate with `npx @capacitor/assets generate --ios`)
