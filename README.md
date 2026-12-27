Focused on real-time mobile audio pipelines, Win32/ADB networking internals, and local-first tools.

## Selected Work

### [Transcript](https://github.com/Kanekiken20/Transcript)

[![Android CI](https://github.com/Kanekiken20/Transcript/actions/workflows/build-apk.yml/badge.svg)](https://github.com/Kanekiken20/Transcript/actions/workflows/build-apk.yml) &nbsp; `Kotlin` · `Jetpack Compose` · `Android SDK 29–35` · [Latest APK](https://github.com/Kanekiken20/Transcript/releases/latest)

Standalone, account-free Android app for real-time mixed Arabic/English (RTL/LTR) transcription, speaker diarization, and click-through floating captions.

- **Dual-source audio capture** — Streams mic and internal device audio (`AudioPlaybackCapture` + `MediaProjection`) through a bounded PCM ring buffer.
- **Multi-engine WebSocket failover** — Automatically fails over BYOK streaming transcription across Gemini Live, Soniox, and Deepgram with speaker naming.
- **Local-first security** — Hardware-backed Android Keystore (`AES-256-GCM`), credential scrubbing, and crash-safe append-only JSONL storage.

### [USBNetBridge](https://github.com/Kanekiken20/USBNetBridge)

[![Windows CI](https://github.com/Kanekiken20/USBNetBridge/actions/workflows/ci.yml/badge.svg)](https://github.com/Kanekiken20/USBNetBridge/actions/workflows/ci.yml) &nbsp; `C#` · `.NET 8 (WPF & CLI)` · `Win32 / ADB` · [Latest Release](https://github.com/Kanekiken20/USBNetBridge/releases/latest)

Native Windows 10/11 desktop app and CLI for sharing a PC's wired Ethernet connection with Android over USB-C reverse tethering without root.

- **Ethernet-only routing guard** — Verifies active wired NIC routing, pauses on Wi-Fi fallback, and restores session-scoped metrics on disconnect.
- **In-process loopback telemetry** — Proxies `127.0.0.1` traffic between ADB and the upstream `gnirehtet` relay without kernel packet-capture drivers.
- **Deterministic zero-orphan teardown** — Isolates managed `adb` and relay processes inside Windows Job Objects (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`) with ordered shutdown.

---

Open to systems and Android engineering collaboration — reach out via GitHub Issues on any repository.
