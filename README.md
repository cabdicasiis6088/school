# Maxamed Xaashi School Management Android project

This is a small Android project. You do not need to install Android Studio locally to run the included cloud build.

## Build in GitHub (no 8 GB Android Studio/SDK download)
1. Upload the contents of this folder to a GitHub repository on the `main` branch.
2. Open the repository's **Actions** tab.
3. Select **Build Android APK** and click **Run workflow** (or wait for the push-triggered build).
4. Open the completed workflow run, scroll to **Artifacts**, and download `Maxamed-Xaashi-School-test-APK`.
5. Extract the downloaded artifact ZIP to get `app-debug.apk` for testing on an Android phone.

The generated debug APK is for testing only. Before publishing on APKPure, the app needs a signed release APK and device testing. Firebase is not connected yet.
