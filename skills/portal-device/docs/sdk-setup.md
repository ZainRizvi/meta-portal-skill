# Android SDK setup for Portal builds

## Symptom

```
Could not determine the dependencies of task ':app:compileDebugJavaWithJavac'.
> SDK location not found. Define a valid SDK location with an ANDROID_HOME
  environment variable or by setting the sdk.dir path in your project's
  local properties file at '.../local.properties'.
```

## Cause

`adb` from Homebrew (`/opt/homebrew/bin/adb`) is just the platform-tools binary — it does not bring along a real Android SDK with build-tools and platforms. Without those, Gradle's Android plugin can't compile.

## Fix

### One-time install (macOS)

```bash
brew install --cask android-commandlinetools
brew install --cask temurin  # JDK 17+ if you don't already have one
```

This installs to `/opt/homebrew/share/android-commandlinetools` and links `sdkmanager`, `avdmanager`, `apkanalyzer` into `/opt/homebrew/bin`.

### Accept licenses + install required packages

Look at the project's `app/build.gradle.kts` for the `compileSdk` and `targetSdk` values, then:

```bash
export ANDROID_HOME=/opt/homebrew/share/android-commandlinetools
yes | sdkmanager --licenses >/dev/null 2>&1
sdkmanager "platform-tools" "platforms;android-<API>" "build-tools;<API>.0.0"
```

Portal-samples currently uses `compileSdk = 36`, so `platforms;android-36` + `build-tools;36.0.0`.

### Point the project at the SDK

Create `local.properties` at the project root:

```properties
sdk.dir=/opt/homebrew/share/android-commandlinetools
```

This file is gitignored. Every fresh clone or `git worktree` needs its own copy.

## JDK note

Recent Android Gradle Plugin versions (8.x+) require JDK 17+. Gradle 9.x supports JDK 21 and 26. If the build complains about Java version, install Temurin via Homebrew and let it become the default.

## Gotcha: licenses fail silently behind a proxy

If `sdkmanager --licenses` hangs or errors, check `https_proxy` / `HTTPS_PROXY` env vars. The fix is usually to unset them or point them at a working proxy.
