# Lucifer (PhoneUse)

Android AI phone agent — fork of [OpenPhoneUse](https://github.com/joungminsung/OpenPhoneUse) (MIT).

Lucifer reads the screen and operates the phone for you: taps, types, scrolls, and switches apps. No PC, no root, no ADB — it uses Android's Accessibility Service.

## Download

Get the APK from the [Releases](../../releases) page: `lucifer-v0.0.10.apk` (version 0.0.10, package `com.lucifer.phoneuse`, Android 11+).

## Setup

1. Install the APK (allow installs from unknown apps; Play Protect may warn on sideloaded builds).
2. Enable Settings → Accessibility → Lucifer.
3. Sign in with your ChatGPT plan, or add an API key (OpenAI / Claude / Gemini / Grok / OpenRouter / Ollama).

## Privacy — read this

The backend is NOT ours. The app runs on your phone, but screen content and prompts go to whichever model provider you sign in with. Accessibility control is powerful: do not run it inside banking or other sensitive apps, and only use accounts you trust.

## License

MIT, same as upstream OpenPhoneUse.
