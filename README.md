# JARVIS Android Starter v1.1

A Hindi-first Android voice-assistant starter project.

## Features included
- JARVIS-inspired dark blue interface
- Tap-to-speak Hindi speech recognition (provided by the phone's speech service)
- Text-to-speech response
- Basic commands: time, date, open YouTube, open Google/browser, open Settings, and open the phone dialer with a spoken number

## Build APK
1. Install Android Studio on a computer.
2. Open this project folder in Android Studio.
3. Allow Gradle sync to finish.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Android Studio will show the APK output location.

## Important: what is not included yet
- This is **not a compiled APK**.
- It is **not always listening** and does not support a "Hey JARVIS" wake word yet.
- It does not contain a connected generative AI model; unknown questions receive a clear limitation response.
- A reliable wake-word feature needs a wake-word engine (often a separately licensed SDK), a microphone foreground service, notification, and careful Android-version testing. Android restricts background microphone use, so an app cannot promise unrestricted always-on listening.
- Real AI chat should use a secure backend. Never embed a private API key in the APK.
- Speech recognition and Hindi TTS depend on services/languages installed on the phone.
