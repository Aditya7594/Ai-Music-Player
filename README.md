# AI Music Player

An Android music player that plays songs from your device, with a Gemini-powered chat assistant.

![Main screen](app/src/main/res/drawable/screenshot_main_ui.png)

## Features

- Play, pause, skip and browse songs on your device
- Chat with an assistant about music and playback
- Email and Google sign-in (Firebase)
- Profile picture

## Tech

Kotlin, Android (min API 24), Firebase Auth, Gemini API, Glide

## Setup

1. Clone the repo and open it in Android Studio.
2. Create a Firebase project, add an Android app with package `com.example.music`, enable Email and Google sign-in, and put your `google-services.json` in `app/`.
3. In `app/src/main/res/values/strings.xml`, set `default_web_client_id` to your own web client ID.
4. Add your Gemini key to `local.properties` in the project root:
   ```
   GEMINI_API_KEY=your_key_here
   ```
5. Run on a device or emulator.

Never commit API keys.

## License

[MIT](LICENSE)
