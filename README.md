<div align="center">

<img src="icon.webp" alt="CelSuite Logo" width="130" height="130" />

# CelSuite - Cellium

**Offline Local LLM Studio, Desktop Voice Companion & Multi-Model Orchestrator with 1,520 Procedural Dot-Matrix Expressions.**

[![Release](https://img.shields.io/github/v/release/HenryJayZ/CelSuite_Cellium?style=for-the-badge&color=9333ea)](https://github.com/HenryJayZ/CelSuite_Cellium/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20Windows%20%7C%20Linux-blue?style=for-the-badge)](#-downloads--releases)
[![GUI](https://img.shields.io/badge/GUI-PySide6%20LGPL-success?style=for-the-badge)](https://www.qt.io/qt-for-python)
[![Android](https://img.shields.io/badge/Android-Kotlin%20Native-orange?style=for-the-badge)](https://developer.android.com/kotlin)
[![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)](LICENSE)

<br/><br/>

<img src="banner.webp" alt="CelSuite Cellium Banner" width="100%" style="border-radius: 14px; max-width: 820px;" />

<br/>

</div>

---

## 🌟 Overview

**CelSuite - Cellium** is an offline-first, private AI assistant and desktop companion that combines the power of modern Large Language Models with a living, expressive procedural dot-matrix avatar. Engineered for both high-end workstations and low-power laptops, Cellium bridges cloud intelligence (Gemini, Groq, DeepSeek, Cerebras, OpenRouter, Pollinations, HuggingFace, OpenAI and 250+ providers) and local offline inference (`llama.cpp` GGUF) with zero telemetry and zero cloud lock-in.

---

## 📦 Downloads & Releases

All desktop packages and mobile clients are published on the Releases tab. Source code lives separately at [HenryJayZ/CelSuite_Cellium_Source_Code](https://github.com/HenryJayZ/CelSuite_Cellium_Source_Code).

👉 **[Download the Latest Release (v2612.19.4)](https://github.com/HenryJayZ/CelSuite_Cellium/releases/latest)**

| Platform | Edition | Format | Compression | Description |
| :--- | :--- | :--- | :--- | :--- |
| 📱 **Android** | Native Kotlin Client | `.apk` | 4 ABI splits | Full mobile chat, Live Call, Avatar Studio, Kolab (KCT) Kaggle box + OpenCode terminal |
| 🪟 **Windows** | Standalone Folder | `.7z` | Ultra LZMA2 | Maximum compression archive for Windows 10/11 |
| 🪟 **Windows** | Standalone Folder | `.zip` | Standard Deflate | Instant extraction folder with native MSVC runtime |
| 🪟 **Windows** | Portable Single-File | `.exe` | Portable Onefile | Zero-install standalone executable |
| 🐧 **Linux** | Standalone Folder | `.7z` | Ultra LZMA2 | Linux distribution with all bundled Qt and ONNX shared libraries |
| 🐧 **Linux** | Standalone Folder | `.zip` | Standard Deflate | Standard portable distribution folder |
| 🐧 **Linux** | Portable Single-File | `.bin` | Portable Onefile | `chmod +x` and launch directly |
| 🐧 **Linux PC** | Portable AppImage | `.AppImage` | Single File | Native PySide6 desktop build with bundled Qt/Python and avatar archive (`chmod +x` and launch) |

Current attached release assets: `v2612.19.4` split APKs for `arm64-v8a`, `armeabi-v7a`, `x86_64` and `x86` (versionCode 23), plus `CelSuite.Cellium-v2612.19.4-Linux-x86_64.AppImage` for Linux PC (`chmod +x` and launch).

---

## ✨ Key Features

- ☁ **Kolab (KCT) Kaggle Cloud Box:** Launch or attach a private Kaggle box with OpenCode in tmux, quota, files, git, chats and live box vitals. Cloudflare Quick Tunnel and Tailscale account tunnel (PC userspace SSH + Android Tailscale Funnel bridge) with browser sign-in, sshx/Pinggy fallbacks, and faster split core/workspace incremental zstd checkpoints with a box-side watch loop. On Android: encrypted Kaggle refresh token, provider seeding, chat persistence mirroring, tunnel selector, pocket alerts that vibrate when OpenCode finishes or asks a question, and a token-protected ttyd WebView terminal with a floating typing helper and quick keys.
- 🌐 **AI-Native `/web` Search (PC + Android):** keyless Exa, Tavily, Parallel, Firecrawl and TinyFish results merged, deduplicated, ranked and labeled alongside Google News, Bing RSS and DuckDuckGo, with guaranteed provider diversity and optional API-key env overrides.
- 🎭 **Arena Multi-AI Group Chat:** 2-8 AIs debate, brainstorm and build on each other with pause/resume/stop, mid-chat injection, saved arenas and JSON/Markdown export.
- 🎨 **Illume Studio:** Multi-provider image generation (Kaggle GPU, Pollinations, AI Horde, HuggingFace, OpenAI, Custom) with prompt enhancement, sticky styles, batch/seed and a local gallery.
- 🌐 **255-Provider Hub:** Searchable catalog with category filters, keyless providers, key-first live model fetching and Google/Anthropic pagination.
- 🕸 **Web Tools & Templates:** Parallel web search, URL reader, `/web` & `/url` commands, editable slash prompt templates and full JSON backup/restore.
- 🌀 **1,520 Procedural Dot-Matrix Expressions:** 760 Female + 760 Male animations with real-time synchronized blinking, eye tracking and emotional reactions across 10 modifier styles.
- 📞 **CelAS Live Voice Companion:** Full-screen voice calls with real-time mic-energy metering (VAD), live transcripts and animated avatar mouth synchronization.
- 🧠 **Collapsible Reasoning Accordions:** Dynamic ` thinking` token extraction with interactive 1-click folding cards.
- 📁 **Offline GGUF Beast Mode:** Run local language models completely offline with zero internet access, customizable GPU layers, context windows and thread allocation.
- 🐾 **Floating Desktop Companion (Pet Mode):** Always-on-top, frameless desktop avatar that reacts to typing and displays speech bubbles.
- 🎨 **Liquid Glass Aesthetics:** Production-grade glassmorphism, dynamic wallpaper tinting, neon glow dividers and custom typography.
- 🛡️ **LGPL Compliance:** Built on PySide6 (The Qt Company official LGPL framework).

---

## 🚀 Architecture

```
User Voice / Text Input                       Cellium Core Engine
       |                                                 |
       +---- Mic-Energy VAD / Speech-to-Text ---------->|  (Whisper / Web STT)
       |                                                 |
       |<--- Model Dispatch & Stream Handler ------------|  (Cloud API / Local GGUF)
       |                                                 |
       +---- First-Line Mood Contract Extraction ------->|  (Avatar Reacts Instantly)
       |                                                 |
       +---- Thought Tag Parser ( thinking...</think>) -->|  (Collapsible Cards)
       |                                                 |
       +---- Text-to-Speech & Phoneme Sync ------------->|  (Kokoro / Neural TTS)
```

---

## 🛠️ Quick Setup

### 📱 Android Setup:
1. Download the APK matching your phone ABI (`arm64-v8a` for most modern phones) from the Releases page.
2. Install the APK on your device (grant microphone and overlay permissions).
3. Enter your API key in **Model Hub** or message `/key <gemini_api_key>` in chat.

### 💻 PC Setup (Linux):
1. Download `CelSuite.Cellium-v2612.19.4-Linux-x86_64.AppImage` from the Releases page.
2. Make it executable and launch: `chmod +x CelSuite.Cellium-v2612.19.4-Linux-x86_64.AppImage && ./CelSuite.Cellium-v2612.19.4-Linux-x86_64.AppImage`.
3. Pick a model/provider in Model Hub, then chat or start Live Mode.
3. Chat, customize your avatar, or switch to Live Call mode.

---

## 📜 Changelog

See [CHANGELOG.md](CHANGELOG.md) for full version history and release notes.

---

## 📄 License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.

---

<div align="center">

<img src="banner_footer.webp" alt="CelSuite Cellium Footer" width="100%" style="border-radius: 14px; max-width: 820px;" />

<sub>Part of the <b>CelSuite</b> ecosystem - programs you didn't know you needed. Built with love by HenryJayz.</sub>

</div>
