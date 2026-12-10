# PhoneBox PWA for iPhone

## Goal
Install the PhoneBox browser experience from Safari's Add to Home Screen without Xcode, TestFlight or the App Store.

## Current implementation status
- [x] Initial responsive PWA shell in `pwa/`.
- [x] Web app manifest, iPhone home-screen metadata, SVG icon and service worker shell cache.
- [ ] Secure browser pairing and same-origin HTTPS gateway.
- [ ] Safari capability adapter for the shared PhoneBox panel.
- [ ] Windows agent integration, revocation and endpoint/method allowlist.
- [ ] iPhone Safari testing and security tests.
- [ ] Publish through a stable HTTPS host and document installation.

The current PWA shell is **not connected to the Windows agent**. It is an installability/UI foundation only. Do not treat its presence as a working remote-control app.

## Security architecture
The native iOS app's bridge keeps the agent token and certificate pin outside JavaScript. A PWA cannot reuse that bridge or Keychain. Browser pairing must be a separate flow; never place a long-lived agent token in a URL, QR payload, JavaScript bundle or localStorage.

The agent's Wi-Fi/Tailscale endpoint uses HTTPS with a self-signed certificate and a token. A normal browser cannot safely trust that certificate by copying a fingerprint into JavaScript. The PWA needs a trusted HTTPS same-origin gateway (for example, a carefully configured Tailscale Serve endpoint plus a local gateway) that authenticates each browser device, validates the agent identity, and forwards only an explicit allowlist of paths and methods. Do not disable TLS validation or expose the unrestricted agent API publicly.

## Safari limits
Safari PWAs can install and cache static assets. They cannot guarantee persistent background execution, native sensors, phone battery access, haptics, volume-key page switching, screen brightness or unrestricted USB access. The interface must clearly mark unavailable features.

## Local preview
Serve this directory over HTTPS for installation testing. Opening `index.html` as a local file does not install a PWA. The service worker requires a secure context (HTTPS, or localhost for local development).
