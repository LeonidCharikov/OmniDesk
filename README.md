<div align="center">
  <img src="public/icon.svg" alt="OmniDesk Logo" width="72" height="72" />
  <h1>OmniDesk</h1>
  <p><strong>The 100% Offline-First Desktop & Web Multi-Tool Workstation</strong></p>
  <p>
    145 integrated utilities (139 cross-platform + 6 native Desktop-Only tools) for files, code, math, science, finance, planning, gaming &amp; reflex training, and OS automation — running locally in memory or natively via Tauri v2 with zero server telemetry.
  </p>

  <p>
    <a href="https://leonidcharikov.github.io/OmniDesk/">
      <img src="https://img.shields.io/badge/Live%20Web%20App-Launch%20in%20Browser-4F46E5?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Launch OmniDesk Live Web App" />
    </a>
    <a href="https://leonidcharikov.github.io/omnidesk.html">
      <img src="https://img.shields.io/badge/Website-Presentation-8B5CF6?style=for-the-badge&logo=githubpages&logoColor=white" alt="OmniDesk Presentation Website" />
    </a>
    <img src="https://img.shields.io/badge/Tools-145%20Integrated-6366f1?style=for-the-badge" alt="145 Tools" />
    <img src="https://img.shields.io/badge/Tauri-v2-24C8DB?style=for-the-badge&logo=tauri&logoColor=white" alt="Tauri v2" />
    <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19" />
    <img src="https://img.shields.io/badge/TypeScript-7.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS v4" />
    <img src="https://img.shields.io/badge/Languages-5%20Locales-10B981?style=for-the-badge" alt="5 Languages" />
    <img src="https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge" alt="MIT License" />
  </p>

  <p>
    <strong>🚀 Live Web App (Run in Browser):</strong> <a href="https://leonidcharikov.github.io/OmniDesk/">https://leonidcharikov.github.io/OmniDesk/</a><br />
    <strong>🌐 Project Presentation:</strong> <a href="https://leonidcharikov.github.io/omnidesk.html">https://leonidcharikov.github.io/omnidesk.html</a><br />
    <strong>💻 Source &amp; Desktop Releases:</strong> <a href="https://github.com/LeonidCharikov/OmniDesk">https://github.com/LeonidCharikov/OmniDesk</a>
  </p>

  <p>
    <a href="https://leonidcharikov.github.io/OmniDesk/">Live Web App</a> •
    <a href="https://leonidcharikov.github.io/omnidesk.html">Presentation Website</a> •
    <a href="https://github.com/LeonidCharikov/OmniDesk">GitHub Repo</a> •
    <a href="#-visual-showcase">Visual Showcase</a> •
    <a href="#-key-highlights">Key Highlights</a> •
    <a href="#-complete-tool-catalog-145-tools">Tool Catalog (145)</a> •
    <a href="#-themes-widgets--localization">Themes & Widgets</a> •
    <a href="#-quick-start">Quick Start</a> •
    <a href="#-project-structure">Project Structure</a>
  </p>
</div>

<br />

<div align="center">
  <a href="docs/videos/all-tools.webp">
    <img src="docs/videos/all-tools.webp" alt="OmniDesk Main Workspace — All 145 Tools" width="100%" />
  </a>
  <br />
  <sub><strong>Main Workspace:</strong> Categorized 145-tool grid (139 cross-platform + 6 Desktop-Only Tauri tools) with instant search, favorites, recently used tools, language switcher, and local offline sandbox status.</sub>
</div>

---

## ✨ Key Highlights

| Capability | Details |
| :--- | :--- |
| 🔒 **Privacy, Storage Audit & Full Workspace Backup** | Every file edit, hash, PDF edit, QR scan, image compression, and color conversion runs 100% locally in memory with zero cloud telemetry. On the **Tauri Desktop** build, also includes **Full Workspace Backup** (settings + Calendar, Kanban, Notes, Expenses, Habits, Shopping List, Flashcards) and **AES-256-GCM encrypted bundles** (stripped on Web so browser users stay focused on individual tools). |
| ⚡ **Dual Runtime (Tauri v2 Desktop + Web), Workers & Auto-Updater** | Native **Tauri v2** desktop app (with **signed GitHub Releases Auto-Updater**, multi-monitor-safe **persistent window geometry**, transparent click-through **Crosshair Overlay window**, double-click titlebar maximize/restore, `sysinfo` hardware telemetry, OS tray mode, file associations & quick Web/GitHub links) or instant zero-install browser web app. Heavy dependencies (`pdf-lib`, `tesseract.js`, MCP client), **Web Workers** (batch photo compression & cryptographic hashing), and **IndexedDB** tool storage keep the UI responsive with minimal RAM usage. |
| 🖨️ **Built-In Document & Media Printing** | Print directly via native OS print dialogs without popup blockers from **PDF Studio**, **Resume / CV Builder**, **Chart & Statistics Graph Studio**, **Solution Dilution Planner** (bench sheets), **Image Editor**, **Text & Markdown Editor**, **Markdown Preview**, **Notes**, **Diagram Editor**, **Invoice Generator**, **Screenshot Annotator**, **Sketchpad**, and **QR Code Generator**. |
| 🧭 **Extended Command Palette & Customizable Shortcuts** | Press `Ctrl+K` (`⌘K`) to search across **145 tools** (auto-filtered to the active Web or Desktop runtime), saved **Notes**, **Calendar events**, **Settings tabs**, and **Themes**. Rebind built-in actions or assign custom keyboard shortcuts to any tool in **Settings → Shortcuts** (press `Shift+?` for cheat sheet). |
| 🔄 **Offline Multi-Format Converter Hub** | CloudConvert-style **Offline Format Catalog** & **multi-file batch queue** covering **6 categories** 100% locally in memory: **Video** (`MP4`/`WebM`/`MOV` → `WebM`, animated `GIF`, `WAV` audio, frame capture), **Audio** (`MP3`/`WAV`/`OGG`/`FLAC`/`M4A`/`AAC` → `WAV`/`AIFF`/`WebM`), **Images** (`PNG`/`JPG`/`WebP`/`AVIF`/`GIF`/`BMP`/`SVG`/`ICO` → `WebP`/`PNG`/`JPG`/`GIF`/`BMP`/`ICO`/`PDF`/`SVG`), **Documents** (`DOCX`/`PDF`/`MD`/`HTML`/`TXT`/`RTF`), **Spreadsheets & Data** (`XLSX`/`XLS`/`ODS`/`CSV`/`TSV`/`JSON`/`YAML`/`XML`/`MD`/`HTML`), and **Archives** (`ZIP` ↔ `TAR` ↔ `TAR.GZ` ↔ `GZ` with extraction & batch ZIP download). |
| 🎮 **Gaming, Reflex & Desktop Crosshair Suite** | Built-in offline arcade & FPS warm-up lab featuring **Snake Arcade**, **7-bag SRS Tetris Classic**, **Reaction Time & Timing Lab**, **Aim Trainer Studio**, and **Mouse CPS / Polling Rate / Double-Click Switch Lab**, plus a native Tauri **Crosshair Overlay Studio** *(Desktop Only)* with transparent click-through rendering, multi-monitor selection, global `F1`–`F12` toggle hotkey, 15 game presets, and share codes. |
| 🔗 **Cross-Tool Piping & Smart Drag-and-Drop** | Pipe outputs directly between compatible tools with **Send to...** (`toolPipeService`), or drag & drop any file anywhere on the window to launch the **Smart Drop Router** with matching tools and 1-click **Load Sample** demos. |
| 💱 **Universal Multi-Currency Engine & Starter Presets** | Configure a global default currency across 15+ world currencies (`CZK`, `EUR`, `USD`, `GBP`, `CHF`, `PLN`, `JPY`, `CNY`, etc.) synced across finance tools, Invoice Generator, and sidebar widgets, plus 1-click **Workspace Starter Presets** (*Developer*, *Student & Science*, *Finance & Daily*). |
| 🎨 **12 Themes & Adaptive Mini-Widgets *(Desktop)*** | Switch seamlessly between **9 curated dark palettes** and **3 light palettes** (*Clean Light*, *Warm Paper* & *Soft Sage*) across both Desktop and Web, while the **Tauri Desktop** app adds 7 sidebar mini-widgets with automatic **compact tabbed mode** on smaller screens and subtle non-blocking **Toast notifications**. |
| 🤖 **MCP Bridge *(Desktop App Only)*** | Exclusive to the **Tauri Desktop** build (stripped from the Web version): connect AI assistants (Claude Desktop, Cursor, VS Code, Windsurf) via WebSocket or Tauri `stdio` IPC to **43 MCP tools** — including **Chart Studio**, **Diagram Studio (Flowcharts / Architecture / UML / SQL ERD / Mermaid)**, **2D Function Grapher**, **Simple Flashcards**, **SQL Playground**, **Desktop Hardware / Ports / Network Diagnostics**, **Crosshair Overlay Presets**, File & Data Conversion, Snippet Vault, Hashing/Encoding, SVG Optimization, Safe Math, Mock Data, Lorem Ipsum, Calendar, Tasks, Notes, System Telemetry, Tool Navigation, and Clipboard Sync — with **Connected Tools**, **MCP Log**, and interactive setup tutorial. |
| 🌍 **5 Built-In Languages with Crisp SVG Flags** | Instant localization across **English** (`en`, default), **Čeština** (`cs`), **Deutsch** (`de`), **Español** (`es`), and **Русский** (`ru`) with cross-platform inline SVG flag icons (rendered identically on Windows, macOS, Linux, and web) and automated i18n checks. |

---

## 🎬 Visual Showcase

### 📊 Chart & Statistics Graph Studio
Interactive Excel-style chart studio across 17 chart families &amp; 35 subtypes (Column, Bar, Area, XY Scatter &amp; Trendline, Waterfall, Treemap, Sunburst, Heatmap, Combo Bar + Line, Polar Area &amp; more) with live customization and PNG/SVG/CSV/Print export.

<div align="center">
  <a href="docs/videos/charts.webp">
    <img src="docs/videos/charts.webp" alt="Chart & Statistics Graph Studio" width="100%" />
  </a>
</div>

<br />

### 🔀 Diagram Studio (SQL ERD, UML & Flowcharts)
Visual diagramming canvas with SQL ERD tables (`PK`/`FK`/`UQ`/`NN` &amp; bidirectional DDL import/export), UML Class/Use-Case/Component diagrams, Flowcharts &amp; System Architecture, port-to-port connectors, auto-layout, Mermaid &amp; 2× PNG/SVG export.

<div align="center">
  <a href="docs/videos/diagram.webp">
    <img src="docs/videos/diagram.webp" alt="Diagram Studio (SQL ERD, UML & Flowcharts)" width="100%" />
  </a>
</div>

<br />

### 🖥️ System Hardware Monitor & PC Specs *(Desktop Only)*
Native Tauri v2 hardware readout (CPU, GPU/VRAM, RAM modules, motherboard, OS/kernel), live CPU/memory/storage gauges, per-thread CPU load bars, mounted storage drives, thermal sensors &amp; sortable active OS processes.

<div align="center">
  <a href="docs/videos/system-monitor.webp">
    <img src="docs/videos/system-monitor.webp" alt="System Hardware Monitor & PC Specs" width="100%" />
  </a>
</div>

<br />

### 🎯 Crosshair Overlay Studio *(Desktop Only — Screenshot)*
Transparent, always-on-top, click-through desktop gaming crosshair overlay with multi-monitor selection, global `F1`–`F12` toggle hotkey, 15 built-in game presets (CS2, Valorant, Apex Legends, Rust &amp; more), live preview test surfaces, visual editor &amp; shareable codes.

<div align="center">
  <a href="docs/screenshots/crosshair.png">
    <img src="docs/screenshots/crosshair.png" alt="Crosshair Overlay Studio (Desktop Only)" width="100%" />
  </a>
</div>

<br />

### 📄 PDF Studio & Visual Editor
Direct text editing, image embedding, whiteout, redaction, signatures, watermarks &amp; page management.

<div align="center">
  <a href="docs/videos/pdf-editor.webp">
    <img src="docs/videos/pdf-editor.webp" alt="PDF Studio & Visual Editor" width="100%" />
  </a>
</div>

<br />

### 📅 Calendar & Planner
Month, Week &amp; Day views with hourly slots, instant search, working-days leave calculator &amp; `.ICS` export.

<div align="center">
  <a href="docs/videos/calendar.webp">
    <img src="docs/videos/calendar.webp" alt="Calendar & Planner" width="100%" />
  </a>
</div>

<br />

### 💱 Currency Converter & Crypto Tracker
Offline-ready forex cross-rates across 19+ fiat currencies plus live cryptocurrency &amp; portfolio tracking.

<div align="center">
  <a href="docs/videos/currency-converter.webp">
    <img src="docs/videos/currency-converter.webp" alt="Currency Converter & Crypto Tracker" width="100%" />
  </a>
</div>

<br />

### 🎨 Color Picker, Wheel & Charts Studio
Classic HSV picker, interactive color wheel, Tailwind/Material/Web-Safe charts, 7 harmony schemes &amp; live RGB ↔ Hex converter.

<div align="center">
  <a href="docs/videos/color-picker.webp">
    <img src="docs/videos/color-picker.webp" alt="Color Picker, Wheel & Charts Studio" width="100%" />
  </a>
</div>

<br />

### 📈 2D Function Grapher & Plotter
Multi-function expressions, drag pan &amp; zoom, point inspector with tangent slope &amp; PNG export.

<div align="center">
  <a href="docs/videos/function-grapher.webp">
    <img src="docs/videos/function-grapher.webp" alt="2D Function Grapher & Plotter" width="100%" />
  </a>
</div>

<br />

### 🧪 Chemistry & Periodic Table (118 Elements)
Full 18-column IUPAC periodic table with state &amp; orbital filters, molar mass parser &amp; solution molarity solver.

<div align="center">
  <a href="docs/videos/periodic-table.webp">
    <img src="docs/videos/periodic-table.webp" alt="Chemistry & Periodic Table (118 Elements)" width="100%" />
  </a>
</div>

<br />

### 🎨 Settings & Appearance — 12 Live Themes & Workspace Starter Presets
Instant switching across 9 curated dark palettes and 3 daylight palettes (*Clean Light*, *Warm Paper* &amp; *Soft Sage*) plus 1-click Workspace Starter Presets.

<div align="center">
  <a href="docs/videos/themes.webp">
    <img src="docs/videos/themes.webp" alt="Settings & Appearance — 12 Live Themes & Workspace Starter Presets" width="100%" />
  </a>
</div>

<br />

### ⚙️ Settings & Appearance — Currency, Widgets, Privacy, MCP Bridge, Shortcuts, Backup, Languages & Updates
Configure default currency, sidebar mini-widgets, offline simulation &amp; storage audit, MCP Bridge, custom keyboard shortcuts, JSON &amp; AES-256-GCM encrypted backups, 5 interface languages &amp; desktop auto-updates.

<div align="center">
  <a href="docs/videos/settings.webp">
    <img src="docs/videos/settings.webp" alt="Settings & Appearance — Currency, Widgets, Privacy, MCP Bridge, Shortcuts, Backup, Languages & Updates" width="100%" />
  </a>
</div>

---

## 🛠️ Complete Tool Catalog (145 Tools)

OmniDesk organizes **139 cross-platform tools** and **6 native Desktop-Only tools** across **12 categories** (Desktop-Only tools are automatically shown in the Tauri v2 Desktop app and hidden in the Web/PWA build) plus the **Everyday Basics** (`44` tools) quick filter.

<details open>
<summary><strong>📁 1. Files, Media &amp; Documents (15 Tools)</strong></summary>

1. **Text & Markdown Editor (`.txt` / `.md`)** — Selective font sizing, headings, alignment, regex search & replace, direct printing, and local file saving.
2. **PDF Studio & Visual Editor** — Direct PDF text editing, image embedding, whiteout, redaction, highlighters, freehand pen, signatures, watermarks, multi-page printing & page tools.
3. **PDF Toolkit (Merge, Split & Rotate)** — Locally merge multiple PDFs, split/extract custom page ranges (e.g. `1-3, 5`), or rotate all pages and save offline.
4. **Multi-Format Converter (Offline Hub)** — CloudConvert-style format catalog & multi-file batch queue with inline previews, per-file settings, ZIP bundling, and 1-click sample demos across **Video** (`MP4`/`WebM`/`MOV` → `WebM`, animated `GIF`, `WAV`, `PNG`/`JPG`/`WebP` frames), **Audio** (`MP3`/`WAV`/`OGG`/`FLAC`/`M4A`/`AAC`/`OPUS` → `WAV`/`AIFF`/`WebM`), **Images** (`PNG`/`JPG`/`WebP`/`AVIF`/`GIF`/`BMP`/`ICO`/`SVG` → `WebP`/`PNG`/`JPG`/`GIF`/`BMP`/`ICO`/`PDF`/`SVG`), **Documents** (`DOCX`/`PDF`/`MD`/`HTML`/`TXT`/`RTF` + `PDF → PNG/JPG` pages), **Spreadsheets & Data** (`XLSX`/`XLS`/`ODS`/`CSV`/`TSV`/`JSON`/`YAML`/`XML` + Markdown/HTML tables), and **Archives** (`ZIP` ↔ `TAR` ↔ `TAR.GZ` ↔ `GZ` + file extraction).
5. **CSV & Spreadsheet Grid Editor** — Inline spreadsheet editor for CSV/TSV files with delimiter detection, sorting, row filtering, duplicate removal, live column sum/avg/min/max stats, and CSV/JSON/Markdown export.
6. **Offline Resume / CV Builder** — Build ATS-friendly resumes privately with Modern, Classic & Compact templates, IndexedDB auto-save, live A4 preview, native Print/PDF, standalone HTML export, and JSON backup/restore.
7. **OCR Scanner** — Extract editable text from images locally using Tesseract.js with multi-language selection, live progress bar, and confidence metrics.
8. **Image Editor** — Automatic full-image **Fit View** canvas scaling (no viewport clipping), crop, resize, rotate, brightness/contrast filters, watermarks, printing & export.
9. **Photo Compressor & EXIF Stripper** — Batch compress photos by quality or target KB while stripping GPS/camera EXIF metadata.
10. **Screenshot Annotator** — Add text callouts and annotations to screenshots with PNG export and direct printing.
11. **Quick Sketchpad & Signature Pad** — HTML5 canvas drawing, brush controls, baseline guide, transparent PNG export & printing.
12. **Audio Editor & Trimmer** — Interactive waveform trimming, cutting, silence insertion, fade in/out, normalization, speed & reverse.
13. **Offline Voice Recorder & Audio Memos** — Record microphone audio with live visualizer and WebM export.
14. **Screen & Webcam Recorder** — Local screen or webcam capture with optional microphone audio and WebM download.
15. **Markdown Preview & Export** — Live Markdown rendering with one-click HTML export and clean paper printing.

</details>

<details>
<summary><strong>&lt;/&gt; 2. Programming &amp; Developer Suite (25 Tools)</strong></summary>

1. **Hash, HMAC & Checksum Suite** — Real-time MD5, SHA-1, SHA-2, SHA-3, Keccak, CRC-32, Adler-32 & keyed HMAC for text or files.
2. **AES Cipher & PBKDF2 Studio** — Encrypt/decrypt text and local `.enc` files with AES-GCM, AES-CBC & AES-CTR (`128/192/256-bit`) and PBKDF2 key derivation.
3. **File Inspector & Hash** — Binary hex dump, MIME inspection, and cryptographic checksums.
4. **Base32 / Base58 / Base64 & Web Encoder** — Encode/decode Base32, Base58, Base64URL, HTML entities, URL params & Unicode escapes.
5. **UUID (v1–v7), ULID & NanoID Generator** — Bulk ID generation plus timestamp/metadata decoding.
6. **JWT Decoder** — Inspect JSON Web Token headers and payloads locally with live `exp`/`nbf`/`iat` validation and optional local HMAC (`HS256`) signature verification.
7. **JSON Formatter & Validator** — Beautify, minify & validate JSON payloads.
8. **JSONPath Query Explorer** — Filter and extract JSON structures interactively using JSONPath expressions.
9. **Structured Data & TypeScript Generator** — Convert between JSON, YAML (`js-yaml`), TOML & CSV or generate TypeScript interfaces & JSON Schema.
10. **XML Formatter & Validator** — Browser-native XML parsing, error reporting & pretty printing.
11. **YAML Formatter & Validator** — Full YAML 1.2 validation, formatting, and JSON ↔ YAML conversion powered by `js-yaml`.
12. **CSS / HTML / JavaScript Minifier** — Minify or beautify CSS, HTML, JS, and JSON locally with live byte-savings statistics.
13. **Unix Timestamp & Epoch Converter** — Live epoch clock, `s/ms/µs/ns` conversion, date arithmetic & batch parsing.
14. **Markdown Table Generator** — Convert delimited rows into clean Markdown tables.
15. **Regex Builder & Live Tester** — Interactive regular expression tester with live match highlighting, capture groups, replacement preview, flag controls & starter presets.
16. **Text & File Diff Checker** — Line-by-line side-by-side and inline diff comparison.
17. **Number Base, Bitwise & UTF-8 Byte Converter** — Arbitrary-precision `BigInt` conversion (bases `2–36`), two's complement, bitwise ops & live UTF-8 Text ↔ HEX/BIN/DEC/Base64 byte view.
18. **Cron Expression Builder & Simulator** — Visual 5-field cron editor with upcoming execution timestamps.
19. **IPv4 / IPv6 Subnet & CIDR Calculator** — Network/broadcast addresses, netmasks, host ranges & subnet splitting.
20. **Chmod Calculator & HTTP / MIME / ASCII** — Interactive Unix permissions calculator and searchable protocol/MIME/ASCII tables.
21. **SQL Playground** — Run local SQL `SELECT`, `WHERE`, `JOIN`, `GROUP BY`, `ORDER BY`, `LIMIT`, and aggregate queries directly against JSON datasets without a server.
22. **Mock Data & Test Dataset Generator** — Generate deterministic seeded JSON, CSV, or SQL `INSERT` datasets (up to 1,000 rows) with customizable schemas offline.
23. **Local Code & Shell Snippet Vault** — IndexedDB-persisted snippet library with search, language/favorite filters, live `{{variable}}` template placeholders, and JSON backup/import.
24. **API Tester** — Dispatch HTTP `GET/POST/PUT/DELETE` requests and inspect JSON/text responses.
25. **Git Tools** — Conventional Commit builder, `.gitignore` template generator, Git command cheatsheet & interactive diff viewer.

</details>

<details>
<summary><strong>📅 3. Planning, Productivity &amp; Learning (10 Tools)</strong></summary>

1. **Calendar & Planner** — Month, Week & Day views, hourly time slots, event search, working-days leave calculator & `.ICS` export.
2. **Pomodoro, Stopwatch & Timer** — Focus/break intervals with audio alerts, countdown timer & lap-split stopwatch.
3. **World Timezones & Meeting Planner** — Multi-city world clock with interactive meeting-hour scrubber.
4. **Smart Shopping List & Checklist** — Categorized shopping checklist with quick presets, estimated total & active currency formatting.
5. **To-do / Kanban Board** — Organize tasks across Planned, In Progress & Done columns.
6. **Notes Workspace** — Searchable multi-note workspace with automatic local persistence.
7. **Date Difference, Age & Countdown** — Exact age breakdown, days between dates, date offsets & persisted event countdowns.
8. **Habit Tracker & Streak Grid** — 7-day rolling habit check-in grid with automatic streak counters and quick presets.
9. **Packing & Travel Checklists** — 5 reusable trip templates (Weekend, Beach, Carry-On, Camping, Daily Gym) + custom items.
10. **Simple Flashcards (Study Deck)** — Create custom Q&A study decks, flip cards & track mastery queues offline.

</details>

<details>
<summary><strong>📐 4. Mathematics &amp; Statistics (24 Tools)</strong></summary>

1. **Standard & Scientific Calculator** — Classic 5×4 keypad with aligned scientific panel (`2nd` shift, `DEG`/`RAD`), trigonometry, logarithms, powers, memory registers (`MC`/`MR`/`M+`/`M-`), keyboard support & calculation history.
2. **Equation & System Solver** — Polynomial root finder (real & complex roots via Durand-Kerner), linear systems $Ax = b$ with Gaussian elimination steps, and numerical $f(x) = 0$ root finding (Bisection / Newton-Raphson).
3. **Calculus Workbench** — Numerical first & second derivatives, definite integrals with shaded SVG area, left/right limits & Taylor polynomial overlays.
4. **Probability Distributions & Hypothesis Testing** — Normal, Student-$t$, Chi-Square, Binomial & Poisson PDF/CDF curves plus two-proportion A/B significance testing.
5. **Regression & Curve Fitting** — Fit linear, quadratic, cubic, exponential, logarithmic, or power models to X/Y datasets with $R^2$, residuals & predictions.
6. **Vector & 3D Geometry Calculator** — Dot/cross products, angle, projection, unit vectors, 3-point plane equations & interactive isometric 3D preview.
7. **Complex Numbers & Polar Form Studio** — Arithmetic, rectangular ↔ polar conversion, De Moivre powers & $n$-th roots with live Argand plane plotting.
8. **Geometry & Trigonometry Solver** — Solve SSS/SAS/ASA/AAS triangles (Law of Sines/Cosines) plus 2D & 3D area, perimeter, surface area & volume calculators.
9. **Exact Fraction & Rational Calculator** — Arbitrary-precision `BigInt` fraction arithmetic, mixed numbers, repeating decimal conversion (`0.(3)`) & continued fractions.
10. **Boolean Algebra & Truth Table Studio** — Logic parser, truth tables, 2–4 variable Gray-code Karnaugh maps, canonical minterms/maxterms & Quine-McCluskey SOP simplification.
11. **Unit-Aware Formula Scratchpad** — Multi-line live calculation notepad where variables flow line-to-line with automatic unit conversions.
12. **Error Propagation & Significant Figures** — Combined uncertainty $\delta f$ via numerical partial derivatives, variance share breakdown & significant-figures analyzer/rounder.
13. **Linear Programming 2D Feasible Region & Optimizer** — Maximize/minimize $Z = c_1x + c_2y$ subject to linear inequalities with an interactive feasible polygon & optimal vertex table.
14. **ODE Solver (RK4 vs. Euler) & Slope Field Studio** — Solve first-order differential equations $y' = f(x, y)$ with 4th-order Runge-Kutta vs. Euler curves and an SVG direction field.
15. **Graph Theory & Shortest Path Playground** — Weighted directed/undirected graphs with Dijkstra shortest path, Kruskal MST, BFS traversal & Topological Sort.
16. **Sequences, Series & Convergence Explorer** — Arithmetic, Geometric, Fibonacci, $p$-Series & custom $a(n)$ formulas with partial sums, ratio test & convergence indicators.
17. **Dynamic Matrix Calculator (`1×1` to `6×6`)** — Multiplication ($A \times B$, $B \times A$), determinants, inverses, transpose & trace.
18. **2D Function Grapher & Plotter** — Plot $f(x)$, $g(x)$, $h(x)$ with pan/zoom, point tangent slope inspection & PNG export.
19. **LaTeX Formula Visualizer** — Live math preview, symbol palette, equation library & SVG/MathML export.
20. **Statistics & Data Analysis** — Mean, median, mode, variance, standard deviation, quartiles (`Q1`/`Q3`/`IQR`) & histograms.
21. **Combinatorics & Number Theory (Modular / CRT)** — Permutations, combinations ($nCr$), GCD/LCM, primes, modular exponentiation & inverse, Bézout identity, Euler totient $\varphi(n)$ & Chinese Remainder Theorem.
22. **Simple Percentage & Ratio Calculator** — Everyday percentage modes (`X% of Y`, `% change`, `+/- %`) and proportional aspect-ratio solver.
23. **Grade & Weighted Average Calculator** — Weighted course averages, 4.0 GPA scale & Final Exam Target Score solver.
24. **Chart & Statistics Graph Studio** — Interactive Excel-style chart studio supporting **17 chart families** & **35 subtypes** (Column, Bar, Line, Area, Pie/Donut/Semi-Donut, XY Scatter/Trendline $R^2$/Bubble, Histogram & Pareto, Box & Whisker, Waterfall, Funnel, Radar, Treemap, Sunburst, Heatmap, Stock OHLC Candlestick, Combo, Polar Rose) with live spreadsheet editor, CSV/TSV/Excel/JSON import, descriptive series stats & 2× PNG/SVG/CSV/Print export.

</details>

<details>
<summary><strong>🧪 5. Chemistry &amp; Biology (11 Tools)</strong></summary>

1. **Chemistry & Periodic Table (118 Elements)** — Official 18-column IUPAC table, orbital block filters, molar mass parser & solution molarity ($c = n/V$).
2. **Chemical Equation Balancer & Stoichiometry** — Automatic reaction balancing, limiting reactant & theoretical yield.
3. **pH, Buffers & Titration Curve Simulator** — Strong/weak acid-base pH, Henderson-Hasselbalch buffer designer & live titration curves with equivalence markers.
4. **Solution Dilution & Serial Dilution Planner** — $C_1V_1 = C_2V_2$, multi-step serial dilution tables, ppm/ppb/% w/v/molarity converter & printable lab bench sheets.
5. **Molecular Geometry & VSEPR Explorer** — Steric-number VSEPR shape, hybridization, bond angle & polarity explorer with SVG schematics and organic functional groups reference.
6. **Thermochemistry & Chemical Equilibrium** — Gibbs free energy ($\Delta G^\circ = \Delta H^\circ - T\Delta S^\circ$), crossover temperature $T^*$, 1:1 ICE equilibrium solver & standard $\Delta H^\circ_f / S^\circ$ table.
7. **Electrochemistry & Redox Studio** — Standard reduction potentials ($E^\circ$), galvanic/electrolytic cell voltage with Nernst correction & Faraday electrolysis mass deposition.
8. **Chemical Kinetics & Arrhenius Studio** — 0th, 1st & 2nd-order reaction decay curves, half-life markers & Arrhenius activation energy temperature scaling.
9. **Spectroscopy & Beer-Lambert Lab** — UV-Vis absorbance/transmittance ($A = \varepsilon b c$) & photon wavelength/frequency/wavenumber/eV/kJ·mol⁻¹ EM spectrum converter.
10. **DNA / RNA & Protein Sequence Analyzer** — Complement, reverse complement, mRNA transcription, 3-frame translation & GC%.
11. **Microbiology & PCR / Lab Bio Calculator** — Primer $T_m$, GC%, 3' GC clamp, restriction enzyme cut-site scanner, `ng/µL ↔ nM` converter & cloning ligation ratios.

</details>

<details>
<summary><strong>⚛️ 6. Physics &amp; Engineering (11 Tools)</strong></summary>

1. **Physics & Mechanics Toolkit** — Projectile motion, ideal gas law ($PV=nRT$), energy, wave equations & decibels.
2. **Electronics, Op-Amp, 555 & PCB Trace Lab** — Ohm's law, series/parallel resistors, voltage dividers, LED resistor, RC filter, Op-Amp gain, 555 astable/monostable timer & IPC-2221 PCB trace width.
3. **Materials, Structural Mechanics & CODATA** — Beam bending deflection & max moment, pipe flow Reynolds number regime, engineering material properties & CODATA physical constants.
4. **Thermodynamics, Heat Transfer & Psychrometrics Lab** — Multi-layer wall conduction (R/U-value), Stefan-Boltzmann radiation, Carnot/Otto cycles, Van der Waals real gas & dew point/wet-bulb psychrometrics.
5. **Optics & Lens / Snell Ray Simulator** — Thin-lens equation with live 3-ray SVG diagram, magnification, Snell refraction, critical angle (TIR) & Brewster angle.
6. **Signal & Wave Lab (Fourier / Bode / Doppler)** — Harmonic Fourier waveform synthesizer, RC low/high-pass Bode plot & acoustic Doppler shift calculator.
7. **Isotope & Radioactive Decay Calculator** — Preset isotopes, half-life / decay constant $\lambda$ / mean lifetime $\tau$, remaining mass/activity curve & radiometric dating.
8. **Astrophysics & Orbital Mechanics** — Circular & escape velocities, Kepler orbital periods, Hohmann transfer $\Delta v$ diagram & Schwarzschild radius across solar-system presets.
9. **Solar, Moon & Geodesic Ephemeris** — Sunrise/sunset, golden hour, lunar phase, Julian date & Haversine distance.
10. **Geographic & GPS Converter** — Bidirectional Decimal Degrees ↔ DMS conversion, Haversine distance, initial bearing, midpoint & offline map links.
11. **Scientific Unit Converter** — Precision conversions across length, mass, temperature, pressure, energy & data storage.

</details>

<details>
<summary><strong>💰 7. Finance, Investing &amp; Calculators (17 Tools)</strong></summary>

1. **Currency Converter & Crypto Tracker** — 19+ fiat currencies (including Chinese Yuan `CNY`) and 14 cryptocurrencies with live/offline rates & portfolio tracking.
2. **Mortgage & Loan Calculator** — Annuity payments, principal vs. interest breakdown & CSV amortization schedule.
3. **Debt Payoff Planner (Snowball vs. Avalanche)** — Compare Debt Snowball & Debt Avalanche payoff timelines, interest saved, payoff order & balance curves with extra monthly payments.
4. **Rent vs. Buy Home Calculator** — Long-term net worth comparison of buying a home vs. renting and investing the down payment & monthly difference.
5. **Dividend & DRIP Income Simulator** — Quarterly DRIP dividend compounding, Yield-on-Cost, withholding tax & passive monthly income projections.
6. **Options (Black-Scholes), Greeks & Kelly Sizing** — European Call/Put pricing, full Greeks ($\Delta, \Gamma, \Theta, \nu, \rho$), expiration payoff curve & Kelly Criterion position sizing.
7. **Bond Yield, YTM & Duration Calculator** — Yield to Maturity (YTM), Current Yield, Macaulay & Modified Duration, Convexity & Price-vs-Yield curve.
8. **Discount, VAT & Tip Calculator** — Percentage discounts, BOGO offers, two-way VAT extraction & fair restaurant bill splitting.
9. **Fuel Cost, EV Charging & Trip Calculator** — Fuel trip cost & passenger split, EV kWh charging cost/time & `L/100km ↔ MPG ↔ km/L` converter.
10. **Expense Tracker, Budget & Subscriptions** — Record categorized expenses, monitor budgets & track recurring subscriptions with normalized monthly/yearly burn rates.
11. **Investment, Compound Interest & Inflation** — Compound growth with custom intervals & contributions plus dedicated Inflation & Purchasing Power erosion modeling (Fisher equation).
12. **NPV, IRR & CAGR Cashflow Analyzer** — Net Present Value, Internal Rate of Return, payback & CAGR metrics.
13. **Break-Even, Margin vs. Markup & Pricing** — Break-even units, margin/markup conversion & SaaS LTV/CAC modeling.
14. **Portfolio Rebalancer & DCA Planner** — Exact buy/sell rebalancing orders and Lump-Sum vs. DCA comparisons.
15. **FIRE & Retirement Simulator** — Financial independence, Coast-FIRE, real inflation-adjusted return & safe withdrawal rate.
16. **Freelance Rate & Progressive Salary Tax** — Sustainable hourly/day freelance rate plus progressive gross-to-net salary tax estimator (CZ/US/DE/UK presets).
17. **Invoice Generator** — Create tax invoices with supplier, customer & line items; export to Unicode **PDF**, **Word (`.docx`)**, **CSV**, standalone **HTML**, save/load **JSON** drafts, or print directly.

</details>

<details>
<summary><strong>🎨 8. Design &amp; Colors (7 Tools)</strong></summary>

1. **Color Picker, Wheel & Charts Studio** — Classic 2D HSV picker + EyeDropper, interactive HSV color wheel with draggable brightness ring, Tailwind CSS / Material Design / Flat UI / Web-Safe (216) charts, 7 color harmony schemes, live bi-directional `RGB ↔ Hex` converter (`Hex`, `RGB`, `HSL`, `OKLCH`, `CMYK`), custom saved palette & `CSS`/`Tailwind`/`JSON`/`SVG`/`PNG` export.
2. **Color Palette & Generator** — Harmonic color schemes with HEX/RGB/HSL conversions.
3. **Image Color Picker** — Click any image pixel to extract its exact HEX color value.
4. **WCAG Contrast Validator** — Level AA/AAA contrast verification, color-blindness simulation & automated contrast tuning.
5. **SVG Inspector & Optimizer** — Sanitize and minify SVG markup, strip editor metadata, recolor fills/strokes, preview at multiple icon sizes (`16–96px`), and export clean SVG or React TSX components.
6. **CSS Visual Generator Studio** — Interactive visual builder for layered Box Shadows, Glassmorphism, Gradients, Flex/Grid layouts, and Border Radius with instant CSS & Tailwind snippets.
7. **Diagram Studio (SQL ERD, UML & Flowcharts)** — Interactive pan/zoom canvas with 20 vector shapes across SQL ERD (PK/FK/UQ/NN tables & bidirectional `CREATE TABLE` DDL import/export), UML (Class, Interface, Enum, Actor, Use-Case, Component, Package), Flowcharts & System Architecture, port-to-port connectors with Crow's Foot & UML markers, Mermaid export, auto-layout, undo/redo, JSON save/load & 2× PNG/SVG/Print export.

</details>

<details>
<summary><strong>❤️ 9. Health &amp; Wellness (5 Tools)</strong></summary>

1. **BMI & Body Composition Calculator** — WHO BMI, healthy weight window, Ponderal Index & US Navy body fat estimate.
2. **Calories, BMR & Macro Calculator** — Mifflin-St Jeor & Katch-McArdle BMR, TDEE activity multipliers & macro split.
3. **Sleep Cycle & Nap Calculator** — Optimal 90-minute sleep cycle bedtimes/wake-up times and power-nap guide.
4. **Guided Breathing & 20-20-20 Eye Break** — Visual Box, 4-7-8 & Coherent breathing pacer with chime + 20-20-20 screen eye-rest timer.
5. **Ambient Sound & White Noise Mixer** — Offline Web Audio soundscape generator (rain, waves, wind, brown/pink/white noise) with presets & sleep timer.

</details>

<details>
<summary><strong>⚙️ 10. Utilities &amp; Everyday Tools (9 Tools)</strong></summary>

1. **Cryptographic Password Generator** — Custom-charset passwords and memorable Diceware passphrases with bit-entropy scoring.
2. **Offline QR Code Generator** — Vector QR codes for URLs, Wi-Fi networks & plain text with PNG export.
3. **QR & Barcode Reader** — Decode QR codes and barcodes locally from uploaded images, pasted screenshots (`Ctrl+V`) or webcam.
4. **Word Counter & Text Cleaner** — Word, character, reading-time & top-word stats plus whitespace, HTML & tracking-URL (`utm_*`, `fbclid`) cleanup.
5. **Case Converter & Text Utilities** — Instant `camelCase`, `snake_case`, `kebab-case`, `CONSTANT_CASE`, URL slugs & line sorting.
6. **Lorem Ipsum & Placeholder Text Generator** — Generate Classic Latin, Tech, or Business placeholder paragraphs, sentences, words, or lists in Plain Text, HTML, or Markdown with live word/byte/reading-time stats.
7. **Clothing & Shoe Size Converter** — Men's & women's international shoe (`EU/US/UK/CM/in`) and apparel (`XS–3XL`) charts.
8. **Cooking & Recipe Scaler** — Scale recipe servings, convert cups/tbsp to grams by ingredient density & convert oven temperatures (`°C`, `Fan`, `°F`, `Gas Mark`).
9. **Random Picker, Decision Wheel & Dice** — Animated SVG decision wheel (with optional winner removal), multi-dice roller & coin flip.

</details>

<details>
<summary><strong>🎮 11. Gaming &amp; Arcade (6 Tools — 5 Cross-Platform + 1 Desktop-Only)</strong></summary>

1. **Crosshair Overlay Studio *(Desktop App Only)*** — Native transparent, always-on-top, click-through desktop gaming crosshair overlay with multi-monitor selection, global `F1`–`F12` toggle hotkey, **15 built-in game presets** (CS2, Valorant, Apex Legends, Rust, Fortnite, Minecraft, PUBG, Rainbow Six Siege), full visual editor (lines, T-style, 45° X-shape, center dot, outer ring, outline, scale & X/Y offset), saved custom profiles, SVG export & shareable import/export codes.
2. **Snake Arcade** — Classic, Portal Walls, and Turbo Snake modes with smooth canvas rendering, bonus golden apples, retro Web Audio synth effects, keyboard/touch controls & per-mode local high scores.
3. **Tetris Classic** — Full 7-bag SRS Tetris with wall kicks, ghost landing preview, Hold slot, Next 3 piece queue, combo & Back-to-Back scoring, retro synth audio & local best records.
4. **Reaction Time & Timing Lab** — Benchmark reflexes across Visual Flash, Audio Beep, and Click-in-the-Moment Precision Timing Bar modes with 5-round millisecond statistics and personal best streaks.
5. **Aim Trainer Studio** — Warm up mouse precision with Gridshot, Micro-Flick, and Moving Target tracking modes, configurable target size & duration, accuracy, targets/sec & average hit time stats.
6. **Mouse CPS, Polling Rate & Switch Lab** — Measure clicks per second (`1s`/`5s`/`10s`/`30s` sprints), detect faulty mouse double-click switches with adjustable threshold & event logs, and estimate real-time mouse polling rate in Hz.

</details>

<details>
<summary><strong>🖥️ 12. Desktop &amp; Automation — Desktop App Only (5 Tools)</strong></summary>

> Automatically hidden on Web/PWA and powered natively by Tauri v2 + Rust OS APIs (`src-tauri/src/desktop_tools.rs` & `src-tauri/src/lib.rs`). *(A 6th Desktop-Only tool, **Crosshair Overlay Studio**, is located in **Gaming & Arcade** above.)*

1. **System Hardware Monitor & PC Specs** — Truthful native CPU/per-core, RAM/Swap, multi-disk, thermal sensor & top-process telemetry plus full PC hardware specs readout (CPU brand/cores/clock, GPU model/VRAM/driver, RAM module configuration, motherboard, system model, OS/kernel) with one-click Copy Specs.
2. **Port & Process Manager** — Inspect active listening TCP/UDP ports (with quick localhost dev-port filters `:3000/:5173/:8080/:5432/:6379`) and running OS processes sorted by CPU/RAM/PID, with safe inline termination confirmation.
3. **Network Diagnostics & Wake-on-LAN** — Native ICMP ping with RTT latency charts, batch TCP port scanner (ranges & comma lists), DNS record lookup (`A`/`AAAA`/`MX`/`TXT`/`NS`/`CNAME`), local LAN adapter inspector, and 102-byte UDP Wake-on-LAN magic packets with saved device presets.
4. **Auto-Clicker & Key Presser** — Native OS mouse auto-clicker (`left`/`right`/`middle`, `single`/`double`, current cursor or 3-second coordinate picker) and automated key presser with configurable interval/CPS presets, random human-like jitter, start delay, stop limits, and emergency `F6`–`F10` hotkey.
5. **Keep-Awake (Caffeine) & Mouse Jiggler** — Native OS sleep inhibition (`SetThreadExecutionState` on Windows, `caffeinate` on macOS, `systemd-inhibit` on Linux) for System + Display or System Only, auto-off countdown ring timers, and an optional subtle ±1px mouse jiggler.

</details>

---

## 🎨 Themes, Widgets & Localization

<details>
<summary><strong>Visual Palettes, Sidebar Mini-Widgets, Languages &amp; Profile Backup</strong></summary>

### 12 Color Palettes (9 Dark + 3 Light)
- **Midnight Navy** — Deep navy workspace with indigo accents *(default)*
- **OLED Black** — True `#000000` pitch-black dark mode
- **Charcoal Graphite** — Matte neutral developer grey
- **Nordic Frost** — Arctic slate-blue low-glare dark palette
- **Deep Ocean** — Abyssal teal-blue palette with ocean cyan tones
- **Cyber Emerald** — Dark terminal forest green palette
- **Royal Twilight** — Deep amethyst & violet tones
- **Amber Ember** — Warm espresso obsidian with terracotta & amber tones
- **Crimson Velvet** — Deep obsidian-burgundy dark palette with rose accents
- **Clean Light** — Crisp daylight theme with clean white surfaces
- **Warm Paper** — Soft parchment/sepia daylight theme for long reading sessions
- **Soft Sage** — Calm botanical pale-green daylight theme for low eye strain

### 7 Adaptive Sidebar Mini-Widgets *(Desktop Only)*
In the **Tauri Desktop** build, on smaller viewports (`< 1024px` wide or `< 880px` tall), mini-widgets automatically switch into a **collapsible compact tabbed bar** inside the shared scrollable sidebar so tool categories always stay visible and reachable, with a one-click toggle between compact and stacked views *(hidden in the Web/PWA build so browser users can focus purely on individual tools)*:
1. **World Clock & Date** — Live local time for selected global cities
2. **Quick Focus / Pomodoro Timer** — Customizable timer with circular progress ring
3. **Currency & Crypto Ticker** — Live cross-rates and crypto selector right in the sidebar
4. **Daily Tasks Checklist** — Quick interactive todo list
5. **Quick Calculator** — Inline safe math & unit expression evaluator
6. **Scratchpad Note** — Auto-saved sticky note for quick snippets
7. **System Gauge** — CPU & RAM utilization overview

### 5 Languages, Shortcuts, Starter Presets & Desktop Privacy/Backup
- **Supported Locales**: English (`en`), Čeština (`cs`), Deutsch (`de`), Español (`es`), Русский (`ru`) — paired with custom inline SVG flag icons in both the header switcher and Settings.
- **Custom Keyboard Shortcuts**: Rebind core shortcuts (`Ctrl+K` Command Palette, `Ctrl+,` Settings, `Ctrl+B` Sidebar, `Alt+←` Back, `Shift+?` Cheat Sheet) or assign direct hotkeys to any tool under **Settings → Shortcuts**.
- **Workspace Starter Presets**: Apply curated favorite-tool presets (*Developer Workstation*, *Student & Science Lab*, *Finance & Daily Planner*) in one click.
- **Desktop Window Polish**: Automatically remembers window size, position, and maximized state across restarts (with multi-monitor bounds validation and a **Reset Window Size** tray action), plus double-click titlebar maximize/restore.
- **Offline Simulation & Storage Audit**: Simulate offline mode and inspect or purge local scratchpads and tasks across both Desktop and Web.
- **Full Workspace Backup & Portability *(Desktop Only)***: Export or restore settings alone (`omnidesk-profile.json`), a **Full Workspace Backup** including Calendar, Kanban, Notes, Expenses, Habits, Shopping List, and Flashcards (`omnidesk-workspace.json`), or **AES-256-GCM passphrase-encrypted** `.enc.json` bundles on Desktop.

</details>

---

## 🤖 Model Context Protocol (MCP) Bridge & Live Debugger *(Desktop Only)*

> **Note:** MCP Bridge, transport connections, and the **Settings → MCP Bridge** tab run exclusively in the **Tauri v2 Desktop** application and are automatically excluded from the **Web** build to keep browser memory usage and bundle size minimal. In the desktop app, convenient **Web Version** and **GitHub** links are included directly in the sidebar and Settings footer.

OmniDesk includes full end-to-end MCP support across the lazy-loaded desktop React client (`src/services/mcpClient.ts`), the **Tauri v2 Rust backend** (`src-tauri/src/lib.rs`), and the standalone **Node.js MCP server template** (`docs/mcp-server-template/server.mjs`):

- **43 Exposed Desktop MCP Tools (`readonly` & `readwrite` modes)**:
  - **Chart & Statistics Graph Studio**: `chart_list_types`, `chart_analyze_data` (summary stats, regression $R^2$, histogram bins, box-plot quartiles), `chart_create_or_update` (live-updates & opens Chart Studio).
  - **Diagram Studio (Flowcharts / Architecture / UML / SQL ERD)**: `diagram_list_shapes` (all 20 shapes, 9 relationship presets & built-in templates), `diagram_get_current` (with Mermaid & SQL DDL export), `diagram_create_or_update` (generate custom Flowcharts, System Architecture, UML, ERD, or Mindmap diagrams from nodes/edges or templates with auto-layout & live UI update), `diagram_from_sql` (auto-generates & lays out a visual SQL ERD from `CREATE TABLE` DDL).
  - **2D Function Grapher**: `grapher_get_current` (active expressions, viewport, and evaluated $f(x_0)$ & tangent slope $f'(x_0)$), `grapher_plot_functions` (plot 1–6 math functions with custom colors, zoom/viewport, and tangent inspection point).
  - **Simple Flashcards**: `flashcards_list_decks`, `flashcards_create_deck` (generate a full Q&A study deck & open it live in Flashcards), `flashcards_add_cards` (append cards to an existing deck), `flashcards_delete_deck`.
  - **SQL Playground**: `sql_run_query` (run `SELECT`/`WHERE`/`JOIN`/`GROUP BY`/`ORDER BY` queries against inline JSON or CSV datasets).
  - **Desktop Hardware, Ports & Network Diagnostics**: `desktop_hardware_specs`, `desktop_list_ports_and_processes` (read-only), `desktop_network_check` (`ping`, `tcp_check`, `dns_lookup`).
  - **Crosshair Overlay Studio**: `crosshair_list_presets` (15 built-in game presets & share codes), `crosshair_apply_preset` (apply preset or share code & live-update active overlay).
  - **File & Data Conversion**: `convert_list_formats`, `convert_data` (`JSON`/`YAML`/`CSV`/`TSV`/`Markdown`/`XML`), `convert_file_base64` (full Multi-Format Converter engine), plus scoped `workspace_convert_file` in `server.mjs` when `OMNIDESK_WORKSPACE_DIR` is enabled.
  - **Snippet Vault**: `snippets_search` (with `{{variable}}` template rendering), `snippets_create`.
  - **Developer & Utility Suite**: `crypto_hash_text` (`SHA-256`/`384`/`512`/`1`), `encode_decode_text` (`base64`/`base64url`/`url`/`hex`/`binary`), `svg_optimize` (+ React TSX), `math_evaluate`, `generate_mock_data` (`json`/`csv`/`sql`), `generate_lorem_ipsum`.
  - **Workspace & Productivity**: Calendar (`calendar_list_events`, `calendar_create_event`, `calendar_delete_event`), Tasks (`tasks_list`, `tasks_create`, `tasks_update_status`), Notes (`notes_search`, `notes_create`), System Telemetry (`system_get_info`), App Navigation (`app_list_tools`, `app_open_tool`), and **Clipboard Synchronization** (`clipboard_read`, `clipboard_write`).
- **8 MCP Resources**: `omnidesk://calendar/events`, `omnidesk://tasks/summary`, `omnidesk://snippets/list`, `omnidesk://chart-studio/current`, `omnidesk://diagram-studio/current`, `omnidesk://function-grapher/current`, `omnidesk://flashcards/decks`, and `omnidesk://system/telemetry`.
- **Dual Native & WebSocket Transports**:
  - **WebSocket Bridge (`ws://127.0.0.1:3847/bridge`)**: Connects with exponential backoff auto-reconnect to `docs/mcp-server-template/server.mjs` (also provides `omnidesk_bridge_status` + scoped `OMNIDESK_WORKSPACE_DIR` file listing, reading, and conversion tools + `notifications/tools/list_changed`).
  - **Native Tauri `stdio` IPC (`--mcp-stdio`) & Background Clipboard**: Rust `stdin`/`stdout` JSON-RPC bridge (`mcp_stdio_ready`, `mcp_stdio_tx`) with startup line buffering and `tauri-plugin-clipboard-manager` (`mcp_read_clipboard`, `mcp_write_clipboard`).
- **In-App Tutorial, Connected Tools & Live MCP Log**: Built directly into **Settings → MCP Bridge** — includes an interactive **Setup Tutorial** (`McpSetupTutorialPanel`) with copyable config snippets for Claude Desktop / Cursor / VS Code / Windsurf, a **Connected Tools** capability matrix (`McpConnectedToolsPanel`) with a searchable 145-tool catalog, and a live **MCP Log** (`McpLogPanel`) with JSON-RPC payload inspection.
- **Security Controls**: Loopback-only (`127.0.0.1` / `localhost`) WebSocket validation, optional `OMNIDESK_MCP_TOKEN` handshake, strict `OMNIDESK_WORKSPACE_DIR` path confinement, `readonly` vs `readwrite` permission enforcement, and workspace lock guard.

### 🔌 Tutorial: How to Connect Any Desktop AI to OmniDesk

You can also view this interactive tutorial (with one-click config copying) directly inside **OmniDesk → Settings → MCP Bridge**.

#### Option A — WebSocket Bridge + Node.js MCP Server *(Recommended)*

1. **Install the MCP bridge dependencies (one time):**
   ```bash
   cd docs/mcp-server-template
   npm install
   ```
2. **Add OmniDesk to your desktop AI client’s MCP config:**
   - **Claude Desktop**: `claude_desktop_config.json` (Settings → Developer → Edit Config)
   - **Cursor**: `~/.cursor/mcp.json`
   - **Windsurf**: `~/.codeium/windsurf/mcp_config.json`
   - **VS Code**: `.vscode/mcp.json` *(use `"servers"` instead of `"mcpServers"` as the top-level JSON key)*

   ```json
   {
     "mcpServers": {
       "omnidesk": {
         "command": "node",
         "args": ["/ABS/PATH/TO/OmniDesk/docs/mcp-server-template/server.mjs"],
         "env": {
           "OMNIDESK_MCP_PORT": "3847",
           "OMNIDESK_MCP_TOKEN": "your-local-secret",
           "OMNIDESK_WORKSPACE_DIR": "/ABS/PATH/TO/ALLOWED_FOLDER"
         }
       }
     }
   }
   ```
   *(Replace `/ABS/PATH/TO/OmniDesk` with your actual OmniDesk path; `OMNIDESK_MCP_TOKEN` and `OMNIDESK_WORKSPACE_DIR` are optional.)*
3. **Enable the bridge in OmniDesk:**
   - Open **OmniDesk → Settings → MCP Bridge** and turn **Enable MCP Bridge** **ON**.
   - Keep **Transport Mode** on **WebSocket (Localhost)** (`ws://127.0.0.1:3847/bridge`) and match **Optional Bridge Auth Token** if you set `OMNIDESK_MCP_TOKEN`.
   - Choose **Permission Level**: **Read-Only** or **Read & Write**.
4. **Reload your AI client and verify:**
   - Restart/reload MCP in your AI app. OmniDesk connects automatically with **Connection Status: Connected**, updates **Connected Tools**, and records traffic in **MCP Log** (or ask your AI to run `omnidesk_bridge_status`).

#### Option B — Direct Native Tauri `stdio` (`--mcp-stdio`)

1. In **OmniDesk → Settings → MCP Bridge**, turn **Enable MCP Bridge** **ON** and set **Transport Mode** to **Stdio (Tauri Desktop IPC)**.
2. Register the compiled OmniDesk executable directly in your AI client:
   ```json
   {
     "mcpServers": {
       "omnidesk-native": {
         "command": "/ABS/PATH/TO/OmniDesk",
         "args": ["--mcp-stdio"]
       }
     }
   }
   ```
3. Reload your AI client so it launches OmniDesk over `stdin`/`stdout` (debug stdout logs are automatically suppressed in `--mcp-stdio` mode).

> **Note:** If port `3847` is busy, update both `OMNIDESK_MCP_PORT` and the WebSocket URL port in Settings.

See **[docs/MCP_SERVER_GUIDE.md](docs/MCP_SERVER_GUIDE.md)** for full architecture details, security boundaries, and E2E test commands (`npm --prefix docs/mcp-server-template test`).

---

## 🚀 Quick Start

### Option 1 — Live Web App (Run in Browser)
Use OmniDesk directly in your browser with zero installation at **[https://leonidcharikov.github.io/OmniDesk/](https://leonidcharikov.github.io/OmniDesk/)**.

### Option 2 — Download Desktop App (Pre-Built Releases & Auto-Updater)
Download the latest native desktop installer for **Windows** (`-setup.exe`), **macOS** (`.dmg`), or **Linux** (`.AppImage`) from **[GitHub Releases](https://github.com/LeonidCharikov/OmniDesk/releases)** (or click **Install App** in the web app header). Future releases support 1-click cryptographically signed updates directly inside **Settings → Updates** (see **[docs/AUTO_UPDATER_GUIDE.md](docs/AUTO_UPDATER_GUIDE.md)** to configure signing keys in CI).

### Option 3 — Download / Clone Project (Local Source & Development)
- **One-Click Launcher:** Double-click `start.bat` (Windows) or run `./start.sh` (macOS / Linux).
- **Web Dev Server & Tests:**
```bash
npm install
npm run dev          # Start dev server on http://localhost:3000
npm test             # Run Vitest unit & registry tests
npm run test:e2e     # Run headless Chromium Playwright E2E smoke tests
npm run i18n:check   # Verify all translation keys exist across all 5 locales
```
- **Tauri v2 Desktop Development:**
```bash
npm install
npm run tauri dev
```

<details>
<summary><strong>Windows MSVC + Windows SDK PowerShell Environment Setup</strong></summary>

```powershell
$msvc="C:\Program Files (x86)\Microsoft Visual Studio\18\BuildTools\VC\Tools\MSVC\14.44.35207"
$sdk="C:\Program Files (x86)\Windows Kits\10"
$sdkver="10.0.26100.0"

$env:Path="$msvc\bin\HostX64\x64;$env:Path"
$env:INCLUDE="$msvc\include;$sdk\Include\$sdkver\ucrt;$sdk\Include\$sdkver\shared;$sdk\Include\$sdkver\um"
$env:LIB="$msvc\lib\x64;$sdk\Lib\$sdkver\ucrt\x64;$sdk\Lib\$sdkver\um\x64"

npm run tauri dev
```

*(You can also run the pre-configured **Tauri Dev (MSVC)** task in VS Code via **Terminal → Run Task**.)*

</details>

---

## 📁 Project Structure

```text
├── docs/
│   ├── AUTO_UPDATER_GUIDE.md  # Signed GitHub Releases & Desktop auto-updater setup guide
│   ├── MCP_SERVER_GUIDE.md    # Model Context Protocol architecture & setup guide
│   ├── mcp-server-template/   # Standalone Node.js stdio <-> WebSocket MCP server
│   ├── screenshots/           # High-resolution static showcase screenshots
│   └── videos/                # Looping animated WebP demo recordings for README showcase
├── e2e/                       # Playwright browser E2E smoke test suite
├── public/                    # Static icons, logos, PWA manifest & assets
├── scripts/                   # Automation scripts (check-i18n.mjs locale verifier)
├── src-tauri/                 # Tauri v2 Rust backend, native desktop tools, capabilities & icons
├── src/
│   ├── components/
│   │   ├── layout/            # Header, Sidebar, SidebarWidgets, ToolGrid, CommandPalette
│   │   └── ui/                # ConfigModal, settings/* tabs, McpSettingsTab, LanguageFlagIcon, ShortcutsSettingsPanel, SmartDropModal, SendToToolButton, ToastContainer
│   ├── i18n/                  # Translation context & multi-language tool catalog
│   ├── locales/               # Locale dictionaries (en, cs, de, es, ru)
│   ├── services/              # storage, idbStorage, updaterService, printService, desktopToolsService, mcpClient (desktop), shortcutsService, toolPipeService, workspaceBackupService, workspacePresetsService, toastService, securityService, currencyService, fileSystemService
│   ├── tools/
│   │   ├── files/             # Multi-Format Converter Hub, PDF Studio, PDF Toolkit, CSV Grid Editor, Resume Builder, Audio Editor, Photo Compressor, Screen/Webcam Recorder...
│   │   ├── programming/       # Hash Suite, AES Studio, CSS Visual Studio, Mock Data Generator, Snippet Vault, CIDR, Cron, Encoding, UUID, JSONPath...
│   │   ├── planning/          # Calendar, Habits, Packing Checklists, Flashcards, Shopping List...
│   │   ├── math/              # Classic Scientific Calculator, Chart & Statistics Graph Studio (17 chart families), Equation Solver, Calculus, Linear Programming, ODE/Slope Field, Graph Theory, Sequences/Series, Probability, Curve Fitting, Vectors, Complex, Geometry, Fractions, Boolean/K-Map, Formula Pad, Error Propagation, Matrix, 2D Grapher, LaTeX, Statistics...
│   │   ├── science/           # 118-Element Chemistry, Balancer, pH/Titration, Dilutions, VSEPR, Thermochemistry, Electrochemistry, Isotope Decay, Thermo/Heat/Psychrometrics, Kinetics/Arrhenius, Spectroscopy/Beer-Lambert, Optics, Fourier/Bode/Doppler, Orbital Mechanics, PCR/Bio, Materials/CODATA, Electronics/Op-Amp/555/PCB, Physics, DNA, Ephemeris...
│   │   ├── finance/           # Currency/Crypto, Loans, Debt Payoff, Rent vs. Buy, Dividend/DRIP, Options/Black-Scholes/Kelly, Bond Yield/Duration, Fuel/EV Trip, FIRE, Portfolio, NPV/IRR, Freelance & Salary Tax
│   │   ├── utilities/         # Color Studio, SVG Optimizer, Lorem Ipsum, Random Picker, QR Reader, Recipe Scaler, Noise Mixer...
│   │   ├── gaming/            # Crosshair Overlay Studio (Desktop-Only), Snake Arcade, Tetris Classic, Reaction Time Lab, Aim Trainer Studio, Mouse CPS & Polling Rate Lab
│   │   ├── desktop/           # Desktop-Only Tauri tools: Port & Process Manager, Network Diagnostics & WoL, Auto-Clicker & Key Presser, Keep-Awake & Mouse Jiggler
│   │   ├── expanded/          # Budget & Subscriptions, Investment & Inflation, Invoice Generator (PDF/DOCX/CSV/HTML/JSON) & workspace utilities
│   │   └── registry.ts        # Central 145-tool lazy registry & Everyday Basics metadata
│   ├── utils/                 # financeSuite.logic, scienceMathExt.logic, mathSuite.logic, scienceSuite.logic, invoiceExport.logic, colorMath, safeMathParser, sqlPlaygroundEngine & pure calculation helpers
│   ├── workers/               # Dedicated ES module Web Workers (photoCompress.worker, hashSuite.worker)
│   ├── __tests__/             # 23 Vitest unit, storage, gaming, MCP & registry test suites
│   ├── types/                 # Strict TypeScript tool & category interfaces
│   ├── App.tsx                # Root workspace layout & category routing
│   └── index.css              # Tailwind CSS v4 + 12 theme palettes
├── playwright.config.ts
├── start.bat / start.sh       # One-click local launchers
├── package.json
└── vite.config.ts
```

---

## 📄 License

Released under the **MIT License**.
