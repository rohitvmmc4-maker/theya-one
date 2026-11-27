# Theya Wellness – Android app

## Get the APK from GitHub
1. Create a new repository (branch `main`).
2. Unzip, then upload everything *inside* the folder to the repository root.
3. Check that `.github/workflows/build-apk.yml` is there. Hidden folders are often skipped:
   if missing, use Add file > Create new file, type that path, and paste the contents.
4. Open the Actions tab > Build APK > Run workflow.
5. When it turns green, open the run and download `TheyaWellness-apk`. Unzip it and install the APK
   (allow "Install unknown apps").

## Edit
All screens, links and phone numbers are in `app/src/main/assets/index.html`.

## Before public release
- This is a test (debug) build. Uninstall the old version before installing a new build.
- Play Store needs a signed release bundle and a privacy policy.
