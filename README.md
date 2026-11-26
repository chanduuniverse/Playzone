# Playzone

Playzone is a small, offline-first Android game collection with 12 casual games: Tic-Tac-Toe, Memory Match, Number Guess, Rock Paper Scissors, Quick Math, Word Scramble, Dice Roller, Coin Toss, Tap Sprint, Simon Sequence, Higher or Lower, and Color Quiz.

## Build the APK

1. Open this folder in Android Studio (Hedgehog or newer) with JDK 17 installed.
2. Allow Gradle to sync and install the Android SDK Platform 35 if prompted.
3. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Find the APK at `app/build/outputs/apk/debug/app-debug.apk`.

The games work entirely on-device and do not request network access.
