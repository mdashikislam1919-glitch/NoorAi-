# Noor AI — Android starter project

A first Android Studio starter for Noor, an online-only personal AI companion.

## Included in this first scaffold
- Kotlin + Jetpack Compose chat screen
- Noor name and dark purple visual identity
- Android text-to-speech hook (device voice availability varies)
- Internet and microphone permissions declared
- Android project structure for Android Studio
- AI provider selector UI (OpenAI, Gemini, other compatible provider, or choose later); selection is saved on device

## Not connected yet
This is source code, not a finished installable APK. The chat currently uses a local placeholder reply. The provider selector is currently a UI setting only; it does not call any provider yet. To make real online AI replies, build a secure backend that routes requests to the selected provider and connect it to the app. **Do not put an AI provider secret key inside the APK.**

Phone screen reading, notification access, calls, Messenger actions, wake-word listening, and long-term cloud memory are not implemented in this starter. They need separate Android permission flows, backend services, testing, and clear user controls. Messenger automation may be limited by Android and Meta policies.

## Open in Android Studio
1. Extract `NoorAI-Android-Starter.zip`.
2. Open the `NoorAI` folder in Android Studio.
3. Let Gradle sync using JDK 17+.
4. Run on an Android device or emulator (min SDK 26).

## Next development milestone
Implement the provider-neutral authenticated backend endpoint (provider routing for OpenAI/Gemini/other), then add secure cloud memory storage and speech-to-text. Keep credentials on the backend, not in the Android app.
