# Android build

This is an experimental Android target. JUCE's CMake API does not officially support
Android. The debug APK has been built locally but has not been tested on a device.

The Android target packages NeuralNote's standalone audio app for 64-bit ARM devices.
It requires Android 10 (API 29) or later. The first launch can download the `small`
transcription model (about 210 MB); model weights are licensed for non-commercial use.

Install Android Studio with Android SDK Platform 35, NDK `28.1.13356709`, and CMake
`3.30.3`. Also install JDK 17 or 21, CMake 3.24 or later, Python 3, and Git. From this
directory, build a debug APK with:

```bash
./gradlew assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/app-debug.apk`. It is debug-signed
for direct installation and is not suitable for Play Store distribution.

To build it on GitHub, run **Build Android APK** from the Actions tab. The resulting
APK is available as the `NeuralNote-Android-arm64-debug` workflow artifact for 14 days.
The **CI build** workflow can also build it when its Android arm64 option is selected.
