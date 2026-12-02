# TermAI

Split-screen Android app: a real Linux terminal (native PTY via JNI) on the left, an AI chat assistant on the right.

## Download the APK

- **Release (recommended):** https://termai-apk-download-pd9m4l-preview.freebuff.site/TermAI-release.apk
- **Debug:** https://termai-apk-download-pd9m4l-preview.freebuff.site/TermAI-debug.apk
- Download page: https://termai-apk-download-pd9m4l-preview.freebuff.site/

Package names: `dev.termai.app` (release), `dev.termai.app.debug` (debug). Android 8.0 (API 26) or newer, arm64-v8a / armeabi-v7a / x86_64.

## Install

1. Download the APK on your phone.
2. Allow installs from your browser: Settings -> Apps -> Special access -> Install unknown apps.
3. Tap the APK in Downloads -> Install.
4. Open the app, go to Settings and add your OpenAI-compatible API key, base URL and model.

## Features

- Real PTY terminal (`posix_openpt`, `fork`, `setsid`, `TIOCSCTTY`, exec `/system/bin/sh`), not a piped fake shell: interactive prompts, Ctrl-C signals and SIGWINCH resize all work.
- Custom VT100/xterm canvas renderer with scrollback, IME and hardware-key input, Ctrl lock, copy/paste.
- AI chat with streaming responses, multiple conversations, markdown rendering, and command suggestions that the AI emits as `<run>...</run>`.
- Permission-based command execution: risk classification plus a confirmation dialog for sensitive commands.
- API keys encrypted with AES-256-GCM under a non-exportable Android Keystore key.
- Foreground service keeps shell sessions alive in the background.

## Checksums (SHA-256)

```
cc7d1793f0af5b19996d96c5b0579b79ec9d5c014544049f24614151846dd98f  TermAI-release.apk
14374f50da288a3e5fae1dd872d9cb43a0710140d9805722aa0ee1660088b4e0  TermAI-debug.apk
```

## Notes

- Self-signed build; not distributed on the Play Store.
- No root and no package manager inside the app shell by default (Android `mksh` + `toybox`). Full Termux packages can be used through the optional Termux `RUN_COMMAND` bridge.
