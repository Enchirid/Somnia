# SOMNIA APK updates — GitHub Releases

SOMNIA Build 240 changes the in-app update transport from Supabase Storage to public **GitHub Releases** in this existing repository. It does **not** move account, payment, device, or license management away from Supabase.

## Set up your first end-to-end test

1. Open the latest SOMNIA **Build 240 cumulative Android Studio source ZIP** and import its `SOMNIA/` folder. Build `app-debug.apk` in Android Studio, then **manually install Build 240 once** on the phone as a **separate debug app** (`com.enchirid.somnia.debug`); the debug variant does not replace an installed production app (`com.enchirid.somnia`). This initial step is necessary because Build 239 does not know about GitHub downloads.
2. Build a second APK from Build 241 test source (same Android package and signing key). Its Gradle `versionCode` is **241** and `versionName` is **0.17.1**.
3. Go to https://github.com/Enchirid/Somnia/releases/new. Enter **Tag:** `v0.17.1-b241`, **Release title:** `Somnia v0.17.1 — Build 241`, and check **Set as a pre-release** (debug builds only). Rename your compiled APK file to **`Somnia-v0.17.1-b241-debug.apk`** and attach it to the release **before publishing**.
4. After GitHub finishes uploading, publish the prerelease. GitHub computes the APK SHA-256 and reports it through the Releases API. The `SOMNIA APK release metadata audit` workflow will check its tag, filename, channel, size, URL, and digest.
5. On the phone running **Build 240**, open **Settings → Check for updates** and choose to download/install v0.17.1. The app checks GitHub, downloads the asset, verifies file size, SHA-256, Android package name, version code and existing signing identity, and opens Android's installer for your approval.

**Future non-debug releases:** publish a normal (not prerelease) release with tag `vX.Y.Z-bNNN` and APK filename `Somnia-vX.Y.Z-bNNN-release.apk`. Increment `versionCode` every time. To bootstrap an existing production app in place, install a Build 240 **release** APK using exactly the **same production signing certificate** as that app; a debug APK cannot replace it. Future production updates must use that same release signing key. Debug and release channels do not cross-update each other.

**Important:** Public GitHub releases have publicly downloadable APKs. Do not put GitHub personal access tokens or your release signing private key in an app or release. GitHub hosts only APKs; Supabase continues to enforce Somnia's authentication, trials, payments, and device access. An APK being public does not grant a license.

A valid published APK Release must have (a) matching tag, (b) exactly named attached APK, (c) an uploaded asset SHA-256, and (d) newer Android version code. Release notes come from the GitHub Release description. The updater keeps its six-hour automatic-check cache; manual checks bypass that cache.

**Current status:** Build 240 updater source is prepared and policy-tested, but the Android APK must still be compiled and tested on the phone. The repository guide/workflow alone do not create or publish a binary APK. The uploader can use GitHub's Releases web UI without Supabase Storage's 50 MB object limit.

For the user-facing source package and local QA files see `qa/v017_github_updates/` within the Build 240 ZIP.
