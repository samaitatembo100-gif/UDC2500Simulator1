# Build the UDC2500 Simulator using only your Android phone

You do not need Android Studio on your phone. GitHub Actions will compile the project on a cloud computer.

## Part A — Create a GitHub repository
1. Open https://github.com in Chrome and sign in (or create a free account).
2. Tap the + button and choose **New repository**.
3. Name it `UDC2500Simulator`. Choose Private if you prefer, then create it.
4. In the new repository, choose **Add file → Upload files**.
5. Upload the file `UDC2500Simulator-Android-Project.zip` from this package and commit it to the `main` branch.

## Part B — Add the cloud build workflow
1. In your repository, choose **Add file → Create new file**.
2. For the filename, enter exactly: `.github/workflows/android-apk.yml`
3. Paste the workflow below into the editor.
4. Commit the new file to `main`. This commit starts the cloud build.

```yaml
name: Build UDC2500 Simulator APK

on:
  workflow_dispatch:
  push:
    branches: [ main ]

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository
        uses: actions/checkout@v4

      - name: Extract Android project archive
        run: unzip -q UDC2500Simulator-Android-Project.zip -d source

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Set up Android SDK
        uses: android-actions/setup-android@v3

      - name: Install Android SDK packages
        run: |
          yes | sdkmanager --licenses || true
          sdkmanager "platform-tools" "platforms;android-35" "build-tools;35.0.0"

      - name: Set up Gradle 8.9
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Build debug APK
        working-directory: source/UDC2500Simulator
        run: gradle --no-daemon :app:assembleDebug --stacktrace

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: UDC2500-Simulator-debug-APK
          path: source/UDC2500Simulator/app/build/outputs/apk/debug/*.apk
          if-no-files-found: error
          retention-days: 7
```

## Part C — Download the APK
1. Open the repository's **Actions** tab.
2. Open the latest **Build UDC2500 Simulator APK** run.
3. Wait for a green successful result.
4. Scroll to **Artifacts** and download `UDC2500-Simulator-debug-APK`.
5. Extract the downloaded artifact ZIP, then tap `app-debug.apk` to install it.
6. If Android blocks installation, allow your browser or file manager to install unknown apps, then retry.

## Notes
- Internet is needed for upload, dependency downloads, and APK download.
- The cloud runner uses JDK 17 and Gradle 8.9 with the project's original Android Gradle Plugin 8.7.3 and Kotlin 2.0.21. It does not depend on JDK 25 on your phone.
- This creates a debug APK for personal testing. The build is not confirmed until GitHub Actions reports success.
- If it fails, open the run, expand the failed build step, and share the first red error message.
