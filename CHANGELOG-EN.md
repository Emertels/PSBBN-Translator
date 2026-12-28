# Version History / Changelog (English)

[Português (Brasil)](CHANGELOG-PT-BR.md) | [README](README-EN.md)

---

## [v1.4.0]

* **Fixed `RetroAchievements` token shielding:** Replaced the previous placeholder (`XYZ_RETRO_ACHIEVEMENTS_XYZ`) with the opaque token `QZXRETROACHVQZX` across all modules (including the standalone `Script PSBBN` script), preventing Google Translate from altering the placeholder's internal spelling (such as `XYZ_RETRO_ACHIEVMENTS_XYZ` in Russian for keys `GAME_INSTALLER_89` and `GAME_INSTALLER_97`). Token restoration also accepts variants with or without the second `E` (`ACHIEVE?MENTS`).
* **Context-aware Portuguese article rules (`pt` and `pt-pt`):** Added contextual rules in `Apply-TermReplacements` to insert the definite article where it reads naturally (`ativar/desativar/habilitar/configurar/usar o RetroAchievements`, `suporte ao RetroAchievements`, `selecionar/usar o OPL/Neutrino/Ember/RiptOPL`), while keeping short progress messages (such as `Instalando PS2 Linux...`) clean without unnecessary articles.
* **Two-line bulleted language selection prompt (`•`) & v1.4.0 bump:** The language selection screen across all 7 scripts now displays two bulleted lines localized in all 40 languages (`• Choose one or more language options and press ENTER` and `• Example: 23,27`, without a space after the comma), and all script titles, `.bat`, and READMEs were updated to `v1.4.0` (`V1.4`).
* **Cancellation notices (`Esc` & `X`) and automatic cleanup:** During downloads and translations, bulleted notices (`•`) always appear at the end of the progress block with distinct colors — `Esc` in yellow (`deletes the current downloaded file`), `X` in red (`deletes all downloaded language files from this session`, leaving other folders untouched), and a cyan notice that the original downloaded file will be automatically deleted after 100% translation completion.

---

## [v1.3.0] — 2026-12-15

* **System PSBBN source:** The suite downloads the public Codeload archive from the [PSBBN Definitive Project Language Packs repository](https://github.com/CosmicScale/PSBBN-Definitive-Project-Language-Packs), extracts only `eng/`, and uses those files as the source mapped to `opt0/bn/`. Codeload avoids relying on GitHub's anonymous REST API, which can return HTTP 403. If the download fails, a compatible local source can be used as a fallback.
* **System PSBBN download fix:** Removed the duplicate argument that passed the interface language into the package download call.
* **Source version tracking:** The suite calculates a SHA-256 fingerprint of the English file tree and records the revision used in `output/.source-version`. When the source changes, the previous output is preserved in `output/.history`.
* **Optional `bnupdate.tar.gz` at the end & automatic cleanup:** Generating `bnupdate.tar.gz` is no longer a forced step inside `System PSBBN` (which now runs 4 translation steps `[1/4]`–`[4/4]`) and is instead offered as a green `[T]` option on the end-navigation bar (for both option `[5]` and option `[7]` — Translate All Tools, which also displays its own localized completion banner across all 40 languages). The `.source-version` metadata folder is no longer written to `System PSBBN/output/` and is automatically removed upon completion, `Esc` cancellation, or closing via `X`. In `top.xml`, official brand/service names (`PlayStation®Now!`, `SCEJ Ch.`, `GAMECITY`, `BIGLOBE`, `So-Net`) are preserved across all 40 languages while `CHANNEL` continues to be translated.
* **Protected terms:** `Ember` and `RetroAchievements` remain unchanged while system files are translated.
* **Localized interface:** The System PSBBN title and descriptions follow the selected interface language. Script PSBBN descriptions were refreshed in the available languages and no longer rely on a fixed line count. The C# here-string delimiter that caused red startup errors was also fixed.
* **Tool titles:** Main-menu labels and module headers now use the localized titles for the selected interface language. The official `PSBBN Launcher for Windows` name and author credit are preserved.
* **Download progress:** Downloads show a percentage, visual progress bar, received and total size in KB, and real-time speed in KB/s, without showing byte sizes.
* **Download completion:** At 100%, the transfer speed disappears while the final size remains in KB. A localized green message names the completed file before translation starts.
* **Translation progress:** The translation bar also shows the source size in KB, without displaying network speed while processing.
* **Esc cancellation:** Esc interrupts active downloads and translation requests, removes partial files and downloaded sources, clears registered temporary artifacts, and returns to the menu. A later attempt starts with a fresh download.
* **Translation notices:** The interface shows a red Esc instruction for cancelling and returning to the main menu, followed by a yellow notice that downloaded sources are removed automatically.
* **Organized, localized notices:** The notices now sit directly below the progress bar with consistent indentation and colors, in the selected interface language across all 40 supported languages.
* **Options and exit:** Invalid-option messages no longer ask the user to press Enter. The System PSBBN language grid now offers `[0] Exit` without a redundant Enter hint.
* **Back from interface language selection:** The interface-language picker uses `[B] Back` instead of `[0]` across all modules and standalone scripts.
* **Organized per-tool stages:** Each module displays its localized header before work begins and numbers download, translation, and output generation in its own sequence. System PSBBN uses five stages (download, copy, XML, ATOK, and package); other modules show only the stages they perform.
* **Completed-download summary:** The green completion line now shows the filename followed by its final size in KB. Speed remains visible during transfer and disappears at completion; the final progress stays at 100% without a rate.
* **Progress text cleanup:** Removed a redundant English confirmation about extracting the System PSBBN source, localized the notice for preserving previous output, removed the doubled colon from the choice prompt, and removed “(Enter)” from the exit label.
* **System progress text:** Fixed remaining progress labels that mixed English with the selected language, including ATOK Help and XML string translation.
* **Localized text:** Download status wording has corrected accents, and the green completion message names the downloaded file instead of reporting bytes.
* **Input folder cleanup:** Downloaded sources are removed after translation or cancellation. Local fallback files and results in `output` are preserved.
* **Documentation:** The Portuguese and English READMEs, AGENTS guidelines, and `_Docs/` manuals (`MANUAL_PSBBN_TRANSLATOR.md`, `MANUAL_PSBBN_TRANSLATOR_PTBR.md`, and `SCRIPT_LINE_FITTING_ALGORITHM.md`) were updated with the v1.3.0 rules (`Language Packs` source, `Esc` cancellation, `KB`/`KB/s` progress, automatic `input/` cleanup, protected terms, and removal of fixed counts).
* **Repository image:** The featured `assets/preview.png` image was updated on GitHub without publishing a release.
* **Windows Launcher:** Checked Launcher 1.3.2 text against the existing translations; no language data update was needed.
* **Unified English source helper (`System PSBBN`):** Download, extraction, and SHA-256 verification routines for `eng/` are now embedded directly inside `PSBBN-Translator.ps1` and `System PSBBN/Translate-System-PSBBN.ps1`, removing the standalone `Get-PSBBNEnglishSource.ps1` file.
* **Tool titles & main banner credit:** All six tool names in the main menu and module headers remain in clean English across all 40 languages (`Changelog Main`, `Changelog Patch`, `Readme`, `Script PSBBN`, `System PSBBN`, and `Launcher for Windows`). The `[ By Emerson Teles ]` credit is displayed exclusively in the main suite banner.
* **Unified progress bars & file size placement:** Across all download and translation progress bars, percentages now appear to the right of the bar (`[█████] 100%` / `( 100.0% )`). File sizes (`KB`/`MB`) now appear next to the filename/path (`Source`, `Destination`, and download completion), and duplicate step prefixes (e.g. `[3/3] [OK]`) were removed.
* **Documentation & invariants alignment:** Fixed UTF-8 BOM encoding across `AGENTS` and `README` files, removed hardcoded string/line counts, and added `Ember`, `RetroAchievements`, and `RiptOPL` to the protected terminology table.
* **Step headers & progress hint localization:** Added `Write-StepHeader` with clean separators and consistent 3-step numbering (`[1/3]` download, `[2/3]` translation, `[3/3]` output generation) across standalone modules and 5 steps in `System PSBBN`, removing duplicate prefixes (`[1/2] [i]`). Fixed UI language resolution via `Get-ActiveUILangCode` so `Esc` and auto-delete notices match the active OS/UI language from startup.
* **Translation engine precision across 40 languages:** Locked source language to English (`sl=en` instead of `sl=auto`) in translation requests to prevent misdetection of short menu terms, prioritized the modern JSON endpoint (`gtx`) ahead of the HTML fallback (`/m`) across all modules, and expanded token shielding from a full scan of CosmicScale's upstream repository (`RiptOPL`, `Definitive Frankenstein PS2 Loader`, `ATA BDM Assault Driver`, `Neutrino`, `POPStarter`, `POPSLoader`, `MMCE`, `MX4SIO`, `xeRAbora`, `PS1VmodeNeg`, `PS1VModeNeg`, `wLaunchELF`, `wLaunchELF_R3Z`, `wLaunchELF-R3Z`, `LaunchELF`, `R3CONFIGURATOR`, `MemCard Pro`, `MemCard Pro 2`, `Retro GEM`, `OPL Manager`, `FreeHDBoot`, `FreeMcBoot`, `HDL Dump`, `PFS Shell`, `PFS Fuse`, `MechaPwn`, `SD2PSX`, `NHDDL`, `PS2BBL`, `PS2RD`, `OSDSYS`, `DNAS`, `NetMD`, `Ember`, `RetroAchievements`, `backend`/`back-end`, and `frontend`/`front-end`). For Portuguese across all scripts, added regional and fluency rules: keeping `Memory Card` / `Memory Cards` and `Memory Card Virtual` / `Memory Cards Virtuais` in Brazilian Portuguese (`pt`) while using `cartão de memória` / `cartões de memória` and `Cartão de Memória Virtual` / `Cartões de Memória Virtuais` in European Portuguese (`pt-pt`), context-aware adaptation of `Browser` to `Rotina de pesquisa` in system/`Coleção de Jogos` contexts (`pt`/`pt-pt` only), article, agreement, and spacing fixes (`Integração com o RetroAchievements`, `o ATA BDM Assault Driver`, `a inicialização`, `.vcd`, `substitui o OPL,`, `substitui o POPS e o POPStarter`, `em relação ao POPStarter`, `do POPS para o Ember`, `Jogos de PS1`/`Jogos de PS2`), and fixes for literal mistranslations (`Voltar-end` → `backend`, `para lançar jogos` → `para iniciar jogos`).
* **Option `[7]` — Translate All Tools in batch:** Added a seventh main menu option (localized across all 40 languages), allowing users to select one or more languages once and automatically run all 6 tools sequentially into their respective `output/` folders.
* **Polished & consistent final UI:** Step headers `[1/3]`–`[3/3]` and `[1/5]`–`[5/5]` (including `System PSBBN`) standardized in cyan with uniform separators, progress bars and integer percentages rendered in white (`100%`), unified green completion line (`[OK] Translated: [ X / Y ] <file> (<size>)`), final step combining generated file and completion confirmation without duplicate boxes, dedicated `"Choose one or more language options and press ENTER"` and `"Choose an interface language option and press ENTER"` prompts (without `(00, 01 - 40, B)`) localized across all 40 languages, green language number and short-code badge on tool banners (e.g. `[ 27-PT-BR ]`), `Esc` and auto-delete hints framed by gray dashed lines and cleared upon completion, `Source:`/`Destination:` path lines removed, gray dashed dividers in language selection, UI language picker, and bottom navigation with `[Esc]` in red, inverted main-menu yellow palette (top notice/credit in bright yellow; main title with green `[ By Emerson Teles ]` and tool titles `[1]`–`[7]` in dark yellow) along with *"Tool to translate CosmicScale's PSBBN Definitive Project."* across all 40 languages, `Launcher for Windows` refinements (uppercase `TIP:` prefix across all 40 languages, step `[2/3]` showing selected language numbers in order, and aligned `[OK]` lines in `[3/3]` without the redundant gray line in step 2), and automatic cleanup of downloaded inputs and partial translations on both `Esc` cancellation and closing the window via `X`.
* **Uppercase preservation & shielding in `Script PSBBN`:** `Script PSBBN` now runs `Protect-TermsBeforeTranslation` (protecting `APA-Jail` and all technical terms) and preserves leading uppercase letters whenever the English source string starts with an uppercase letter.
* **Suite version:** The suite and System PSBBN module titles now display V1.3.

---

## [v1.2.0] — 2026-11-28

* **Term Protection (CosmicScale Feedback):** Added dedicated token shielding to prevent translating `Ember` (`XYZ_EMBER_XYZ`) and `RetroAchievements` (`XYZ_RETRO_ACHIEVEMENTS_XYZ`) across all languages in the main suite (`PSBBN-Translator.ps1`) and the `Readme` module.
* **Portable Release:** Published `PSBBN-Translator-v1.2-Portable.zip` containing exclusively the suite scripts.

---

## [v1.1.0] — 2026-09-28

* **PlayStation Controller Physical Buttons Protection (START & SELECT):**
  * Intelligent differentiation between hardware controller buttons and natural language verbs/menus across all 40 languages.
  * Uppercase buttons (START, SELECT) and controller button combinations (SELECT + START + L1, L1 + ... + START) remain strictly in English, exactly as stamped on original Sony hardware worldwide.
  * Natural verbs and phrases (To start a graphical interface..., Select which titles appear..., Start menu, Start Mode) localize smoothly and naturally.
  * Post-translation fail-safe sweeps prevent button combinations or qualifiers like botón START from being localized to INICIO or SELECCIONAR.

* **Developer Name Immunity (CosmicScale):**
  * The upstream developer and reverse engineer's name **CosmicScale** (or **Cosmic Scale**) is strictly shielded across all 6 submodules and the master suite, preventing literal translation errors (e.g., *"Escala Cósmica"*, *"Kosmische Skala"*, *"Échelle Cosmique"*).

* **Literal Inline Code Preservation (XYZICODE):**
  * Inline backticked code (`list-builder.py`) is now held directly in memory during Markdown tokenization without HTML tags.
  * Prevents Google Translate from mutating tags to `<código>` or capitalizing/modifying filenames and commands.

* **Pure HTML Spacer Lines Bugfix:**
  * Lines containing solely HTML layout tags (`<p></p>`, `<div></div>`) are recognized and bypassed prior to translation engine calls.
  * Fixed regex greed (`\D*`) in token restoration, preventing adjacent tag collisions like `<p>1_XYZ`.

* **Visual Identity and Version Bump (v1.1.0 / V1.1):**
  * Bumped suite version to **v1.1.0** (V1.1 in launcher batch and interactive console banners across all 40 languages).
  * Updated Autonomous AI Agent Guidelines (`AGENTS.md` and `AGENTS-PT-BR.md`) with the formal definition of Invariant 19.

---

## [v1.0.0] — 2026-09-25

* **Official Launch:** Public release of the PSBBN Multilingual Translation Suite supporting 40 languages and 6 integrated modules.
* **POSIX Permission Injection:** Direct Windows POSIX 0755 binary permission injection for `bnupdate.tar.gz`.
* **XML Normalization:** Universal quote normalization for XML attributes with apostrophe/elision immunity in Romance languages.
