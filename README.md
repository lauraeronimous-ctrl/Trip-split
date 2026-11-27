# Trip Split

Split trip costs with friends. No accounts, just share the link.

- Add expenses, split evenly or by custom amounts
- Itemize a bill (with tax and tip), or scan a receipt
- See who owes who, and whose card should go down next
- Install it on your phone: Safari → Share → Add to Home Screen

One file, `index.html`, with a Supabase backend.

## iPhone app (App Store)

The same `index.html` is wrapped as a native iPhone app with Capacitor. In the app it adds the native camera for receipt scans, the iOS share sheet for invites and haptic taps. The web version on GitHub Pages works as before.

You need a Mac with Xcode and an Apple Developer account ($99/year).

```
npm install
npm run ios        # copies index.html into the app and opens Xcode
```

In Xcode: choose your team under Signing & Capabilities, then Product → Archive → Distribute to App Store Connect.

- App ID: `com.lauraeronimous.tripsplit`
- Icon source: `assets/icon.png` (regenerate with `npx @capacitor/assets generate --ios`)
