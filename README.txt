PROJECT ZERO — COLOROS INSTALLABLE WEB APP

IMPORTANT:
This package can be installed as an app-like PWA on ColorOS/Android, but Android
requires the files to be served from a secure HTTPS website (or localhost) before
the browser will offer a proper installable app. Opening index.html directly from
a USB/file manager will still open as a local webpage and will not install a PWA.

INSTALL ON COLOROS:
1. Put the contents of this folder on an HTTPS static web host you control.
2. Open that HTTPS address in Chrome or a compatible browser on your ColorOS phone.
3. Open the browser menu and choose "Install app" or "Add to Home screen".
4. Launch Project Zero from the new home-screen icon.

OFFLINE:
The service worker caches the app shell after the first successful visit. Visit
the app online once before relying on offline launch. Files that the dashboard
stores using browser storage remain browser/app data and are not automatically
synced to the USB drive.

This is a PWA, not a native APK. It does not imitate or bypass Apple Music DRM.
