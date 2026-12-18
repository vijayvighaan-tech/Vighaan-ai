VIGHAAN AI — JARVIS EDITION (PWA starter)

Files:
- index.html: prototype interface
- manifest.webmanifest: installable app metadata
- sw.js: basic offline shell cache
- icons/: app icon assets

To test on iPhone:
1. Host this folder on an HTTPS static host.
2. Open the hosted URL in Safari.
3. Tap Share -> Add to Home Screen.

Important:
- This is a front-end prototype, not a live AI service.
- Gmail is not connected inside this standalone prototype yet.
- Voice input depends on iOS/browser support and microphone permission.
- Do not place Gmail passwords, API keys, or secrets in front-end files.
- A secure backend and explicit OAuth consent are required for Gmail integration.
