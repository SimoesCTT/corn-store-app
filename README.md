# Corn Store

A lightweight Android client for the Corn Store index — browse and install FOSS apps.

## Install

### Download an APK

Download the APK attached to a release on the
[Releases page](https://github.com/SimoesCTT/corn-store-app/releases), transfer it to
your Android device if needed, and open it to install (you may need to allow
installing from your browser/file manager). The release workflow attaches a debug APK because the release build type needs the maintainer's local signing keystore, which is not stored in this repository or in CI; a signed release build must be produced locally by the maintainer.

### Build from source

Requirements: Android Studio, or JDK 17 plus the Android SDK.

```bash
git clone https://github.com/SimoesCTT/corn-store-app.git
cd corn-store-app
./gradlew assembleDebug
```

The debug APK is written under `app/build/outputs/apk/debug/`. You can also
open the project in Android Studio and run/build it from there.
