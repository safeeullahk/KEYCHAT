# KEYCHAT · Flutter AI chat

Choose a model, send a message and watch the reply arrive. You can interrupt a long response without leaving the conversation. KEYCHAT connects directly to an OpenAI-compatible endpoint using the user's own API key.

[View the interface](https://safeeullahk.github.io/app-development-portfolio/#keychat) · [More Flutter projects](https://safeeullahk.github.io/app-development-portfolio/)

<img src="https://safeeullahk.github.io/app-development-portfolio/images/keychat/keychat-2.jpg" width="230" alt="KEYCHAT panel with a new chat button and model profiles">

## What it does

- Asks for an API key on first launch and stores it in the platform keystore
  (`flutter_secure_storage`), so it survives restarts.
- Works with any OpenAI-compatible endpoint. The base URL defaults to
  `https://api.openai.com/v1` and can be changed to OpenRouter, Groq, Together,
  Mistral, a local Ollama `/v1`, and so on.
- "Load models from this endpoint" fetches `/models` and fills the model name,
  so you pick from what the key can actually use.
- Streams replies token by token, with stop and a clear-chat action.
- Keeps the last conversation on the device between launches.

## Run it

```sh
git clone https://github.com/safeeullahk/KEYCHAT.git
cd KEYCHAT
flutter pub get
flutter run            # pick a connected device or emulator
```

Build an installable APK:

```sh
flutter build apk --release
```

## Try the streaming flow

1. Configure a trusted endpoint and a compatible model. Use your own key and check the provider's usage fees.
2. Ask for a ten-item packing list. Check that text appears while the response is still arriving.
3. Press Stop, then send a second message to check the chat is still usable.

## Layout

- `lib/main.dart` — theme and startup; loads saved settings before the chat.
- `lib/services/settings_store.dart` — key in secure storage, endpoint/model and
  conversation history in `shared_preferences`.
- `lib/services/chat_api.dart` — streaming chat completions, `/models` listing,
  readable errors (401 key rejected, 404 model missing, 429 limits, …).
- `lib/screens/chat_screen.dart` — thread, composer, stop, new chat.
- `lib/screens/settings_screen.dart` — key, base URL, model picker.

## Notes

- The key never leaves the device except in the `Authorization` header sent to
  the endpoint you configure.
- Requests need internet access (already allowed in the Android manifest).
- HTTP (not HTTPS) endpoints are blocked by Android/iOS by default; use an
  HTTPS endpoint or add a network-security exception if you really need plain
  HTTP for a local model.
