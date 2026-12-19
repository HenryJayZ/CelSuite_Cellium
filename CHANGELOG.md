# Changelog

All notable changes to **CelSuite - Cellium** will be documented in this file.

## [v2612.19.4] - 2026-12-19

### Added
- **Pocket OpenCode alerts on Android:** the box-side KCT bootstrap now follows OpenCode's local `/api/event` stream and prints one tiny `KOLAB_OPENCODE_ALERT` line when a task finishes, asks a question, needs tool permission, fails, is interrupted, or the Kaggle box ends.
- **Low-data foreground watcher:** `KolabWatchService` keeps the existing Kaggle log stream open with a 300s long-poll, vibrates with distinct patterns per alert kind, posts a high-importance notification, and opens the Kolab tab when tapped. No PC is needed.
- **Kolab switch:** new "Vibrate when OpenCode stops or asks" toggle in the Box card (default on) with notification permission prompt.

### Changed
- Android versionCode 23 / v2612.19.4, PC v2612.19.4.
- Includes all v2612.19.3 features: AI-native keyless `/web` search (Exa, Tavily, Parallel, Firecrawl, TinyFish + Google News/Bing/DuckDuckGo), provider labels/diversity, and all v2612.19.2 KCT/backup/Files fixes.

## [v2612.19.3] - 2026-12-19

### Added
- **AI-native `/web` search on PC and Android:** `/web <query>` and the agent `web_search` tool now query Exa, Tavily, Parallel, Firecrawl and TinyFish in parallel with Google News RSS, Bing RSS and DuckDuckGo HTML. All five work keyless by default, optional `EXA_API_KEY`, `TAVILY_API_KEY`, `PARALLEL_API_KEY`, `FIRECRAWL_API_KEY` and `TINYFISH_API_KEY` environment variables enable keyed modes, and every result is merged, deduplicated, ranked and labeled with its provider.
- **Provider diversity:** default 8-result `/web` responses keep at least one result from each working AI provider and fill remaining slots from the ranked classic feeds.
- **Google Sign-In fingerprints:** the release signing SHA-1 and SHA-256 certificates are registered on the Firebase Android app `CelSuite.HenryJayz.Cellium` in project `gen-lang-client-0800491668`.

### Changed
- Android versionCode 22 / v2612.19.3, PC v2612.19.3.
- Includes all v2612.19.2 features and fixes: newest KCT baseline, mobile Tailscale parity, split incremental checkpoints, faster restore and thread-safe Files downloads.

## [v2612.19.2] - 2026-12-19

### Added
- **Mobile Tailscale tunnel:** Android Kolab now offers a Cloudflare / Tailscale tunnel selector, Tailscale account sign-in in the browser, and Tailscale Funnel bridge fallback when Cloudflare Quick Tunnels fail. Cloudflare and Tailscale URLs are probed before the box reports ready.
- **Mobile chat persistence:** Android Kolab now mirrors OpenCode chats and state into `/kaggle/working` every two minutes and before exit, so Kaggle saves them with the box output.
- **Faster, smaller backups (#13):** PC KCT checkpoints now use format v4: a small core archive (OpenCode chats, uploads and user files, persisted live before every snapshot) refreshed every few minutes, plus a periodic source workspace archive without build output or toolchains. Both use zstd compression with gzip fallback, SHA-256 manifests, mtime/size caching, delta archives for changed files, deletion tombstones, and automatic generation rollover after 10 deltas. A box-side watch loop keeps backups running while CelStudio is closed, and legacy v1/v2/v3 checkpoints still restore.
- **Faster previous-version restore:** Kaggle output restore skips regenerable browser, pip, apt and Python cache directories and downloads remaining files in parallel with retries.

### Fixed
- **Files download crash:** download progress now travels through Qt task signals instead of touching widgets from the worker thread, fixing the segfault when clicking Download on any file in KCT and embedded Cellium Files.

### Changed
- New KCT baseline from `CelSuite KCT NEW.tar.xz` and `CelSuite KCT NEWER.tar.xz`: Tailscale provider and session reliability fixes (session-scoped READY lines, upload/ConcurrencyViolation handling, legacy SSH config cleanup, preserved GetKernel source blob, persistent consoles) plus the split core/workspace box-side checkpoint loop.
- Android versionCode 21 / v2612.19.2, PC v2612.19.2.
- Cellium click-to-dismiss animated KCT toast behavior preserved.

## [v2612.19.1] - 2026-12-19

### Added
- **Automatic memories:** the AI can now decide when to save a short plain-text note about you, without persona or roleplay.
- **Illume render queue:** queue multiple image prompts while earlier renders finish in the background.
- **Kaggle account sign-in:** one-tap browser sign-in for Kolab and Illume Kaggle image generation, with legacy JSON import still available.
- **More providers:** added SandBase, ChatAnywhere, Amazon Nova, Sarvam AI, Z.AI, Kilo Gateway and OVHcloud AI Endpoints for 255 total providers, plus a Get API Key shortcut.
- **Reactive Live Mode smoke:** a physics-driven aurora smoke layer at the bottom of Live Mode moves with volume, tone and pitch.
- **Setup replay:** Settings > System now includes Redo Setup Screen.

### Changed
- Default Cel is now Female, with animated expression previews during setup.
- Provider browser is more compact and collapses the active model picker.
- Live Mode Auto requests microphone permission right away on first open.
- Auto model picking pings available models and chooses a working one, fixing stale free-provider aliases.
- PC KCT notifications animate away when clicked.
- Google Sign-In errors now show the APK signing fingerprint and direct Firebase setup shortcuts so synced chats stay safe in the cloud.
- Android versionCode 20 / v2612.19.1.

## [v2612.19.0] - 2026-12-19

### Added
- **Kolab (KCT) merged into Cellium (PC + Android):** embedded KCT page with Dashboard, Session, Terminal, Files, Git, Chats, Quota and Settings; Android fifth Kolab tab with encrypted Kaggle refresh token, quota, box launch/stop, provider seeding and token-protected ttyd WebView OpenCode terminal.
- **Arena Multi-AI Group Chat (PC):** 2-8 participants, streaming turns, pause/resume/stop, mid-conversation inject, saved arenas and JSON/Markdown export.
- **Illume Studio (PC):** Kaggle GPU, Pollinations, AI Horde, HuggingFace, OpenAI and Custom image providers with prompt enhancement, sticky styles, batch/seed and local gallery.
- **252-Provider Catalog & Live Model Fetch:** searchable/category browser, keyless providers, Google/Anthropic pagination and Ollama fallback.
- **Web Tools, Templates & Backup:** parallel web search, URL reader, Wikimedia image search, `/web` and `/url` commands, editable slash templates and full JSON backup/restore.
- **Android Terminal Helper:** floating mini text box with Insert/Send and quick keys (Ctrl+Left/Right, Delete, Home, End, Tab, Esc, arrows, Ctrl+C); Kolab tab can be hidden in Settings > System.

### Changed
- **KCT UX:** draggable collapsible Fullscreen/Fill controls (`>` compact / `<` expand), draggable floating hamburger menu, terminal zoom shortcuts (Ctrl+= / Ctrl+- / Ctrl+0), vertical informative Box Vitals cards, animated toggle switches for every checkbox, "Focus" renamed to "Fullscreen".
- **PC + Android version:** both bumped to **v2612.19.0** (Android versionCode 19).
- **Cleanup:** removed em/en dashes from the app source; Recent Chats searches full message content.
- **Merged release notes:** all useful text from releases `v2611.21.0` and `v2610.09.0` is preserved below.

### Preserved from v2611.21.0 & v2610.09.0
- **Official CelSuite Ecosystem Release:** Full rebrand to `HenryJayZ.CelSuite.Cellium`.
- **1,520 Dot-Matrix Expressions:** 760 Female + 760 Male animations with real-time synchronized blinking and 10 modifier styles.
- **Deep Reasoning Engine:** Collapsible ` thinking` token accordion cards.
- **CelAS Live Voice Companion:** Fullscreen voice calls with real-time mic-energy metering.
- **11 Cloud & Local AI Engines:** Google Gemini, Groq, DeepSeek, Cerebras, OpenRouter, SambaNova, Mistral, Together AI, Fireworks AI, SiliconFlow, plus local GGUF offline mode.
- **Glassmorphism Transparency Fix:** 100% transparent chat viewport eliminating black boxes.
- **Desktop Companion (Pet Mode):** Always-on-top, frameless desktop avatar.
- **Native Android Client:** Finished Kotlin application with offline Gradle packaging, Live call mode and avatar studio.
- **Symmetrical Eye Physics:** Synchronized eye dilation and jitter with deterministic mirrored sine wave math.
- **TTS Backtick Word Stripping:** Fixed regex bug that deleted words inside code backticks.

### Fixed
- `//kaggle/working/...` breadcrumb double-slash bug and missing-folder fallback on recycled boxes.
- Friendly stale-tunnel recycle message instead of a traceback when the old tunnel hostname has expired.

## [v2610.09.0] - 2026-10-09

### Added
- **Official CelSuite Rebrand:** Ecosystem integration under `HenryJayZ.CelSuite.Cellium`.
- **1,520 Procedural Dot-Matrix Expressions:** 760 Female + 760 Male animations with real-time synchronized blinking, eye tracking, and emotional reactions across 10 modifier styles.
- **Deep Reasoning Engine:** Collapsible `<think>` token accordion cards with 1-click height toggling.
- **Desktop Companion (Pet Mode):** Always-on-top, frameless desktop avatar that stays on your screen, reacts to your typing, and displays speech bubbles.
- **CelAS Live Voice Companion:** Full-screen voice calls with real-time mic-energy metering (VAD), live transcripts, and animated avatar mouth synchronization.
- **Unified Multi-Provider Cloud Hub:** First-class support for 11 providers (Google Gemini, Groq, DeepSeek, Cerebras, OpenRouter, SambaNova, Mistral, Together AI, Fireworks AI, SiliconFlow, and Custom OpenAI endpoints).
- **Native Android Client:** 100% finished Kotlin application with offline Gradle packaging, Live call mode, and complete avatar studio.

### Fixed
- **Chat Viewport Translucency:** Completely eradicated the black backing store box behind chat bubbles; wallpaper now shines seamlessly through the chat history.
- **Symmetrical Eye Physics:** Synchronized eye dilation and jitter using deterministic mirrored sine wave math.
- **TTS Backtick Word Stripping:** Fixed regex bug in Android text utilities that previously deleted words inside code backticks.
