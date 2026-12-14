# Kotlin Multiplatform sample

A Kotlin Multiplatform app for Android and iOS with a shared Compose Multiplatform UI, which
you build and run on [Limrun](https://limrun.com) cloud devices. You need no Mac, Xcode or
Android SDK on your machine.

- `shared/` holds the Kotlin code and UI both apps use.
- `androidApp/` is the Android app, with application ID `com.limrun.samplekotlinmultiplatformapp`.
- `iosApp/` is the iOS entry point, with scheme `iosApp` and bundle ID
  `com.limrun.samples.sample-kotlin-multiplatform-app`.

## Setup

Get an API key from [Limrun Console](https://console.limrun.com), then install the `lim` CLI:

```bash
npm install --global lim
export LIM_API_KEY=lim_...
```

## Build and run with Limrun

Run these commands from the repository root.

### Android

```bash
lim gradle build . --task :androidApp:assembleDebug --upload sample-kotlin-multiplatform-app/android-debug.apk
lim android create --install-asset sample-kotlin-multiplatform-app/android-debug.apk
lim android launch-app com.limrun.samplekotlinmultiplatformapp --detach
```

The build runs on a remote Gradle sandbox and uploads the APK to Limrun Asset Storage. The
emulator starts with the APK installed.

### iOS

```bash
lim xcode build . --project iosApp/iosApp.xcodeproj --scheme iosApp
lim ios create --attach
```

The build runs on a remote Xcode sandbox. `--attach` installs and launches the latest build
on the new simulator, and each later `lim xcode build` reinstalls it.

## Check the app

The screen has a `Click me!` button that reveals a greeting. On Android:

```bash
lim android tap-element --text "Click me!"
lim android element-tree --json | grep "Compose:"
lim android screenshot ./android.png
```

On iOS, take a screenshot and read the screen:

```bash
lim ios screenshot ./ios.jpg
lim ios ax tree --json
```

Delete each instance when you finish, with `lim android delete <id>` or `lim ios delete <id>`.

## Local build

Build the Android app with `./gradlew :androidApp:assembleDebug`. For iOS, open `iosApp/` in
Xcode and run it from there.

## Docs

See [Build with Gradle](https://docs.limrun.com/android/build-with-gradle) and
[Build with remote Xcode](https://docs.limrun.com/ios/build-with-xcode).
