# HoopAI V1 Android build

This branch contains the HoopAI V1 mobile interface packaged by the existing Android WebView shell.

## Build

GitHub Actions workflow: `.github/workflows/build-hoopai-v1.yml`

On a push to `hoopai-v1-redesign`, the workflow downloads the MediaPipe models, runs `gradle assembleDebug`, verifies the APK, and uploads `app-debug.apk` as the `HoopAI-V1-Android-APK` artifact.

## Install

Download the APK artifact ZIP from the successful Actions run, extract `app-debug.apk`, transfer it to an Android device, and install it. Android may ask you to allow installation from that file source.

Player profile and shot data are stored locally on the device. The companion uses contextual on-device guidance in V1; it is not connected to a hosted LLM API.
