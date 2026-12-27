## Selected Work

### [Transcript](https://github.com/Kanekiken20/Transcript) &nbsp; [![Build LiveBilingual APK](https://github.com/Kanekiken20/Transcript/actions/workflows/build-apk.yml/badge.svg)](https://github.com/Kanekiken20/Transcript/actions/workflows/build-apk.yml)

`Kotlin` · `Jetpack Compose` · `Android SDK 29–35` · [Latest APK](https://github.com/Kanekiken20/Transcript/releases/latest)

Standalone, account-free Android app for real-time mixed Arabic/English (RTL/LTR) verbatim transcription and click-through floating captions.

- **Dual-source audio capture** — Streams mic and internal device audio (`AudioPlaybackCapture` + `MediaProjection`) via a bounded PCM ring buffer.
- **Provider-agnostic failover** — Routes BYOK WebSocket transcription across Gemini Live, Soniox, and Deepgram without vendor lock-in.
- **Local-first security** — Hardware-backed Android Keystore (`AES-256-GCM`), credential scrubbing, and crash-safe append-only JSONL logs.

### [USBNetBridge](https://github.com/Kanekiken20/USBNetBridge) &nbsp; [![Build and Test](https://github.com/Kanekiken20/USBNetBridge/actions/workflows/ci.yml/badge.svg)](https://github.com/Kanekiken20/USBNetBridge/actions/workflows/ci.yml)

`C#` · `.NET 8 (WPF & CLI)` · `Win32 / ADB`

Native Windows 10/11 desktop app and CLI for sharing a PC's wired Ethernet connection with Android over USB-C reverse tethering without root.

- **Ethernet-only routing guard** — Verifies active wired NIC routing, pauses on Wi-Fi fallback, and restores interface metrics on teardown.
- **In-process loopback telemetry** — Proxies `127.0.0.1` traffic between ADB and the upstream `gnirehtet` relay without packet-capture drivers.
- **Deterministic zero-orphan teardown** — Isolates managed processes inside Windows Job Objects (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`) with SHA-256 binary verification.
