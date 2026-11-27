<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Rowan. Ideas, systems, and software." src="assets/banner-light.svg" width="100%">
</picture>

I'm Rowan. I build desktop applications, developer tools, and AI-assisted software, mostly for Windows and the browser. Many of them start as something I wanted on my own machine. I'm interested in software architecture, human–computer interaction, and the small design decisions that make a tool worth coming back to.

[Website](https://rowanjove.top) · [Repositories](https://github.com/rowanjove?tab=repositories)

## Selected work

### [ProxyDuck](https://github.com/rowanjove/ProxyDuck)

**Per-application proxy routing for Windows.** Chosen apps go through a local SOCKS5 proxy while the rest of the system stays direct. It comes with a background service, a rule simulator, a CLI, and a network doctor that snapshots settings before it repairs anything.

<sub>Rust · Tauri · WinpkFilter · Windows service&emsp;·&emsp;[Releases](https://github.com/rowanjove/ProxyDuck/releases)</sub>

### [INKREST](https://github.com/rowanjove/INKREST)

**A desktop workspace for writing long-form fiction with AI agents.** Planning, drafting, and revision run as a pipeline of specialized agents with shared story memory. Quality gates check continuity before a chapter is saved, and the author can pause or redirect a run at any point. Exports to DOCX, EPUB, and PDF.

<sub>Python · FastAPI · Vue 3 · Electron · SQLite&emsp;·&emsp;[Releases](https://github.com/rowanjove/INKREST/releases)</sub>

### [Browsory](https://github.com/rowanjove/Browsory)

**One searchable archive for your browser history.** Browsory reads history from Chrome, Edge, Firefox, Arc, and other browsers and keeps it in a single archive on Windows, with full-text search, filters, visit trends, Google Takeout import, and an optional encrypted vault.

<sub>Rust · Tauri 2 · React · SQLite FTS5&emsp;·&emsp;[Releases](https://github.com/rowanjove/Browsory/releases)</sub>

### [ModelDeck](https://github.com/rowanjove/ModelDeck)

**A Windows workbench for chat, image, video, and audio models.** It connects cloud APIs and local servers like Ollama, LM Studio, and ComfyUI in one app. Generation jobs run in a persistent Rust queue, so switching views doesn't interrupt them, and agents call MCP tools behind permission prompts.

<sub>Rust · Tauri 2 · React 19 · SQLite&emsp;·&emsp;[Releases](https://github.com/rowanjove/ModelDeck/releases)</sub>

## More projects

| AI & agents | |
|:--|:--|
| [AgentAtlas](https://github.com/rowanjove/AgentAtlas) | Study workbench for AI agent engineering: linked notes, dependency graphs, and step-through simulations of agent mechanisms |
| [Changkong Daily](https://github.com/rowanjove/changkong-daily-newsroom) | Specification and tooling for a multi-agent newsroom, with staged research and verification gates before anything is published |
| [AI Music Processor](https://github.com/rowanjove/AI-Music-Processor) | Audio workbench for mastering, RVC voice conversion, stem separation, and MIDI transcription |
| [OCR AI Translator](https://github.com/rowanjove/OCR-AI-Translator) | Small native Win32 app for translating and rewriting text with your own AI API, with OCR input through Snipaste |
| [CueVault](https://github.com/rowanjove/CueVault) | Prompt library with templates, variants, and fill-in placeholders, as a desktop app or a single HTML file |

| Web & reading | |
|:--|:--|
| [WebVault](https://github.com/rowanjove/WebVault) | Records browser sessions over Chromium CDP into WARC/WACZ archives, with offline replay and page diffs |
| [Loomark](https://github.com/rowanjove/Loomark) | Web capture and site monitoring for research, with rule-based extraction, Playwright rendering, and full-text search |
| [Rivu](https://github.com/rowanjove/Rivu) | RSS reader for Windows with Atom, JSON Feed, and RSSHub support, full-text search, and saved articles |
| [XlikeMind](https://github.com/rowanjove/XlikeMind) | Chrome extension that turns your X likes and bookmarks into a searchable, exportable library |
| [Postcase-X](https://github.com/rowanjove/Postcase-X) | Exports X posts, threads, and articles to Markdown · [Chrome Web Store](https://chromewebstore.google.com/detail/x-markdown-exporter/alicknocngkldhijfocddaepnfpgjlee) |
| [MarkClip](https://github.com/rowanjove/MarkClip) | Clips articles, selections, or whole pages to Markdown, keeping math, code blocks, and tables intact |

| Developer tools | |
|:--|:--|
| [Rendora](https://github.com/rowanjove/Rendora) | Visual editor for plain HTML/CSS projects. Canvas edits are written back to the stylesheet, and code edits update the canvas |
| [Orthos](https://github.com/rowanjove/Orthos) | Checks and edits config files (JSON, YAML, TOML, XML, INI, .env, HCL, and more) with tree, form, and diff views |
| [RunTelos](https://github.com/rowanjove/RunTelos) | Portable Windows launcher for scripts, commands, executables, WSL tasks, and URLs |
| [CF Nexarch](https://github.com/rowanjove/CF-Nexarch) | Desktop console for Cloudflare zones, DNS records, and Workers, with confirmation before every deploy |

| Files & networks | |
|:--|:--|
| [StackHome](https://github.com/rowanjove/StackHome) | Windows file workspace for indexing, rule-based organizing, duplicate detection, and backups. Batch changes are previewed first |
| [TuXuArchive](https://github.com/rowanjove/TuXuArchive) | Batch classify, rename, and archive images on Windows, with a preview before anything moves |
| [LANDrop](https://github.com/rowanjove/LANDrop) | Single-binary file and text sharing over the local network. Other devices only need a browser |
| [Metaxy](https://github.com/rowanjove/Metaxy) | Relay for moving text and files between devices with short pickup codes, built on Cloudflare Workers, D1, and R2 |
| [HomeNode](https://github.com/rowanjove/HomeNode) | Lightweight home network dashboard for Linux: devices, node status, traffic, and Wi-Fi |

<details>
<summary><b>Experiments &amp; side projects</b></summary>
<br>

Prototypes and small builds, kept public for reference.

- **[Worldara](https://github.com/rowanjove/Worldara)**: worldbuilding workspace for long-form fiction, with entities, timelines, maps, and canon checks
- **[WOL](https://github.com/rowanjove/WOL)**: a small browser game in Chinese where spinning wheels decide a simulated life · [Play](https://rowanjove.github.io/WOL/)
- **[Pixkin](https://github.com/rowanjove/Pixkin)**: desktop companion for Windows with state-machine animations and local tool calls
- **[PanNexus](https://github.com/rowanjove/PanNexus)**: federated search prototype on Nuxt 3, Cloudflare Pages, and D1
- **[MediaFlow](https://github.com/rowanjove/MediaFlow)**: media link resolver running on Cloudflare Workers
- **[Personal-Site-Matrix](https://github.com/rowanjove/Personal-Site-Matrix)**: 21 static personal site templates in plain HTML, CSS, and JavaScript

</details>

## Beyond code

Away from the editor I write essays and the occasional poem, and I've been collecting old posts of mine from forums and platforms that have since shut down. It all lives at [rowanjove.top](https://rowanjove.top), mostly in Chinese.
