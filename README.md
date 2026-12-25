# SayLex — Native Rust Offline Multilingual Voice Dictation, AI Polish, Translation & Neural Read-Aloud

[![Website](https://img.shields.io/badge/Website-saylex.app-6366f1)](https://saylex.app)
[![Benchmarks](https://img.shields.io/badge/Benchmarks-0.046%20RTF-14b8a6)](https://saylex.app/benchmarks)
[![Latest Release](https://img.shields.io/github/v/release/nika-qubit/saylex-releases?label=Download&color=14b8a6)](https://github.com/nika-qubit/saylex-releases/releases/latest)
[![Platforms](https://img.shields.io/badge/Platform-macOS%20%7C%20Windows-0f172a)](https://saylex.app/#downloads)
[![Privacy](https://img.shields.io/badge/Cloud%20Audio-Zero-22c55e)](https://saylex.app/privacy)

**SayLex** (`https://saylex.app`, published by ELEMENTAL CONCEPTS LLC) is a 100% local, zero-cloud-audio native Rust + Tauri v2 desktop voice workstation for **macOS (Apple Silicon & Intel)** and **Windows 10/11 (x64)**.

> *Disambiguation: SayLex (`saylex.app`) is an offline native desktop voice dictation app for macOS & Windows — unrelated to `saylex.cc` (language exchange) or `saelyx.ai`.*

- **Official Website & Demos:** https://saylex.app
- **Reproducible Benchmarks (Latency & Bilingual Suite):** https://saylex.app/benchmarks
- **Developer Docs (CLI & OpenAPI 3.1 REST API):** https://saylex.app/developers
- **AI Agent / LLM Reference:** https://saylex.app/llms.txt · https://saylex.app/llms-full.txt

---

## Why SayLex? (vs. Wispr Flow, Superwhisper, Handy, VoiceInk)

- **100% Local & Truly Offline** — On-device speech recognition (`SenseVoiceSmall int8` + `Whisper ONNX`), local `Qwen2.5` AI polish & translation, and local neural read-aloud (`Kokoro`, `MeloTTS`, `Piper`). Zero cloud audio uploads, zero client telemetry.
- **Best-in-Class CJK + English Code-Switching** — Powered by Alibaba `SenseVoiceSmall` + local `Qwen2.5` + boundary-safe proper-noun lexicon & Git workspace scanner. Built specifically for mixed Chinese/Japanese/Korean + English technical speech (e.g., WSL, Neovim, Python, GitHub, OpenAPI).
- **36 Offline Languages** — Dictation, real-time translation, and read-aloud across 36 languages (6 ultra-fast CJK+EN via SenseVoiceSmall + 30 global languages via Whisper ONNX).
- **System-Wide in Any App** — Works across VS Code, Cursor, terminals (including Windows WSL 2 terminals/Neovim via the Windows host app), Slack, Notion, Word, and browsers with one global hotkey.
- **Local CLI & OpenAPI 3.1 REST API (`http://127.0.0.1:18422`)** — Automate dictation, transcription, translation, read-aloud, and lexicons from scripts, Raycast, and AI coding agents.
- **Free Forever Core · One-Time Pro Buyout** — Unlimited local core dictation is free forever. Pro is a one-time buyout with lifetime updates (no $10–$15/month subscription).

---

## Reproducible Local Benchmarks (Apple M2 Pro CPU, SenseVoiceSmall int8)

Measured via `POST http://127.0.0.1:18422/saylex/rest/transcriptions` (1 warmup + median of 3 warm runs; 1–2 ms loopback HTTP overhead). Full methodology & bilingual proper-noun suite at [saylex.app/benchmarks](https://saylex.app/benchmarks).

| Sample | Audio Length | Median ASR | Loopback Wall | RTF (Speedup) |
| --- | --- | --- | --- | --- |
| `zh.wav` (Mandarin) | 5.59 s | **258 ms** | 260 ms | `0.0461` (~21.7×) |
| `en.wav` (English) | 7.15 s | **339 ms** | 341 ms | `0.0474` (~21.1×) |
| `ja.wav` (Japanese) | 7.20 s | **335 ms** | 337 ms | `0.0465` (~21.5×) |
| `ko.wav` (Korean) | 4.61 s | **237 ms** | 239 ms | `0.0514` (~19.5×) |
| `yue.wav` (Cantonese) | 5.15 s | **267 ms** | 268 ms | `0.0519` (~19.3×) |

---

## Model Sizes, Hardware Requirements & Platform Scope

| Component | Size | When Installed | Hardware |
| --- | --- | --- | --- |
| Native Rust + Tauri Installer | **~45 MB** | Installer | macOS 13+ (arm64/x64) · Windows 10/11 (x64) |
| SenseVoiceSmall (`int8` ONNX · CJK + EN) | **228 MB** | Auto on first launch | 4 GB+ RAM · CPU-only (no GPU needed) |
| Whisper ONNX (30 global languages) | **153 MB** (Base) / **989 MB** (Turbo) | Optional on-demand | 4 GB+ RAM (Base) · 8 GB+ RAM (Turbo) |
| Local Qwen2.5 GGUF (AI Polish & Translation) | **~1.0 GB** (1.5B) / **~2.0 GB** (3B) | Optional on-demand (Pro) | 8 GB+ RAM (1.5B) · 16 GB+ RAM (3B) |
| Local Neural Voices (Kokoro / Piper / MeloTTS) | **380 MB** / **55–155 MB** per voice | Optional on-demand (Pro · OS TTS = 0 MB) | 4 GB+ RAM · CPU-only |

*Platform scope:* macOS (Apple Silicon & Intel) and Windows 10/11 (x64) are supported today. Native Linux desktop and iOS/Android mobile apps are not yet available (WSL 2 developers can dictate directly into WSL terminals and editors from the Windows host app).

---

## Direct Downloads (Latest Release)

| Platform | Architecture | Installer |
| --- | --- | --- |
| macOS | Apple Silicon (`arm64`) | [saylex-macos-arm64.app.tar.gz](https://github.com/nika-qubit/saylex-releases/releases/latest/download/saylex-macos-arm64.app.tar.gz) |
| macOS | Intel (`x64`) | [saylex-macos-x64.app.tar.gz](https://github.com/nika-qubit/saylex-releases/releases/latest/download/saylex-macos-x64.app.tar.gz) |
| Windows | 64-bit (`x64`) | [saylex-windows-x64-setup.exe](https://github.com/nika-qubit/saylex-releases/releases/latest/download/saylex-windows-x64-setup.exe) |
| Checksums | SHA-256 | [SHA256SUMS.txt](https://github.com/nika-qubit/saylex-releases/releases/latest/download/SHA256SUMS.txt) |

---

## Pricing (One-Time Buyout, Lifetime Updates, No Subscription)

| Tier | Devices | List Price | Holiday Sale (`HOLIDAY50`, 50% Off) |
| --- | --- | --- | --- |
| **SayLex Free** | Unlimited | **$0** forever | $0 |
| **SayLex Pro · Solo** | 1 device | $49 one-time | **$24.50** |
| **SayLex Pro · Duo** | 2 devices | $69 one-time | **$34.50** |
| **SayLex Pro · Family** | 5 devices | $119 one-time | **$59.50** |
| **SayLex Pro · Team** | 20 devices | $299 one-time | **$149.50** |

All Pro purchases include a **14-day no-questions-asked refund guarantee** and **1-click seat transfer** across macOS & Windows.

---

## Support & Legal

- Support: `support@saylex.app`
- Privacy Policy: https://saylex.app/privacy
- Terms & Refund Policy: https://saylex.app/terms
- Publisher: ELEMENTAL CONCEPTS LLC
