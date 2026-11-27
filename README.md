<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Rowan — Offline-ready software, desktop tools, and personal digital archives" src="assets/banner-dark.svg" width="100%">
</picture>

# Rowan

I build standalone desktop software and small utilities—mostly for my own desk, and mostly for Windows and the browser. Having watched web services shut down, bookmarks rot, and everyday tools turn into cloud subscriptions, I prefer software that keeps personal data in plain files or local SQLite databases, stays quiet in the background, and still works years later without a server to babysit.

Most of my work is written in **Rust** (Tauri), **Python**, **TypeScript**, **Go**, and **C++20**. Alongside code, I keep essays, poetry, and archived writing at **[rowanjove.top](https://rowanjove.top)**.

[Personal Website (rowanjove.top)](https://rowanjove.top) &nbsp;·&nbsp; [All Repositories](https://github.com/rowanjove?tab=repositories)

## Selected Work

### [ProxyDuck](https://github.com/rowanjove/ProxyDuck)

Process-level network routing and diagnostics for Windows. Transparently directs TCP, UDP, and DNS traffic from selected applications into local SOCKS5 endpoints without altering system-wide proxy settings. Built with a background Windows Service over ACL-protected Named Pipes, WinpkFilter and sing-box TUN data planes, a rule policy simulator, a 10-layer network link doctor with snapshot rollback, and a full-featured CLI (`proxyduck-cli`).

[![ProxyDuck](assets/hero-proxyduck.png)](https://github.com/rowanjove/ProxyDuck)

`Rust` · `Tauri` · `Windows Service` · `WinpkFilter / TUN` · `CLI` &nbsp;—&nbsp; [Source](https://github.com/rowanjove/ProxyDuck) · [Releases](https://github.com/rowanjove/ProxyDuck/releases)

---

### [Browsory · 浏览足迹](https://github.com/rowanjove/Browsory)

Offline browser history archive and analytics across Chromium profiles (Chrome, Edge, Brave, Vivaldi), Firefox databases, and Google Takeout exports. Copies active browser databases via read-only snapshots to sync cleanly without SQLite file locks, indexes tens of thousands of visits with SQLite FTS5 for sub-millisecond full-text search, and provides temporal activity heatmaps, PIN lock protection, and optional local LLM recall.

[![Browsory](assets/hero-browsory.png)](https://github.com/rowanjove/Browsory)

`Rust` · `Tauri 2` · `React` · `SQLite FTS5` · `Windows` &nbsp;—&nbsp; [Source](https://github.com/rowanjove/Browsory) · [Releases](https://github.com/rowanjove/Browsory/releases)

---

### [INKREST · 栖墨](https://github.com/rowanjove/INKREST)

Standalone desktop workspace for long-form fiction writing. Connects story blueprint planning, rich-text manuscript editing, chapter state extraction, vector memory retrieval, and multi-agent drafting with pre-commit quality gates that check narrative continuity, character consistency, and prohibited phrasing before chapters land on disk. Exports clean Markdown, DOCX, EPUB 3, and print-ready PDF.

[![INKREST](assets/hero-inkrest.png)](https://github.com/rowanjove/INKREST)

`Python` · `FastAPI` · `Vue 3` · `Electron` · `SQLite` &nbsp;—&nbsp; [Source](https://github.com/rowanjove/INKREST) · [Releases](https://github.com/rowanjove/INKREST/releases)

---

### [Loomark](https://github.com/rowanjove/Loomark)

Desktop web capture, site monitoring, and research archive. Pairs fast rule-based extraction (`curl_cffi` and Trafilatura) with headless Playwright rendering for dynamic pages, storing captured articles and snapshots in a local SQLite FTS5 database. Runs entirely offline with pure algorithmic rules by default, with an optional decoupled queue for local or cloud LLM summarization.

[![Loomark](assets/hero-loomark.png)](https://github.com/rowanjove/Loomark)

`Python` · `FastAPI` · `Tauri 2` · `React` · `Playwright` · `SQLite FTS5` &nbsp;—&nbsp; [Source](https://github.com/rowanjove/Loomark) · [Releases](https://github.com/rowanjove/Loomark/releases)

## Workbenches & Utilities

### Archiving & Web Capture

Tools for keeping personal copies of web pages, social threads, and reading traces before links disappear.

| Project | Purpose | Stack & Distribution |
|---|---|---|
| **[WebVault](https://github.com/rowanjove/WebVault)** | Captures live Chromium network sessions via CDP into standard WARC 1.1 / WACZ archives, with a local sandbox proxy for 1:1 offline replay and DOM diffing | Rust · Tauri 2 · React · [Releases](https://github.com/rowanjove/WebVault/releases) |
| **[XlikeMind](https://github.com/rowanjove/XlikeMind)** | Incremental local library for X likes and bookmarks with account-boundary checks, media archiving, offline HTML/Markdown ZIP export, and optional AI organization | Chrome MV3 · TypeScript · IndexedDB · [Releases](https://github.com/rowanjove/XlikeMind/releases) |
| **[Postcase&#8209;X](https://github.com/rowanjove/Postcase-X)** | Converts X posts, author threads, and long-form Notes into clean Markdown or offline media ZIP archives directly in the browser *(X帖匣)* | Chrome / Edge MV3 · JavaScript · [Web Store](https://chromewebstore.google.com/detail/x-markdown-exporter/alicknocngkldhijfocddaepnfpgjlee) · [Releases](https://github.com/rowanjove/Postcase-X/releases) |
| **[MarkClip](https://github.com/rowanjove/MarkClip)** | Clips articles, page selections, or multi-highlight notes into Markdown while preserving LaTeX math, code blocks, tables, and bundled images *(页摘)* | Browser Extension · TypeScript · [Releases](https://github.com/rowanjove/MarkClip/releases) |

### Desktop Workbenches & Creative Workflows

Self-contained desktop environments for model orchestration, translation, audio processing, and source-level design.

| Project | Purpose | Stack & Distribution |
|---|---|---|
| **[ModelDeck](https://github.com/rowanjove/ModelDeck)** | Multimodal AI workbench connecting cloud APIs and local inference (Ollama, LM Studio, ComfyUI), backed by a persistent Rust job queue, MCP process pool, DPAPI key storage, and FTS5 search | Rust · Tauri 2 · React 19 · SQLite · [Releases](https://github.com/rowanjove/ModelDeck/releases) |
| **[OCR&#8209;AI&#8209;Translator](https://github.com/rowanjove/OCR-AI-Translator)** | Native Windows translation and five-tone rewriting utility built directly on Win32 and RichEdit (no WebView or Electron), with Snipaste OCR adapter, session history, and DPAPI key storage | C++20 · Win32 · WinHTTP · [Releases](https://github.com/rowanjove/OCR-AI-Translator/releases) |
| **[AI&#8209;Music&#8209;Processor](https://github.com/rowanjove/AI-Music-Processor)** | Offline audio workstation combining mastering polish (LUFS & true-peak control), RVC voice conversion, 4-stem separation (Demucs), and MIDI transcription (Basic Pitch) | Python · PyTorch · Windows · [Releases](https://github.com/rowanjove/AI-Music-Processor/releases) |
| **[Rendora](https://github.com/rowanjove/Rendora)** | Source-first visual editor for HTML/CSS projects; visual canvas adjustments patch CSS rules non-destructively in two-way sync with Monaco and responsive breakpoint checks | TypeScript · Tauri 2 · React · [Releases](https://github.com/rowanjove/Rendora/releases) |
| **[CueVault](https://github.com/rowanjove/CueVault)** | Local prompt library with 52 structured templates, variant switching, in-place placeholder fill, and JSON backups—ships as a ~6.5 MB desktop app or a standalone single HTML file *(提示词库)* | Tauri 2 · Rust · SQLite · HTML · [Releases](https://github.com/rowanjove/CueVault/releases) |
| **[Changkong&nbsp;Daily](https://github.com/rowanjove/changkong-daily-newsroom)** | Four-stage multi-agent journalism workflow and verification specification with isolated contexts, five qualification gates (truth, freshness, dedup, evidence, risk), and pre-publication checks *(长空日报)* | Python · Agent Workflow Spec |

### System, File & Network Tools

Focused utilities for configuration inspection, file hygiene, LAN transfer, and home lab monitoring.

| Project | Purpose | Stack & Distribution |
|---|---|---|
| **[Orthos](https://github.com/rowanjove/Orthos)** | 100% offline configuration inspector and editor for 15+ formats (JSON/5/C/L, YAML, TOML, XML, INI, `.env`, HCL/Terraform, `.gitconfig`) with AST tree view, schema forms, and diffing | Rust · Tauri · JavaScript · [Releases](https://github.com/rowanjove/Orthos/releases) |
| **[StackHome](https://github.com/rowanjove/StackHome)** | Windows file workspace for SQLite indexing, boolean rule-based organization, BLAKE3 exact deduplication, perceptual image similarity, incremental backups, and journaled rollback *(归栈)* | Rust · Tauri · React · SQLite · [Releases](https://github.com/rowanjove/StackHome/releases) |
| **[RunTelos](https://github.com/rowanjove/RunTelos)** | Portable single-EXE Windows launcher for batch scripts, PowerShell, Python tools, executables, and WSL commands with local run history | Rust · Tauri · TypeScript · [Releases](https://github.com/rowanjove/RunTelos/releases) |
| **[LANDrop](https://github.com/rowanjove/LANDrop)** | Single-binary LAN file and clipboard sharing server with zero-compression ZIP streaming, physical NIC detection, QR code pairing, and optional PIN / TLS protection | Go · TypeScript · Embedded Web · [Releases](https://github.com/rowanjove/LANDrop/releases) |
| **[Metaxy](https://github.com/rowanjove/Metaxy)** | Personal cross-device text and file relay using short extraction codes, presigned R2 quarantine uploads, iOS Shortcuts support, and automatic expiry cleanup *(之间门)* | TypeScript · Cloudflare Workers · D1 / R2 · [Releases](https://github.com/rowanjove/Metaxy/releases) |
| **[HomeNode](https://github.com/rowanjove/HomeNode)** | Self-hosted Linux home network dashboard (~35 KB gzipped frontend over a Python stdlib HTTP server) for ARP device discovery, node telemetry, Wi-Fi status, and activity logs | Python stdlib · Vanilla JS · Linux · [Releases](https://github.com/rowanjove/HomeNode/releases) |
| **[CF&#8209;Nexarch](https://github.com/rowanjove/CF-Nexarch)** | Local Windows console for browsing Cloudflare zones, DNS records, and Workers with SQLite caching and confirmation-gated deployments | TypeScript · Electron · SQLite · [Releases](https://github.com/rowanjove/CF-Nexarch/releases) |

## Notes on Software

- **Local by default, network by consent.** Personal history, drafts, credentials, and archives belong on disk in plain files or SQLite (`WAL` + `FTS5`), with secrets sealed through OS facilities (Windows DPAPI). Cloud APIs and AI models are optional adapters—never mandatory dependencies for opening your own data.
- **Inspectable before automatic.** Batch file operations preview an execution plan and write a rollback journal before touching disk; network tools snapshot configuration before applying fixes; AI-assisted workflows keep original sources separate from generated output.
- **Small footprint, long shelf life.** Software should match the weight of the problem it solves—whether that means a native Win32 binary, a single Go executable with embedded assets, a Python standard-library server, or a standalone HTML file that still opens ten years from now.

---

<details>
<summary><b>Explorations &amp; Prototypes</b></summary>
<br>

Early prototypes, creative experiments, and smaller web builds:

- **[Worldara · 世界格](https://github.com/rowanjove/Worldara)** — Structured worldbuilding and canon consistency workspace for long-form fiction and tabletop campaigns, with entity graphs, timelines, and lore verification (`TypeScript · React` · [Releases](https://github.com/rowanjove/Worldara/releases)).
- **[WOL · 轮盘人生](https://github.com/rowanjove/WOL)** — Browser-based life-simulation game driven by spinning fate wheels and shareable seed codes (`TypeScript` · [Live Demo](https://rowanjove.github.io/WOL/) · [Releases](https://github.com/rowanjove/WOL/releases)).
- **[MediaFlow](https://github.com/rowanjove/MediaFlow)** — Edge media link resolver on Cloudflare Workers that extracts origin CDN URLs directly in the browser without proxying media traffic (`TypeScript · Astro · Cloudflare Workers`).
- **[PanNexus · 盘纽](https://github.com/rowanjove/PanNexus)** — Federated multi-source search index prototype built on Nuxt 3, Cloudflare Pages, and D1 SQLite FTS5 (`TypeScript · Vue 3 · Cloudflare D1`).
- **[Pixkin](https://github.com/rowanjove/Pixkin)** — Windows desktop companion with state-machine animations, local tool calling, and live-stream notifications (`Python` · [Releases](https://github.com/rowanjove/Pixkin/releases)).
- **[Personal-Site-Matrix](https://github.com/rowanjove/Personal-Site-Matrix)** — 21 zero-dependency static personal website themes across 4 page types (84 standalone pages in plain HTML/CSS/JS).

</details>
