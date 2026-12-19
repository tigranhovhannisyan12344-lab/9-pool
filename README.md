# 8-Ball Pool – Android APK via GitHub (no Android Studio needed)

1. Create a free account at github.com and make a new repository (any name, Public or Private).
2. Upload everything in this folder to the repository root. The `.github` folder is hidden: if your
   upload skips it, click Add file > Create new file, type `.github/workflows/android.yml`,
   and paste in the contents of that file.
3. Open the repository's **Actions** tab. The "Build Android APK" job starts by itself
   (or press Run workflow). It takes about 5-8 minutes.
4. When it turns green, open the run and download **8-ball-pool-apk** under Artifacts.
   Unzip it to get `app-debug.apk`.
5. Copy the APK to your Android phone and open it. Allow "Install unknown apps" when asked.

To change the game later, replace `www/index.html` and push again.
The debug APK is for personal use. Google Play needs a signed release build.
