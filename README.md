### Ziyad Anwar

Systems and Android engineer focused on low-latency mobile audio, host-to-device networking, and local-first utilities.

---

### Selected Open Source

| Project | Stack | Focus |
| --- | --- | --- |
| [**LiveBilingual (`Transcript`)**](https://github.com/Kanekiken20/Transcript) | Kotlin · Jetpack Compose · Android SDK 29–35 | Account-free, BYOK real-time mixed Arabic/English (RTL/LTR) live transcription & floating captions over multi-engine WebSocket failover (`Gemini Live`, `Soniox`, `Deepgram`), `AudioPlaybackCapture` + `MediaProjection`, Android Keystore (`AES-256-GCM`), and crash-safe JSONL logs. |
| [**USBNetBridge**](https://github.com/Kanekiken20/USBNetBridge) | C# · .NET 8 WPF · Android ADB · Rust `gnirehtet` | Zero-root Windows-to-Android USB-C reverse tethering over wired Ethernet with an Ethernet-only routing guard, in-process `127.0.0.1` loopback telemetry proxy (>1 Gbps), and Windows Job Object deterministic teardown. |

---

### Engineering Principles

- **Zero-account, local-first by default** — credentials stay in hardware-backed storage (`Android Keystore`), binaries are SHA-256 verified from upstream releases, and sessions persist cleanly on disk.
- **Deterministic lifecycle & teardown** — explicit foreground-service ordering (`MediaProjection`), Windows Job Objects (`KILL_ON_JOB_CLOSE`), and automatic routing-metric restoration.
- **Signal over bloat** — pure Kotlin/Compose (`zero NDK`) cores and zero-NuGet reproducible build scripts.

---

### Stack

- **Systems & Desktop:** C#, .NET 8, WPF, PowerShell, Windows Job Objects / Networking APIs
- **Mobile & Audio:** Kotlin, Jetpack Compose, Android `AudioPlaybackCapture`, `MediaProjection`, `WindowManager` overlays, RTL/LTR `BidiFormatter`
- **Protocols & Tooling:** WebSockets, ADB USB reverse tunneling, GitHub Actions CI

---

### Contact

- Email: [goku8312017outlooks@gmail.com](mailto:goku8312017outlooks@gmail.com)
- GitHub: [@Kanekiken20](https://github.com/Kanekiken20)
