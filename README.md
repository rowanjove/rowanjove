<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Rowan — Software &amp; writing" src="assets/banner-light.svg" width="100%">
</picture>

I’m Rowan. I write software, mostly for Windows and the web. I also write [essays and the occasional poem](https://rowanjove.top/), mostly in Chinese.

I’ve been piecing together an archive of my old posts. Some of the forums I wrote on are gone now. That probably explains why so many of my projects are about keeping a copy of something.

## Selected work

### [Browsory](https://github.com/rowanjove/Browsory) · Offline browser history archive

<a href="assets/Browsory.png"><img align="right" width="40%" src="assets/Browsory.png" alt="Browsory home dashboard showing recent visits, sessions, and search"></a>

Collects history from Chrome, Edge, Brave, Vivaldi, Opera, Arc, Firefox and Zen into one SQLCipher-encrypted archive on your machine. Snapshots active browser databases read-only without closing your browsers, indexes visits with FTS5 and trigram search, and supports versioned offline page snapshots.

Protected by Windows DPAPI or an independent passphrase, with atomic deletion that prevents deleted pages from returning on future imports, plus opt-in AI recall with outbound field preview.

[Download](https://github.com/rowanjove/Browsory/releases/latest) · [English guide](https://github.com/rowanjove/Browsory/blob/HEAD/README_EN.md)

<br clear="all">

### [ModelDeck](https://github.com/rowanjove/ModelDeck) · Lightweight multimodal AI workbench

<a href="assets/ModelDeck.png"><img align="right" width="40%" src="assets/ModelDeck.png" alt="ModelDeck multimodal chat and workbench interface"></a>

A Tauri v2 desktop workbench that connects cloud APIs and local inference servers (Ollama, LM Studio, ComfyUI, vLLM) without bundling heavy model weights or a Python runtime.

Includes a persistent Rust background job queue with crash recovery, native ComfyUI workflow bridging, a singleton MCP process pool, DPAPI credential storage and FTS5 search.

[Download](https://github.com/rowanjove/ModelDeck/releases/latest) · [Source](https://github.com/rowanjove/ModelDeck)

<br clear="all">

### [LANDrop](https://github.com/rowanjove/LANDrop) · File transfers over Wi-Fi

<a href="assets/LANDrop.jpg"><img align="right" width="40%" src="assets/LANDrop.jpg" alt="LANDrop showing nearby devices, queued files and shared text"></a>

To get a batch of photos off a phone, run LANDrop on a computer and scan the QR code with the phone. The transfer goes over your local network, and the phone only needs a browser.

The same page works in both directions. Drop a file into the queue on your computer or paste a link you want to open on another device.

[Download](https://github.com/rowanjove/LANDrop/releases/latest) · [English guide](https://github.com/rowanjove/LANDrop/blob/HEAD/README.en.md)

<br clear="all">

### [Stratcast-Alpha](https://github.com/rowanjove/Stratcast-Alpha) · CS2 analytics and tournament simulator

<a href="assets/Stratcast-Alpha.png"><img align="right" width="40%" src="assets/Stratcast-Alpha.png" alt="Stratcast-Alpha CS2 predictive analytics workbench"></a>

A local Counter-Strike 2 prediction workbench combining bitemporal point-in-time SQLite storage, a 128-state map veto DP model, Valve Swiss rule simulation and calibrated M0–M12 ensembles.

Simulate custom tournaments, optimize Major Pick'Em brackets with branch-and-bound search, and run CPU or CUDA Monte Carlo simulations with reproducible CLI output.

[Download](https://github.com/rowanjove/Stratcast-Alpha/releases/latest) · [English guide](https://github.com/rowanjove/Stratcast-Alpha/blob/HEAD/README_EN.md)

<br clear="all">

### [INKREST](https://github.com/rowanjove/INKREST) · A workspace for long fiction

<a href="assets/INKREST.png"><img align="right" width="40%" src="assets/INKREST.png" alt="INKREST chapter list, manuscript editor and revision tools"></a>

By chapter thirty, it’s easy to forget what a character knew in chapter three. INKREST keeps the outline, character notes and manuscript together so you can check the details as you write.

AI agents can draft scenes and flag continuity problems. Pause a run to revise a passage yourself, then export the manuscript as DOCX, EPUB or PDF.

[Download](https://github.com/rowanjove/INKREST/releases/latest) · [English guide](https://github.com/rowanjove/INKREST/blob/HEAD/README.en.md)

<br clear="all">

### [Postcase](https://github.com/rowanjove/Postcase-X) · Saving threads from X

<a href="assets/Postcase-X.png"><img align="right" width="40%" src="assets/Postcase-X.png" alt="Light, dark and floating export panels in Postcase"></a>

Open a thread on X and scroll to load the posts you want to keep. Postcase gathers the author’s posts into one Markdown file, complete with quotes, images and links back to the originals.

Copy the text straight into your notes, or save a ZIP with the images alongside the text. Pairs with [XlikeMind](https://github.com/rowanjove/XlikeMind) when you want to incrementally archive likes and bookmarks.

[Download](https://github.com/rowanjove/Postcase-X/releases/latest) · [English guide](https://github.com/rowanjove/Postcase-X/blob/HEAD/README.en.md) · [Chrome Web Store](https://chromewebstore.google.com/detail/x-markdown-exporter/alicknocngkldhijfocddaepnfpgjlee)

<br clear="all">

---

<details>
<summary><b>More projects by subject</b></summary>

**Reading & archiving**<br>
[MarkClip](https://github.com/rowanjove/MarkClip) *(web clipper)* · [Rivu](https://github.com/rowanjove/Rivu) *(RSS reader)* · [WebVault](https://github.com/rowanjove/WebVault) *(WARC replay)* · [Loomark](https://github.com/rowanjove/Loomark) *(research crawler)* · [XlikeMind](https://github.com/rowanjove/XlikeMind) *(X likes & bookmarks library)*

**Market research**<br>
[Chengxuan](https://github.com/rowanjove/Chengxuan) *(Windows watchlists and end-of-day reviews for Shanghai stocks, ETFs and index funds)*

**Desktop utilities**<br>
[Orthos](https://github.com/rowanjove/Orthos) · [RunTelos](https://github.com/rowanjove/RunTelos) · [StackHome](https://github.com/rowanjove/StackHome) · [TuXuArchive](https://github.com/rowanjove/TuXuArchive) · [OCR AI Translator](https://github.com/rowanjove/OCR-AI-Translator)

**Networks & file sharing**<br>
[ProxyDuck](https://github.com/rowanjove/ProxyDuck) · [HomeRadar](https://github.com/rowanjove/HomeRadar) · [Metaxy](https://github.com/rowanjove/Metaxy) · [CF-Nexarch](https://github.com/rowanjove/CF-Nexarch)

**Development**<br>
[Rendora](https://github.com/rowanjove/Rendora) · [AgentAtlas](https://github.com/rowanjove/AgentAtlas) · [Personal Site Matrix](https://github.com/rowanjove/Personal-Site-Matrix)

**AI & media**<br>
[CueVault](https://github.com/rowanjove/CueVault) · [AI Music Processor](https://github.com/rowanjove/AI-Music-Processor) · [Changkong Daily](https://github.com/rowanjove/changkong-daily-newsroom) · [Douyin Live Helper](https://github.com/rowanjove/Douyin-Live-Helper)

**Games & simulations**<br>
[WOL](https://github.com/rowanjove/WOL)

**Experiments**<br>
[Worldara](https://github.com/rowanjove/Worldara) · [Pixkin](https://github.com/rowanjove/Pixkin) · [PanNexus](https://github.com/rowanjove/PanNexus) · [MediaFlow](https://github.com/rowanjove/MediaFlow)

</details>

---

[Writing ↗](https://rowanjove.top/) &nbsp; · &nbsp; [All repositories ↗](https://github.com/rowanjove?tab=repositories)
