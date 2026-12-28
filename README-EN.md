# 🎮 PSBBN Multilingual Translation Suite — PSBBN Definitive Project

<div align="center">

**🌐 Languages / Idiomas:**  
[![Português Brasil](https://img.shields.io/badge/Idioma-Portugu%C3%AAs%20(Brasil)-green?style=for-the-badge)](README-PT-BR.md)
[![English](https://img.shields.io/badge/Language-English-blue?style=for-the-badge)](README-EN.md)

<br/>

[![PlayStation 2](https://img.shields.io/badge/Platform-PlayStation%202-003791?logo=playstation&logoColor=white)](https://en.wikipedia.org/wiki/PlayStation_2)
[![PSBBN](https://img.shields.io/badge/OS-PSBBN%20v0.32-blue.svg)](https://github.com/CosmicScale/PSBBN-Definitive-Project)
[![Languages](https://img.shields.io/badge/Languages-40%20Supported-success.svg)](#-global-40-languages-matrix)
[![Version](https://img.shields.io/badge/Version-v1.4.0-orange.svg)](#-version-history-changelog)
[![PowerShell](https://img.shields.io/badge/PowerShell-5.1%20%2B-blue?logo=powershell&logoColor=white)](https://microsoft.com/powershell)
[![Author](https://img.shields.io/badge/Author-Emerson%20Teles-blueviolet)](https://github.com/Emertels)

<br/>

![PSBBN Multilingual Translation Suite](assets/preview.png)

</div>

---

The **PSBBN Multilingual Translation Suite** is an enterprise-grade automated localization, translation, and deployment toolkit developed by **Emerson Teles** specifically for **CosmicScale**'s **PSBBN Definitive Project** (PlayStation Broadband Navigator for PlayStation 2, modified and assembled by CosmicScale).

The suite translates, formats, verifies, and packages the entire PSBBN operating system, installation scripts, launchers, changelogs, and technical documentation across **40 languages** with zero manual intervention.

---

## 🔗 Official Upstream Project & Tracking Links

* **Main Project Repository:** [CosmicScale/PSBBN-Definitive-Project](https://github.com/CosmicScale/PSBBN-Definitive-Project/) — The official repository for the definitive, modernized PlayStation Broadband Navigator (PSBBN) for PlayStation 2, assembled, modified, and maintained by **CosmicScale**, complete with comprehensive project explanations and installation guides.
* **Multilingual Support Issue Tracker:** [Issue #299 — Support for multiple languages](https://github.com/CosmicScale/PSBBN-Definitive-Project/issues/299) — The official issue thread opened by CosmicScale specifically dedicated to planning, tracking, and implementing multilingual support across the entire PSBBN ecosystem.

---

## 🚀 Key Features & Architectural Highlights

* **Unified Master Dashboard & 6 Standalone Submodules:**
  Execute the complete suite via the interactive central dashboard (`PSBBN-Translator.bat` / `PSBBN-Translator.ps1`) or run any of the 6 specialized submodules independently:
  1. `System PSBBN`: Core PS2 OS files (XML dialogs, user guides, NetFront/ATOK HTML, and `bbnupdate.tar.gz` package generation).
  2. `Script PSBBN`: Linux/WSL installer UI strings (`eng.txt`) with strict line length enforcement.
  3. `Launcher Windows`: Windows launcher configuration, multi-language auto-detection, and dynamic real-time key translation.
  4. `Changelog Main`: Official installer release notes and master changelog.
  5. `Changelog Patch`: Channel update histories and patch release logs.
  6. `Readme`: Technical documentation translation with markdown token shielding, code block isolation, and anchor synchronization.

* **Always-Fetch Latest Upstream Release First (Zero Outdated Files):**
  * Prior to translating, every module automatically contacts the official GitHub repository (`CosmicScale/PSBBN-Definitive-Project` / `CosmicScale/PSBBN-Definitive-English-Patch`) to download the latest official version.
  * Displays informative status `[i] Baixando a versão oficial mais recente do GitHub...` (localized) and replaces the local input file.
  * Gracefully falls back to the existing local copy only if GitHub or internet connectivity is unavailable.
  * `System PSBBN` now uses the `eng/` source from the [Language Packs repository](https://github.com/CosmicScale/PSBBN-Definitive-Project-Language-Packs), records a SHA-256 tree fingerprint, and preserves prior output when that source changes.
  * Downloads show a percentage bar, size in KB, and real-time speed in KB/s.
  * Press `Esc` during a download or translation to cancel, remove downloaded files, and return to the menu. A retry starts over.
  * Downloaded sources are temporary and removed after processing; local fallback files and results in `output/` are preserved.

* **Automatic Working Cache Purge & Persistent Dictionary Preservation:**
  * Translators automatically clean up intermediate working cache files (`cache_*.json`) upon completion, keeping disk footprint minimal and eliminating stale translation cache.
  * Safely preserves `Launcher_Windows/data/launcher_text_40langs.json` as the persistent master dictionary (relocated to `data/` to distinguish permanent assets from temporary caches) so newly translated launcher keys are retained permanently.

* **Clean Single-File Output & Strict Portuguese Separation (PT-BR vs PT-PT):**
  * When translating to Portuguese (Brazil), produces exclusively `README-PT-BR.md` (no duplicate `README-POR.md` files).
  * When translating to Portuguese (Portugal), produces exclusively `README-PT-PT.md` (no duplicate `README-PTT.md` files).
  * Applies dedicated European Portuguese localization rules (`ficheiros` instead of `arquivos`, `aplicações` instead of `aplicativos`, `ecrã` instead of `tela`).
  * Header navigation bar accurately displays native language links for both dialects.
  * Every translation pass generates strictly 1 output file per language without duplicate copies.

* **Selective Input File Deletion Prompting ([X] / [V]):**
  * Input file management options (`[X] Delete file from input folder | [V] Keep file in input folder`) appear strictly when files were actually downloaded and translated.
  * When switching UI languages (`[L]`), input deletion prompts are completely suppressed, showing only clean navigation keys (`[Enter] Main Menu | [B] Previous Screen | [Esc] Exit`).

* **Centered Terminal UI & Balanced 2-Line Texture Warning:**
  * Session start timestamp (`Session started at: ...`) is centered directly below the master suite title banner.
  * The texture notice (`TextureDisclaimer`) is dynamically reflowed into two clean, balanced sentences ($\le 84$ characters per line) and centered, eliminating terminal window overflow and mid-word breaks.

* **Native Language Confirmation Across All 40 Languages:**
  * Complete 40-language dictionary for `LangAppliedSuccess`, confirming language changes natively in all 40 languages (e.g. Polish, Czech, Russian, French, German, Japanese, etc.).

* **Resilient RFC-Compliant Markdown Token Shielding (README Translation):**
  * Replaced fragile punctuation tokens (`XYZMDURL_0_XYZ`) with standard RFC-compliant dummy URLs (`https://u{n}.link`) and HTML `<code>...</code>` wrapping.
  * Google Translate neural models treat dummy URLs and code elements as intact syntax, eliminating broken brackets, scrambled token characters, and lost URLs.
  * Multi-pass regex restoration guarantees 100% of links and anchors are restored cleanly with 0 unrestored token remnants.

* **Dynamic Real-Time Key Expansion (PSBBN Launcher for Windows):**
  * Downloads the official upstream launcher script directly from GitHub releases.
  * Dynamically parses all official keys from `eng = @{ ... }` without relying on hardcoded indices or static limits.
  * If CosmicScale adds new keys (`prompt_22`, `warn_10`, `error_13`, etc.), the suite automatically translates them live via Google Translate API with 3-tier fallback.
  * Enforces strict single-line formatting via `Format-LauncherString` (collapsing `\r\n` and redundant spaces to guarantee 0 line breaks).
  * Automatically caches new translations into `launcher_text_40langs.json` and updates individual block exports in `output/individual/<lang>.txt`.

* **Strict Code Block & Fence Isolation (README Translation):**
  * Tracks `$inCodeFence` state across markdown code fences (` ``` ` and `~~~`).
  * All terminal commands, bash scripts, and directory paths (`cd PSBBN-Definitive-Project`, `sudo apt install git`, `./PSBBN-Definitive-Patch.sh`) remain 100% untranslated in pristine raw English, completely preventing execution breakage like `cd PSBBN-Depinitibo-Proyekto`.

* **Multilingual Heading Contextualization & False-Cognate Immunity:**
  * Protects `Main Menu` from being misidentified by translation engines as the Malay word "main" ("play").
  * Ensures flawless contextual localization across all 40 languages:
    * Filipino/Tagalog: `## Pangunahing Menu` (never `## Play Menu`), `# Pagpapakita ng Video ng PSBBN`
    * Portuguese (BR & PT): `## Menu Principal`, `# Demonstração em Vídeo do PSBBN`
    * Spanish: `## Menú Principal`, `# Demostración en Video de PSBBN`
    * French: `## Menu Principal`
    * German: `## Hauptmenü`
    * Russian: `## Главное меню`

* **Strict Portuguese (PT-BR / PT-PT) Terminology Standardization:**
  * Completely eliminates bureaucratic jargon "habilitar / desabilitar" across all modules, strings, and caches.
  * Standardized strictly to "ativar / desativar" ("ative", "desative", "ativado", "desativado", "ativando", "desativando").

* **100% Full UI Localization Across 40 Languages:**
  * Zero hardcoded language leakage: When running in English (or any other language), 100% of terminal banners, interactive prompts, inline progress counters, status notifications, and error handlers render in the active language.
  * Real-time dynamic language switcher (`[L] Change Language`) available at any point during navigation.

* **PS2 Hardware Native Compatibility:**
  * **Dual-Encoding Architecture:** Guarantees all PS2 XML/HTML files are encoded in UTF-8 **without BOM** (preventing Emotion Engine XML parser boot crashes), while PowerShell scripts use UTF-8 **with BOM** (preventing ANSI codepage corruption).
  * **POSIX 0755 Binary Injection:** Injects POSIX executable permissions (`-rwxr-xr-x`) into `bbnupdate.tar.gz` for `./opt0/bn/bin/bn` via pure PowerShell byte-level tar header manipulation on Windows, resolving `Permission Denied (errno 13)` without requiring WSL or Linux tools.

* **Intelligent User Guide Reconstruction (`opt0/bn/script/guide`):**
  Concatenates fragmented `<LINE>` tags into complete sentences before translation, reflowing post-translation with balanced margins ($\le 52$ characters), 2-space hanging indents, dynamic `<TEXTAREA>` header sizing (`visible` and `scrollbar`), and zero orphaned words (`video.`, `at`).

* **Targeted XML Repair & Universal Attribute Quote Normalization:**
  * Fixes upstream quotes in error.xml:13 without stripping or corrupting valid XML attributes (subgroup="info_item").
  * Automatically normalizes single-quoted attributes (value='...') to standard double-quoted attributes (value="..."), completely eliminating XML syntax breakages caused by natural apostrophes and elisions in languages like Italian (d'accordo, l'avvio, dell'unità), French (l'écran), Catalan, and English.

* **Deep 40-Language Gaming Glossary:**
  Protects PS2 community brands (`Open PS2 Loader`, `APA-Jail`, `Save Application System`, `In-Game Reset`, `Virtual Memory Cards`, `VMC Groups`, `Game and App Installer`) and hardware switches (`MAIN POWER`, `ON/STANDBY/RESET`) from literal translation blunders across Tagalog, Arabic, Russian, Japanese, etc.

* **Terminal Script Line-Fitting ($\le 104$ chars):**
  4-tier abbreviation and trimming algorithm ensuring all installer UI strings fit cleanly within Linux/WSL dialog boxes.

* **Rock-Solid Syntax & Clean Footprint:**
  100% of scripts achieve **0 AST syntax parser errors** verified via PowerShell AST, with an optimized codebase (~350 KB for master script).

---

## 🌐 Global 40 Languages Matrix

| # | ISO | Language | Native Name | Folder | # | ISO | Language | Native Name | Folder |
|:-:|:---:|:---------|:------------|:-------|:-:|:---:|:---------|:------------|:-------|
| 01 | `ar` | Arabic | العربية | `Arabic` | 21 | `ko` | Korean | 한국어 | `Korean` |
| 02 | `bn` | Bengali | বাংলা | `Bengali` | 22 | `ms` | Malay | Bahasa Melayu | `Malay` |
| 03 | `bg` | Bulgarian | Български | `Bulgarian` | 23 | `mr` | Marathi | मराठी | `Marathi` |
| 04 | `zh-cn` | Chinese (Simp.) | 简体中文 | `Chinese (Simplified)` | 24 | `no` | Norwegian | Norsk | `Norwegian` |
| 05 | `zh-tw` | Chinese (Trad.) | 繁體中文 | `Chinese (Traditional)` | 25 | `fa` | Persian | فارسی | `Persian` |
| 06 | `hr` | Croatian | Hrvatski | `Croatian` | 26 | `pl` | Polish | Polski | `Polish` |
| 07 | `cs` | Czech | Čeština | `Czech` | 27 | `pt` | Portuguese (BR) | Português (Brasil) | `Portuguese (Brazil)` |
| 08 | `da` | Danish | Dansk | `Danish` | 28 | `pt-pt` | Portuguese (PT) | Português (Portugal) | `Portuguese (Portugal)` |
| 09 | `nl` | Dutch | Nederlands | `Dutch` | 29 | `ro` | Romanian | Română | `Romanian` |
| 10 | `tl` | Filipino | Tagalog | `Filipino` | 30 | `ru` | Russian | Русский | `Russian` |
| 11 | `fi` | Finnish | Suomi | `Finnish` | 31 | `sr` | Serbian | Српски | `Serbian` |
| 12 | `fr` | French | Français | `French` | 32 | `sk` | Slovak | Slovenčina | `Slovak` |
| 13 | `de` | German | Deutsch | `German` | 33 | `es` | Spanish | Español | `Spanish` |
| 14 | `el` | Greek | Ελληνικά | `Greek` | 34 | `sv` | Swedish | Svenska | `Swedish` |
| 15 | `iw` | Hebrew | עברית | `Hebrew` | 35 | `ta` | Tamil | தமிழ் | `Tamil` |
| 16 | `hi` | Hindi | हिन्दी | `Hindi` | 36 | `te` | Telugu | తెలుగు | `Telugu` |
| 17 | `hu` | Hungarian | Magyar | `Hungarian` | 37 | `th` | Thai | ไทย | `Thai` |
| 18 | `id` | Indonesian | Bahasa Indonesia | `Indonesian` | 38 | `tr` | Turkish | Türkçe | `Turkish` |
| 19 | `it` | Italian | Italiano | `Italian` | 39 | `uk` | Ukrainian | Українська | `Ukrainian` |
| 20 | `ja` | Japanese | 日本語 | `Japanese` | 40 | `vi` | Vietnamese | Tiếng Việt | `Vietnamese` |

---

## 🛠️ Quick Start

### Method 1: Interactive Launcher (Recommended)
Double click **`PSBBN-Translator.bat`** in the repository root.
* Automatically configures UTF-8 terminal code page (65001), enables QuickEdit mode, applies execution bypass, and presents the interactive color menu in your preferred language.

### Method 2: PowerShell Direct Execution
```powershell
powershell.exe -ExecutionPolicy Bypass -File "PSBBN-Translator.ps1"
```

To run individual modules standalone:
```powershell
# System PSBBN
powershell.exe -ExecutionPolicy Bypass -File "System PSBBN\Translate-System-PSBBN.ps1"

# Script PSBBN
powershell.exe -ExecutionPolicy Bypass -File "Script PSBBN\Translate-Script-PSBBN.ps1"

# Windows Launcher (Standalone with dynamic real-time keys)
powershell.exe -ExecutionPolicy Bypass -File "Launcher_Windows\Translate-Launcher-Windows.ps1"

# Changelog Main
powershell.exe -ExecutionPolicy Bypass -File "Changelog_Main\Translate-Changelog-Main.ps1"

# Changelog Patch
powershell.exe -ExecutionPolicy Bypass -File "Changelog_Patch\Translate-Changelog-Patch.ps1"

# Readme (with code block isolation and anchor mapping)
powershell.exe -ExecutionPolicy Bypass -File "Readme\Translate-README.ps1"
```

---

---

## 📜 Version History (Changelog)

### [v1.4.0] — 2026-12-12

* **Official System PSBBN Source (`Language Packs`):** Automatic Codeload download of the `eng/` directory from `CosmicScale/PSBBN-Definitive-Project-Language-Packs`, tracking `SHA-256` revisions in `output/.source-version` with automatic backup in `output/.history`.
* **Tool Names & Main Banner:** All 6 tool names standardized in English across all 40 languages, with `[ By Emerson Teles ]` shown exclusively on the main suite banner.
* **Unified Architecture:** English source download, extraction, and hashing routines are unified directly inside `PSBBN-Translator.ps1` and `System PSBBN/Translate-System-PSBBN.ps1` with no loose helper scripts.
* **Real-Time Progress (KB and KB/s):** All downloads display a percentage bar, received/total size in `KB`, and live transfer speed in `KB/s`.
* **Instant `Esc` Cancellation:** Pressing `Esc` during downloads or translations aborts the active operation, removes partial/temporary downloaded files, and returns to the main menu.
* **Automatic `input/` Cleanup:** Downloaded source files are automatically removed after completion or cancellation while preserving local fallback files and `output/` results.
* **Protected Terms & Localized UI:** Added translation protection for `Ember`, `RetroAchievements`, and `RiptOPL`, localized headers/warnings across all 40 languages, and removed fixed line counts from UI descriptions.

---

### [v1.2.0] — 2026-11-28

* **Term Protection (CosmicScale Feedback):** Added protection to prevent translating `Ember` and `RetroAchievements` across documentation and suite texts.

---

### [v1.1.0] — 2026-09-28

* **🎮 PlayStation Controller Physical Buttons Protection (START & SELECT):**
  * Intelligent differentiation between hardware controller buttons and natural language verbs/menus across all 40 languages.
  * Uppercase buttons (START, SELECT) and controller button combinations (SELECT + START + L1, L1 + ... + START) remain strictly in English, exactly as stamped on original Sony hardware worldwide.
  * Natural verbs and phrases (To start a graphical interface..., Select which titles appear..., Start menu, Start Mode) localize smoothly and naturally.
  * Post-translation fail-safe sweeps prevent button combinations or qualifiers like botón START from being localized to INICIO or SELECCIONAR.

* **👤 Developer Name Immunity (CosmicScale):**
  * The upstream developer and reverse engineer's name **CosmicScale** (or **Cosmic Scale**) is strictly shielded across all 6 submodules and the master suite, preventing literal translation errors (e.g., *"Escala Cósmica"*, *"Kosmische Skala"*, *"Échelle Cosmique"*).

* **💻 Literal Inline Code Preservation (XYZICODE):**
  * Inline backticked code (` list-builder.py `) is now held directly in memory during Markdown tokenization without HTML <code ...> tags.
  * Prevents Google Translate from mutating tags to <código> or capitalizing/modifying filenames and commands.

* **🧱 Pure HTML Spacer Lines Bugfix:**
  * Lines containing solely HTML layout tags (<p></p>, <div></div>) are recognized and bypassed prior to translation engine calls.
  * Fixed regex greed (\D*) in token restoration, preventing adjacent tag collisions like <p>1_XYZ.

* **🏷️ Visual Identity and Version Bump (v1.1.0 / V1.1):**
  * Bumped suite version to **v1.1.0** (V1.1 in launcher batch and interactive console banners across all 40 languages).
  * Updated Autonomous AI Agent Guidelines (AGENTS.md and AGENTS-PT-BR.md) with the formal definition of Invariant 19.

---

### [v1.0.0] — 2026-09-25
* Official launch of the PSBBN Multilingual Translation Suite supporting 40 languages and 6 integrated modules.
* Direct Windows POSIX 0755 binary permission injection for bnupdate.tar.gz.
* Universal quote normalization for XML attributes with apostrophe/elision immunity in Romance languages.

## 👨‍💻 Credits & Acknowledgments

* **Emerson Teles** — Lead developer and sole creator of the PSBBN Multilingual Translation Suite, author of the POSIX binary injector, terminal line-wrapping algorithms, AST integrity auditor, and automated pipeline.
* **Sony Computer Entertainment** — Original developer of the PlayStation Broadband Navigator (PSBBN) operating system for PlayStation 2.
* **CosmicScale** — Author of the modern PSBBN Definitive Project modification for PS2 (target platform of the translation suite).

---

## 👨‍💻 About the Author

Developed and maintained by **Emerson Teles** (known in the community as **Emertels**).

Technology, computing, gaming, and system maintenance enthusiast dedicated to software localization into Brazilian Portuguese (PT-BR). Developer focused on practical utilities, productivity tools, intelligent PowerShell automation, and complete technical localization solutions that make modern software accessible to Brazilian users.

### 🛠️ Projects & Contributions

- [AI-Chat-Vault](https://github.com/Emertels/AI-Chat-Vault) — Portable backup and recovery tool for local chat histories across 20+ AI assistants.
- [Antigravity — PT-BR Translation](https://github.com/Emertels/Antigravity-Traducao-PTBR) — Complete Brazilian Portuguese localization package for Google Antigravity Desktop.
- [Codex Router — PT-BR Translation](https://github.com/Emertels/CodexRouter-Traducao-PTBR) — Portable translation and localization package for Codex Router Control Center in PT-BR.
- [Cursor AI — PT-BR Translation](https://github.com/Emertels/Cursor-Traducao-PTBR) — Deep Brazilian Portuguese localization and update suite for Cursor AI.
- [GPU Tweak III — PT-BR Translation](https://github.com/Emertels/GPU-Tweak-III-Traducao-PTBR) — Full PT-BR translation and automated installer for ASUS GPU Tweak III.
- [Microsoft Photos Fix](https://github.com/Emertels/Microsoft-Photos-Fix) — Advanced PowerShell & C# solution fixing fast route startup and photo viewing on Windows.
- [PSBBN-Translator](https://github.com/Emertels/PSBBN-Translator) — Enterprise translation and localization suite for the PS2 PSBBN Definitive Project in 40 languages.
- [Silent Hill: Homecoming — PT-BR Translation](https://github.com/Emertels/Silent-Hill-Homecoming-Traducao-PTBR) — Complete Brazilian Portuguese translation and revision for PC.
- [Suite-Emuladores](https://github.com/Emertels/Suite-Emuladores) — Intelligent PowerShell suite for automated downloads and updates of 56 game emulators & frontends on Windows.
- [ZCode — PT-BR Translation](https://github.com/Emertels/ZCode-Traducao-PTBR) — Full Brazilian Portuguese visual translation and localization for ZCode Desktop.

### 🌐 Connect with Me & Official Communities

<div align="left">

[![GitHub](https://img.shields.io/badge/GitHub-Emertels-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/emertels)
[![Website](https://img.shields.io/badge/Website-Emerson_Teles-0070F3?style=for-the-badge&logo=googlechrome&logoColor=white)](https://emertels.github.io)
[![Discord](https://img.shields.io/badge/Discord-Emertels%20Server-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://emertels.github.io/discord)
[![X / Twitter](https://img.shields.io/badge/X_Twitter-@emertels-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/emertels)
[![YouTube](https://img.shields.io/badge/YouTube-Emerson_Teles-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@emersonteles2379)
[![Telegram](https://img.shields.io/badge/Telegram-Aplicativos%20Mods-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/apksmodsandroid)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20Project-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/emertels)

</div>
