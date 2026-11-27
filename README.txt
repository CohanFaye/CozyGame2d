OUR FAMILY HOUSE — ANDROID APK STARTER FILES
===========================================

What is inside this bundle:
1. package.json          — Node & Capacitor v7 dependencies for wrapping the web game.
2. capacitor.config.ts   — Capacitor configuration pointing to the 'www' folder.
3. www/manifest.json     — Web app manifest (optional if you also host as a PWA).
4. .github/workflows/build-apk.yml — GitHub Actions workflow that builds app-debug.apk in the cloud.

What you need to place inside 'www/':
- Copy your game HTML file into 'www/' and name it 'index.html'.

Option A — Build in the cloud with GitHub Actions (no local Android SDK needed):
1. Create a new repository on GitHub and upload these files + your www/index.html.
2. Go to the Actions tab and run "Build Android Debug APK" (or push to 'main').
3. Download 'app-debug.apk' from the workflow artifact once it finishes.

Option B — Build locally via terminal / Linux container:
1. Run: npm install
2. Run: npx cap add android
3. Ensure Android SDK & Gradle are installed, then run:
   cd android && ./gradlew assembleDebug
4. Find your APK at: android/app/build/outputs/apk/debug/app-debug.apk
