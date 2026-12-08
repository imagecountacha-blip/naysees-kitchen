NAYSEE'S KITCHEN — ANDROID APK PREPARATION

The app icons (192x192 and 512x512) use the exact Naysee's Cozy Rainy Kitchen artwork uploaded by the user, resized without changing its design.

IMPORTANT: These files are not an APK yet. To create an Android APK using PWABuilder, the game must first be published at a public HTTPS address.

NEXT STEPS:
1. Sign in at https://github.com/ and create a public repository, for example: naysees-kitchen.
2. Upload ALL files in this folder to the repository root (index.html, manifest.json, sw.js, icon-192.png, icon-512.png).
3. Open Settings > Pages. Under Build and deployment, choose Deploy from a branch; select main and /(root), then Save.
4. Wait for GitHub Pages to publish the site. Open the published HTTPS address and check that the game works.
5. Open https://www.pwabuilder.com/ and enter the published HTTPS address.
6. Follow PWABuilder's Android package flow. Review package details and signing options; generate the APK/AAB if offered.
7. Install the APK on your Android phone. Android may ask you to allow installation from the browser or file manager you used. Only install an APK you generated yourself and trust.

NOTES:
- PWABuilder's interface and available Android output options may change.
- A release APK may require signing. Keep the signing key/private key safe.
- This is still a prototype game, not a finished commercial game.
- The current game saves progress in browser local storage. Data may not automatically transfer between different browsers or app packages.
