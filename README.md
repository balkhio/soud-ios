# Soud HQ (iOS)

A thin wrapper: the app opens https://hq.soud.net. All screens and data live in the soud-app Worker.

- Change the address or app name: `capacitor.config.json`
- Change the icon: replace `assets/icon-only.png` (1024x1024, no transparency)
- Build: push to GitHub, run the build in Codemagic, download `SoudHQ.ipa`, install with Sideloadly
