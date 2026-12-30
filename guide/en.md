# Pung

[简体中文](../README.md) · [繁體中文](../guide/zh-Hant.md) · **English** · [Français](../guide/fr.md) · [Español](../guide/es.md) · [Tiếng Việt](../guide/vi.md) · [Bahasa Indonesia](../guide/id.md) · [ภาษาไทย](../guide/th.md)

<p align="center"><img width="760" src="../docs/assets/voice-to-page.jpg" alt="Speak where you type."></p>

## Speak where you type.

Pung turns speech into editable text at your cursor. Choose your own speech recognition service and writing model.

**[Setup guide ↗](https://iameteor.github.io/Pung/en.html#setup)** · [App tour](https://iameteor.github.io/Pung/en.html#features) · [MIT](../LICENSE)

> This guide shows the direct macOS edition with Chinese controls. Features and shortcuts vary by platform. Screenshots use sample data.

### A change of plan

| You say | Pung writes |
| --- | --- |
| Uh, we’re meeting Wednesday… sorry, Thursday at three in the afternoon. Remember to bring the API docs. | We’re meeting Thursday at 3 PM. Remember to bring the API docs. |

## Start on a Mac

### 1. First launch

Once Pung is installed, open it and allow microphone access. For single-key dictation and automatic paste in other apps, enable Pung in System Settings → Privacy & Security → Accessibility.

### 2. Choose speech recognition

Open Preferences → Recognition & Models (识别与模型). System recognition needs no key. For Alibaba Cloud Model Studio’s real-time recognition, use your own DashScope API key in the upper section. Check the recipient, authorize audio and vocabulary hints, then test the connection.

**Custom ASR** — For a self-hosted service, Custom ASR accepts an OpenAI-compatible transcription endpoint without authentication. Enter the URL and model name, then test with the built-in sample. Use HTTPS for public endpoints.

### 3. Connect a writing model

Turn on cleanup and translation in the lower section. Choose a provider, open connection settings, enter the model ID and your own model API key. Check the destination, authorize text and vocabulary, then save and test. Skip this step for transcription only.

<p align="center"><img width="680" src="../docs/assets/connect.png" alt="Which key goes where?"></p>

### 4. Try a sentence

<kbd>Ctrl</kbd> → <img src="../docs/assets/listening.png" height="24" alt="Dictate in place"> → <kbd>Ctrl</kbd>

In a blank text field, tap left Ctrl, speak, then tap it again. Check the result. If another dictation tool uses the same key, change Pung’s shortcut first.

<p align="center"><img width="680" src="../docs/assets/shortcuts.png" alt="Shortcuts"></p>

## What you can do

### Dictate in place

Click in a text field. Tap left Ctrl once to speak and again to stop. With automatic paste enabled, the draft goes back to that field. You can also copy the result.

<p align="center"><img width="700" src="../docs/assets/result.png" alt="Pung writes"></p>

### Translate as you speak

Click the entire translation control on the home screen to choose one of 16 target languages. Press Option + Shift + E for a single translation. Switch back to cleanup or plain transcription when you’re done.

<p align="center"><img width="680" src="../docs/assets/translate.png" alt="Translate as you speak"></p>

<details><summary>Output languages</summary>

<p align="center"><img width="680" src="../docs/assets/preferences.png" alt="Output languages"></p>

</details>

### Ask a question

Click Voice Q&A (百科问答) for an answer in the main window, or enable the Q&A shortcut for a floating panel. Copy the answer if you want. Pung never pastes it automatically or searches the web.

<p align="center"><img width="420" src="../docs/assets/ask.png" alt="Ask a question"></p>

## Privacy and data

You start each recording. Your selected services receive audio, text or approved vocabulary according to your settings. They may charge for requests or retain data. Release builds keep local text history, remove successful recordings and retain failed audio for retries.

## Troubleshooting

If text doesn’t appear, check Accessibility and keep the original window and cursor in place. Copy the draft from history if needed. Check the field before pasting to avoid duplicates.

Include your OS, app version and the steps to reproduce the issue. Never post keys, private recordings, full service URLs or screenshots that contain personal information.

---

This repository contains the product overview and user guides only. It includes neither the app nor its source code. The MIT license applies only to the published documentation, not to the Pung application.

[简体中文](../README.md) · [繁體中文](../guide/zh-Hant.md) · **English** · [Français](../guide/fr.md) · [Español](../guide/es.md) · [Tiếng Việt](../guide/vi.md) · [Bahasa Indonesia](../guide/id.md) · [ภาษาไทย](../guide/th.md)
