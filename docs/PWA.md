# PhoneBox PWA for iPhone — implementation plan

## Goal

Provide an installable iPhone experience launched from Safari's **Add to Home Screen**, without requiring a native iOS app, Xcode, TestFlight or the App Store. The Windows desktop agent remains the source of PC data and actions.

## Existing code

- The panel UI and widgets live in `android/app/src/main/assets/www` and are shared by the Android and experimental iOS shells.
- The experimental iOS shell in `ios/PhoneBox` is a SwiftUI + WKWebView application. Its native bridge keeps the pairing token and certificate pin outside JavaScript.
- The PWA cannot reuse that native bridge or Keychain. Browser storage and browser networking have different security constraints.

## Proposed browser architecture

1. Serve the PWA and the panel from a stable HTTPS origin.
2. Add an installable web manifest, service worker, iPhone home-screen metadata, offline fallback and responsive safe-area styling.
3. Implement browser pairing as a separate flow. Never place a long-lived agent token in a URL, QR payload, JavaScript bundle, or localStorage.
4. Keep the agent API behind a same-origin HTTPS gateway. The gateway must validate a short-lived pairing claim, authenticate each paired device, restrict forwarded paths and methods, and pin/validate the computer identity. Do not expose the agent's unrestricted settings or command APIs.
5. Add a browser capability adapter for the panel. Features supplied by Android/iOS native bridges must be feature-detected and hidden or replaced when Safari has no equivalent.
6. Keep the native iOS app and Android app unchanged while the PWA is developed in its own directory.

## Important networking decision

A PWA hosted on a public HTTPS origin cannot safely call a Windows agent's self-signed HTTPS endpoint directly: certificate trust, CORS and private-network browser restrictions intervene. The production design therefore needs a trusted HTTPS route to the Windows agent (for example, a Tailscale Serve HTTPS endpoint) or another explicitly designed same-origin gateway. Do not work around this by disabling TLS validation, accepting arbitrary certificates, or making the agent's API public.

## Safari capability limits

Safari PWAs can provide an installable full-screen web experience and cache static assets. They cannot reproduce every native PhoneBox feature. In particular, background execution, persistent live streams, system sensors, phone battery data, haptics, volume-key page switching, screen brightness, and unrestricted USB access are unavailable or restricted. The UI must communicate unavailable features honestly and preserve the core PC dashboard and supported touch controls.

## Milestones

- [ ] PWA shell, manifest, icons, service worker and install instructions.
- [ ] Secure browser pairing and same-origin HTTPS gateway design.
- [ ] Safari capability adapter for the shared panel.
- [ ] Windows agent integration and opt-in secure remote access.
- [ ] iPhone Safari testing, offline behavior and security tests.
- [ ] Publish the PWA through a stable HTTPS host and document installation.

## Security acceptance criteria

- No token or secret in the pairing URL, QR code, browser console or localStorage.
- Pairing requires explicit confirmation of the computer identity.
- All browser-to-agent requests use trusted HTTPS.
- The gateway uses a strict endpoint/method allowlist and rejects path traversal.
- Pairing credentials can be revoked from the Windows agent.
- No unauthenticated agent listener is exposed to the public internet.
