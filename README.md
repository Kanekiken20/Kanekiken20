Building native Android, Windows, and cross-platform CLI tools with explicit lifecycle guarantees, zero cloud lock-in, and minimal runtime dependencies.

## Selected Work

### [mcp-mux](https://github.com/Kanekiken20/mcp-mux)

*TypeScript · Node.js 20+ (Zero Runtime Dependencies) · Windows / Linux / macOS · [Latest Release](https://github.com/Kanekiken20/mcp-mux/releases/latest)*

Local Model Context Protocol (MCP) multiplexer, crash-resilient `stdio` supervisor, and 3-tool lazy router that eliminates tool-schema context bloat and multi-session process explosion.

- **3-tool lazy router** — Exposes `mcp_search`, `mcp_describe`, and `mcp_call` (plus optional `pinnedTools`) instead of dumping 50+ upstream schemas on every LLM turn.
- **Shared authenticated daemon** — Multiplexes concurrent client shims over POSIX Unix sockets (`0600`) or Windows named pipes with bind-first per-daemon auth tokens.
- **Crash-resilient supervision** — Automatic exponential backoff, circuit breaking, MCP re-initialization, and OS-native process-tree teardown across Windows, Linux, and macOS.

### [Transcript](https://github.com/Kanekiken20/Transcript)

*Kotlin · Jetpack Compose · Android SDK 29–35 · [Latest Release](https://github.com/Kanekiken20/Transcript/releases/latest)*

Standalone, account-free Android app for real-time mixed Arabic/English (RTL/LTR) transcription, speaker diarization, and click-through floating captions.

- **Dual-source audio capture** — Streams microphone and internal device audio (`AudioPlaybackCapture` + `MediaProjection`) through a bounded PCM ring buffer.
- **Multi-engine WebSocket failover** — Fails over streaming transcription across Gemini Live, Soniox, and Deepgram using user-supplied keys without restarting capture.
- **Local-first security** — Hardware-backed Android Keystore (`AES-256-GCM`), credential scrubbing, and crash-safe append-only JSONL storage.

### [USBNetBridge](https://github.com/Kanekiken20/USBNetBridge)

*C# · .NET 8 (WPF & CLI) · Win32 / ADB · [Latest Release](https://github.com/Kanekiken20/USBNetBridge/releases/latest)*

Native Windows 10/11 desktop app and CLI for sharing a PC's wired Ethernet connection with Android over USB-C reverse tethering without root.

- **Ethernet-only routing guard** — Verifies active wired NIC routing, pauses on Wi-Fi fallback, and restores session-scoped metrics on disconnect.
- **In-process loopback telemetry** — Proxies `127.0.0.1` traffic between ADB and the upstream `gnirehtet` relay without kernel packet-capture drivers.
- **Deterministic zero-orphan teardown** — Isolates managed `adb` and relay processes inside Windows Job Objects (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`) with ordered shutdown.
