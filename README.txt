MePlayer -> Android APK (no Android Studio)

1. Create a free account at github.com and click New repository (name: meplayer, Public or Private).
2. Upload everything from this folder:
   - Click "uploading an existing file" and drag in: package.json, capacitor.config.json, .gitignore, and the www folder.
   - The hidden .github folder: click Add file > Create new file, type the name
     .github/workflows/build.yml   and paste the contents of that file. Commit.
3. Open the Actions tab. The build starts by itself (or choose "Build MePlayer APK" > Run workflow).
4. Wait ~5-8 minutes until it shows a green check. Open the run, scroll to Artifacts, download MePlayer-APK.
5. Unzip it, send app-debug.apk to your phone, allow "Install unknown apps", install.

To update the app later: replace www/index.html in the repo and the build runs again.
