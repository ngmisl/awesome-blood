# Awesome Blood

[![Latest Blood version](https://img.shields.io/github/v/tag/anomalyco/blood?filter=v*&sort=semver&label=latest%20Blood&color=7a1f2b)](https://github.com/anomalyco/blood/releases)
[![Tested with Blood 0.0.30](https://img.shields.io/badge/tested%20with-Blood%200.0.30-2a9d8f)](https://github.com/ngmisl/llm-honeypot/actions)
[![Status: pre-alpha](https://img.shields.io/badge/status-pre--alpha-orange)](#before-you-rely-on-it)
[![Crypto and TLS: unaudited](https://img.shields.io/badge/crypto%20%26%20TLS-unaudited-red)](https://github.com/anomalyco/blood/blob/v0.0.30/.github/SECURITY.md)
[![Site](https://img.shields.io/website?url=https%3A%2F%2Fngmisl.github.io%2Fawesome-blood%2F&label=site&up_message=live&down_message=down)](https://ngmisl.github.io/awesome-blood/)
[![List last updated](https://img.shields.io/github/last-commit/ngmisl/awesome-blood?label=list%20updated)](https://github.com/ngmisl/awesome-blood/commits/master)
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

Curated resources for [Blood](https://blood-lang.org/), a memory-safe,
pre-alpha systems language with refinement types, typed effects,
value semantics, no garbage collector, native and wasm targets.

[Official](#official) ·
[Tools from the Blood team](#tools-from-the-blood-team) ·
[Community projects](#community-projects)
([apps](#apps), [libraries](#libraries-and-runtimes), [developer tools](#developer-tools)) ·
[Related](#related) ·
[Before you rely on it](#before-you-rely-on-it) ·
[Concepts](#concepts-worth-stealing) ·
[Add yours](#contributing) ·
[For agents](#for-agents)

<!-- list:start. sync.py copies this part to index.html, index.md and llms.txt -->

**Status.** The compiler, stdlib, packages, apps and skills are public in
anomalyco/blood (dev branch, MIT). Blood 0.0.30 is installed and tested here,
checked 1 Jan 2027. Pre-alpha: no back-compat before 1.0, crypto and TLS
unaudited, do not use it in production. More under
[Before you rely on it](#before-you-rely-on-it).

## Official

- [blood-lang.org](https://blood-lang.org/) - Site, tools and benchmarks.
- [anomalyco/blood](https://github.com/anomalyco/blood) - Official repository,
  MIT, created 12 Dec 2026. Compiler, stdlib, packages, language guide and
  the source of the five tools.

## Tools from the Blood team

Install all five with `brew install anomalyco/tap/blood-tools` on macOS arm64
and Linux, or with the install scripts on blood-lang.org. Read any
curl-to-shell script before running it.

Vendor claims come from blood-lang.org. "Here" is our own test of 20 Dec 2026
on Linux x86_64, a 4-core VM: same output first, speed second. The rivals were
older local versions (fdfind 9.0.0, jq 1.7, mawk 1.3.4), so margins against
current ones are unproven. Unaudited binaries, no client data.

- [bgrep](https://blood-lang.org/bgrep) - Searches text, like rg. Vendor claim:
  1.15-1.99x faster than ripgrep 16 on repos, 3.26x on `-z` .zst, on an M5 Max.
  Here: same output as ripgrep, 1.4-1.9x faster, we use it as rg. No CJK code
  pages, no recursion, conditionals or verbs in PCRE, no `--pre` or
  `--generate`, no musl/Alpine, no Intel macOS.
- [bfd](https://blood-lang.org/bfd) - Finds files, like fd. Vendor claim: 1.88x
  faster, 3.58x less RAM. Here, 0.1.2: same sorted output on every filter
  tested, 2.1-3.0x faster, we use it as fd.
- [bdu](https://blood-lang.org/bdu) - Shows disk usage, like du, dua and dust.
  Vendor claim: 1.12x faster than dua, 12.6x less RAM than dust. Here, 0.1.1:
  same totals as GNU du to the KiB, hardlinks and sparse files included,
  1.4-2.3x faster. Its options are not du's, and its TUI can delete files.
- [bjq](https://blood-lang.org/bjq) - Queries JSON, like jq and jaq. Vendor claim:
  7.28x faster than jaq, 14.96x on NDJSON. Here, 0.1.1: same bytes as jq,
  11.8-13.1x faster on streamed NDJSON, 1.1x on regex, slower on a slurped
  group_by (0.73x).
- [bawk](https://blood-lang.org/bawk) - Runs awk programs, like gawk and mawk.
  Vendor claim: 3.04x faster than the fastest rival. Here, 0.1.1: same output on POSIX
  programs, 1.6-4.2x faster than mawk. No GNU extensions, gensub fails.

## Community projects

Descriptions read between 28 Dec 2026 and 2 Jan 2027. Not tested here unless this page says so.

**Which Blood?** Version 0.0.30 refuses every project pinned to an older version,
even to 0.0.29. To build a pinned project, install the version its entry names. The
projects by ngmisl follow the latest Blood, and their tests passed here with 0.0.30.

### Apps

- [blood-browser](https://github.com/context-dot-dev/blood-browser) by Context.dev -
  Headless browser for scraping and automation: HTML, Markdown, screenshots
  and PDFs. Works with Playwright, Puppeteer, Selenium and MCP. Vendor claims:
  one 26 MB file, 3.8x faster and 34x less memory than headless Chromium on a
  933-page crawl, 71% of the web platform's script tests pass. No security
  audit, and its worker processes are not a sandbox. Pinned to Blood 0.0.21. MIT.
- [blood-mold](https://github.com/ngmisl/blood-mold) by ngmisl -
  Slime mold that finds short ways through a maze, around stones or between
  food points. [Draw walls and watch it find another way](https://ngmisl.github.io/awesome-blood/blood-mold.html):
  the page is Blood compiled to WebAssembly. Its Rust original gave the same
  numbers to the last bit on 246 graphs. The page runs faster settings and can
  end on a slightly longer way. MITNC.
- [blood-ocr](https://github.com/ngmisl/blood-ocr) by ngmisl -
  Reads the text in scans, photos of paper and screenshots, in English and
  Arabic. One program with Tesseract's trained models built in, the Arabic one
  trained further, the rest is Blood. Marks doubtful words. On 100 real English
  scans level with Tesseract 5.3.4 (97.1% and 97.0% of the words), on 100 invented
  office pages ahead (98.7% and 85.5%). Arabic words missed on 120 invented
  pictures: 1.8% in five everyday typefaces, most used in training, and 5.2% in
  five that it had never seen (Tesseract 11.4% and 18.5%). Numbers in Arabic digits
  next to Arabic words: 86.0% of 1,157 exactly right, 1.6% wrong without a mark.
  Real Arabic scans and phone photos not tested, no handwriting. MITNC.
- [blood-pdf](https://github.com/ngmisl/blood-pdf) by ngmisl -
  Reads PDFs for language models: first a map of the file, then a word search,
  then only the pages needed, as clean text. Leaves out text that a person would
  not see, and shows it on request. On 308 manuals it found 99.9% of the words
  that pdftotext finds. Reads scans too, with blood-ocr. No encrypted files. MITNC.
- [blood-pow](https://github.com/ngmisl/blood-pow) by ngmisl -
  Puts an email address on a public page so that reading it takes work: the
  address is encrypted, and the answer to a proof of work is the key. No server.
  For the browser as WebAssembly, 74 KB. With 2 million tries about half a second in
  Chromium on a cloud computer, phones not measured. Stops bots that only read the
  page, not those that run it. MITNC.
- [blood-stt](https://github.com/forktheseguys/blood-stt) by forktheseguys -
  Turns speech into text on your own computer: one program that runs the models
  TinyASR, Cohere Transcribe, Parakeet, Whisper and Canary, for whole recordings or
  while you speak. No network code. You download the models yourself, 30 to 740 MB
  each, with their own licences. Its own benchmark, on one Linux server without a
  graphics card: a minute of speech in 0.5 s with TinyASR (9.0% of English words
  wrong) and 1.6 s with Cohere (4.5%). Mistakes counted only in English, French and
  Spanish, with clean voices. Measured on a single Mac, and on Windows only tried
  under Wine. Builds here with Blood 0.0.28, not run here. Apache-2.0.
- [BloodBank](https://github.com/ngmisl/bloodbank) by ngmisl -
  AI agent for the terminal. Works with a ChatGPT or Claude plan, through the makers'
  own programs, or with a key for OpenAI, Anthropic, NanoGPT and similar services. The
  commands it runs are locked into a sandbox: they see the project but none of your
  other files, and have no internet until you allow it, and then only public
  addresses, nothing on your computer or home network. Shortens long output to save
  tokens. Carries tools of the Blood team, blood-pdf, blood-ocr and the playbook of
  this list. Its [homepage](https://ngmisl.github.io/bloodbank/) is a static site made
  with bloodpress, with two demos in WebAssembly. Tested mostly against a stand-in
  service, and only briefly with real models. 60 ways out of the sandbox were tried
  and none worked: a test, not a proof, and no audit. Linux only. MITNC.
- [BloodRawr](https://github.com/Ennyw/bloodrawr) by Ennyw -
  Archive manager in a native window, and a joke about free trials that never
  end. Opens RAR, 7z, ZIP, TAR, ISO and more, makes ZIPs. 1.6 MB on Windows,
  3.7 MB on Linux. There is also an
  [MCP server](https://github.com/Ennyw/bloodrawr/tree/main/mcp) of about 800 KB
  that lets AI apps list, read and search inside archives without extracting
  them. Window and server are Blood, the C library libarchive reads the archives.
  Passwords only for ZIPs, and only in the MCP server. The Windows and MCP
  downloads aren't signed. By its own README not yet tried on Windows 11 or a
  real Linux desktop. Blood 0.0.28, not pinned. MIT.
- [Bloodstone](https://github.com/Psycarlo/bloodstone) by Psycarlo -
  Nostr relay for teams. Only members can read and write, unless you open it.
  Can also store the members' pictures and videos, and takes over settings and
  backups from the relay Haven. In its own benchmark faster than strfry,
  nostr-rs-relay and Haven at most tasks. Needs the C library libsecp256k1,
  and a proxy for TLS. An experiment by its own README, not audited: keep
  backups. Made with Blood 0.0.26. MIT.
- [BloodyPDF](https://github.com/warp143-cyber/bloodypdf) by warp143 -
  Local-first PDF toolkit with a desktop app, CLI and reusable library. Combine
  images and PDFs, target upload limits, fill and flatten forms, number pages
  and digitally sign documents. Never saves over a file that is there. Limits by its
  own docs: no multiline or XFA fields, only Latin text in forms, and answers from
  before can stay recoverable in a flattened file, so it can't black out secrets.
  Passwords and signing need an optional Python part. Source only, for macOS, Ubuntu
  and Windows. Here its code was partly read and `blood check` passes, it was not run.
  Pinned to Blood 0.0.30. MITNC.
- [Cadaver](https://github.com/Archee-Studio/cadaver) by Archee-Studio -
  Headless CAD program for the command line: reads, edits and converts DWG and
  DXF drawings and renders them to PNG, SVG and PDF. A port of the Rust library
  acadrust. Research preview: a conversion can leave out records it can't store and
  counts them, constraints are kept but not solved, and recent output has not been
  opened in AutoCAD, so work on copies. macOS and Linux. Made with Blood 0.0.30:
  `blood check` passes here, its 1,690 tests were not run here. MPL-2.0.
- [Coldblood](https://github.com/0motionguy/coldblood) by 0motionguy -
  Turns web pages, PDFs, scans and Office files into Markdown, crawls websites and
  says what they are built with. Command line, library and MCP server. Its nine
  engines are Blood in WebAssembly and ask for no files or network, the program
  around them is TypeScript and needs Node.js. Builds on Blood Browser, bloodparse
  and pdfsheaf. A crawl ignores `robots.txt` unless you add `--robots`. Scans only in
  Latin letters, and formulas in PDFs have not been measured yet. Made with Blood
  0.0.30: `blood check` passes here for five engines, the other four fetch sources
  first and were not checked. Tests not run here. MIT.
- [cordn-connector](https://github.com/ngmisl/cordn-connector) by ngmisl -
  Bot that posts GitHub repository updates to a Cordn chat, this list's
  updates included. Git and the official Cordn client do the network and
  encryption work, Blood does the logic. In use since 26 Dec 2026. MITNC.
- [Drip](https://github.com/kriai/drip) by kriai -
  Push-to-talk dictation for the Mac: hold a key, speak, and the words are typed
  at the cursor. Speech recognition runs on the Mac, through the separate program
  [blood-stt](https://github.com/forktheseguys/blood-stt), also Blood. The app has
  no network code, doesn't type into password fields, and keeps what you said in a
  plain file on the Mac. A layer of Objective-C handles the key, the microphone and
  pasting. Needs the Accessibility permission. Version 0.0.1, built from source, only
  for Apple silicon with macOS 15 or later. Most of the code that touches the Mac was
  read here, the app was not run. Blood 0.0.28. MIT.
- [Hemo](https://github.com/dazacode/hemo) by dazacode -
  Animation, music and video editor in a browser tab, without an account
  ([open it](https://dazacode.github.io/hemo/app/)). Draw frame by frame, animate in 2D
  and 3D, write the score, cut the film and export MP4 or WebM. The core is Blood as
  WebAssembly, partly ported from projects that it names. A local server adds agents
  over MCP, Blender and audio plugins, and listens only on your own computer. Early
  alpha: used mostly in Chrome on Apple silicon, Windows is experimental, phones were
  only emulated. Projects stay in the browser, so save files of them. `blood check`
  passes here, it was not run. Not the browser Hemoglobin, whose command is also
  `hemo`. Pinned to Blood 0.0.30. AGPL-3.0.
- [Hemoglobin](https://github.com/G-man3207/Hemoglobin) by G-man3207 -
  Web browser with an engine of its own: HTML, CSS, JavaScript, WebAssembly, layout,
  fonts and network code are Blood, and by its README nothing comes from another
  browser. For people and for agents: over MCP an agent can work in the tab you have
  open, once you allow it, and Playwright and Puppeteer can drive it. One file of 43 MB
  on Linux, also for macOS and Windows, where the window is newer. Each page runs in a
  locked process. Its own benchmark of 0.10.0 next to Chrome 158: 44 instead of 347 MiB
  with one page open, but 17.0 instead of 23.4 in Speedometer, as it has no JIT. Young, many sites
  work and some don't, and nobody has audited its security: no banking in it. The code
  that locks the pages in was read here, the browser was not run. Pinned to Blood 0.0.26. GPL-3.0.
- [KiCad Blood](https://github.com/BackplaneWorks/kicad-blood) by BackplaneWorks -
  Port of KiCad's board and schematic engine from C++, with a desktop editor in
  Rust. Opens and saves KiCad 10 files, runs ERC and DRC, exports fabrication
  files, answers KiCad's IPC API. DRC, the router and the editor are partial:
  keep regular KiCad for production boards. Experimental, not endorsed by
  KiCad. Needs Blood 0.0.20. GPL-3.0-or-later.
- [llm-honeypot](https://github.com/ngmisl/llm-honeypot) by ngmisl -
  Sandbox test for rogue LLM agents, with decoy secrets. Its sinkhole is
  written in Blood: a fake internet that records what an agent sends. The
  policy core is Rust, proved with rsattle. The sinkhole is tested, not proved,
  and uses Blood's unaudited TLS. MITNC.
- [Overwatch](https://github.com/trimdev/overwatch) by trimdev -
  macOS system monitor in a strip beside the Dock: CPU, GPU, memory, temperature,
  power, network, disk and the busiest process. Calls AppKit from Blood, with no
  C, Objective-C or Swift and no dependencies. Apple silicon with macOS 15 or later
  only, and you build it yourself: there is no notarized download. Runs without
  root, so it can't name a system process as the busiest. Finds the Dock through a
  call that Apple doesn't document, so a macOS update could break that. Its code was
  read here, the app was not run. Pinned to Blood 0.0.25; without the pin,
  `blood check` passes here with 0.0.30. MIT.

### Libraries and runtimes

- [blood-contrib](https://github.com/yuseferi/blood-contrib) by yuseferi -
  Community packages in one repository that takes pull requests. Two so far:
  a Dockerfile reader, and INI files. Pinned to Blood 0.0.23. MIT.
- [blood-instructor](https://github.com/Zul-Qarnain/blood-instructor) by Zul-Qarnain -
  Gets clean data out of a language model: you describe the fields, it checks
  the JSON reply and asks again with the exact errors. For OpenAI-compatible
  servers. By its own change log not yet tried with a live model. Version
  0.3.1, 47 offline tests. Pinned to Blood 0.0.26. MIT.
  [Registry page](https://blood.supply/registry/#/zul-qarnain/instructor).
  **Disclaimer:** that registry is an outside service, not an official part of
  Blood. We don't use it and haven't checked it. Use it at your own risk.
- [blood-mail](https://github.com/simciudev/blood-mail) by simciudev -
  Email for Blood apps through 15 providers or your own SMTP server, and a
  test outbox in memory. By its own README, only Resend was tried with a real
  account. TLS 1.3 only, unaudited. Tested by its author on Blood 0.0.25. MIT.
- [blood-mssql](https://github.com/culpritsql/blood-mssql) by culpritsql -
  Driver for Microsoft SQL Server: queries, streamed results, stored procedures,
  transactions and bulk loading. Encrypted connections only (TDS 8.0 with TLS 1.3),
  so on Linux it needs SQL Server 2025. Uses Blood's unaudited TLS. A preview for
  development and evaluation, by its own README. All 893 offline tests pass here,
  not tried here with a real SQL Server. Pinned to Blood 0.0.28. MIT.
- [BloodChat](https://github.com/bloodchat/core) by bloodchat -
  Building blocks for encrypted chat without a server of your own: direct
  connections or the I2P network, direct messages, rooms, files, and audio and
  video frames. Keys are agreed with X25519 and ML-KEM-768 together, against future
  quantum computers too. A library, no finished app yet.
  [Website](https://bloodchat.github.io/). Pre-alpha and unaudited, so don't trust it
  with real secrets. Group encryption with PQ-MLS and the C interface are planned
  and not in the code yet. ML-KEM is C code (mlkem-native), OpenSSL 3.5 is optional.
  Made with Blood 0.0.30: `blood check` passes here, its 267 tests were not run
  here. Its README says MIT, its licence file is AGPL-3.0.
- [blu](https://github.com/cortesi/blu) by cortesi -
  Luau, the scripting language, embedded in Blood: type checker, bytecode
  compiler and virtual machine, native or in the browser.
  [Playground](https://cortesi.github.io/blu/). Experimental, no class
  declarations yet. Pinned to Blood 0.0.20. MIT.
- [SerumUI](https://github.com/rishabhx29/serumui) by rishabhx29 -
  UI components you copy into your app: 151 by its README, built on `pkg/ui`, with
  six palettes, 30 shaders, a native gallery and a
  [browser showcase](https://serumbits.pages.dev/). The text and Markdown
  editors do plain editing, not rich text, and Windows is experimental.
  `blood check` passes here with 0.0.29 and 0.0.30. Its author reports 51 passing
  tests on 0.0.29, not run here. MIT, by its own licence file. 58 components
  name React Bits as their source, and
  [that licence](https://github.com/DavidHDev/react-bits/blob/main/LICENSE.md)
  doesn't allow redistributing its components, "ported" versions included.
- [Tokiobleeds](https://github.com/yuriharrison/Tokiobleeds) by yuriharrison -
  Runs many TCP connections on one thread without blocking, with time limits, and
  spreads work over up to 64 workers that stop together. Covers a part of what Tokio
  does for Rust: plain TCP only, so encryption is up to your app, no UDP or name
  lookup, and one slow callback holds up every connection of its loop. In its own
  benchmark on one Mac it needs about half of Go's memory at similar speed. macOS and
  Linux. Tested by its author with Blood 0.0.28. The library was read here and
  `blood check` passes with 0.0.30, its tests were not run here. MIT.

### Developer tools

The tools by yuseferi are new, pinned to Blood 0.0.22, and MIT.

- [blood-actionlint](https://github.com/yuseferi/blood-actionlint) by yuseferi -
  Checks GitHub Actions workflows, a port of actionlint. No ShellCheck or
  pyflakes on the scripts inside.
- [blood-hadolint](https://github.com/yuseferi/blood-hadolint) by yuseferi -
  Finds mistakes in Dockerfiles, with 51 of hadolint's rules. No ShellCheck.
- [BloodKit](https://github.com/z99wE/BloodKit) by z99wE -
  Checks WebAssembly packages before they go to npm: missing files, size,
  changed functions. Also packs Blood code as an npm module with types, for
  functions that take numbers, bytes or text and need nothing from the host.
  Needs Node.js 20. 13 of 13 tests pass here, and it packed its own Blood
  example with 0.0.26, although that is pinned to 0.0.23. MIT.
- [blood-load](https://github.com/yuseferi/blood-load) by yuseferi -
  Load test for an HTTP server: requests per second and latency percentiles.
  HTTP/1.1 only, and slower than wrk and oha.
- [blood-lychee](https://github.com/yuseferi/blood-lychee) by yuseferi -
  Finds broken links between files and headings in Markdown, the offline part
  of lychee. Does not check websites.
- [bloodpress](https://github.com/ngmisl/bloodpress) by ngmisl -
  Static site generator. A folder of Markdown goes in, a website comes out: HTML,
  a Markdown twin of every page, `llms.txt` and a sitemap. Before it writes, it
  reports dead links, missing pictures and typing mistakes with file and line. Its
  [guide](https://ngmisl.github.io/bloodpress/) is made with it. No preview server,
  no lists of posts, tags, feeds or search. Tried on Linux only. Needs Blood 0.0.30.
  MITNC.
- [Blood Probe](https://github.com/liqdmetal/blood-probe) by liqdmetal -
  Compares Blood releases on the same workloads and isolates regressions in
  packages. Saved results can be replayed offline, without Blood.
  Experimental, Python and Blood. Pinned to Blood 0.0.24. MIT.
- [blood-repocheck](https://github.com/yuseferi/blood-repocheck) by yuseferi -
  Runs blood-actionlint, blood-hadolint and blood-lychee together, on your
  machine or as a GitHub Action.
- [BloodVessel](https://github.com/z99wE/BloodVessel) by z99wE -
  Checks container images and stores them by checksum, as one small program
  without a background service. Also on
  [npm](https://www.npmjs.com/package/bloodvessel). Experimental. 27 of 27
  tests pass here, and it refused changed files and archives that try to write
  outside their folder. Not a Docker replacement yet: in 0.1.0 a real image
  could be imported here, but not fully unpacked or started. Pinned to Blood
  0.0.26. MIT.
- [blood-watchexec](https://github.com/yuseferi/blood-watchexec) by yuseferi -
  Runs a command again when files change, a partial port of watchexec. Fewer
  options than the original, no Windows.

## Related

- [awesome-rattle](https://github.com/ngmisl/awesome-rattle) by ngmisl - Sister
  list for Anthropic's Rattle, a language for verified programs.
- [rattle-vs-rust](https://github.com/ngmisl/rattle-vs-rust) by ngmisl - The same
  small wc in Rattle and Rust. Blood appears with its published claims only.

## Before you rely on it

Fine for experiments and policy cores. No production and no client data.

- **Vendor claims stay vendor claims** until somebody repeats them.
- **"Zero unsafe" is only true for the five tools' own code** in 0.0.30, by text
  search, not by audit. `std.Unsafe` exists, and std, the compiler and local
  `ffi` packages can use it. Downloaded packages can't.
- **The ownership checker still accepts some unsafe programs**, says Blood's own
  [security policy](https://github.com/anomalyco/blood/blob/v0.0.30/.github/SECURITY.md).
- **Crypto and TLS are unaudited.**
- **Ensures are runtime traps, not proofs.** Refinement types do prove bounds at
  compile time.
- **The tools run on** macOS arm64, Linux x86_64 and arm64 with glibc 2.34+, and
  Windows x86_64.

## Concepts worth stealing

- Effects as capability declarations: functions name the services they use (Fs,
  Net, Tasks, Arena) and the errors they can fail with. A test replaces the
  filesystem or the clock at compile time.
- No unsafe code in downloaded packages, as a language rule, not a
  lint: SIMD loads proved in bounds instead of documented safety preconditions.
- Definition-addressed store: rechecks in milliseconds, cheap merging and
  worktrees.
- Ship real tools first: five drop-in CLIs, benchmarks with verify commands and
  stated losses.

<!-- list:end -->

## Contributing

Send a pull request that changes only `README.md`. Put your project in the group
that fits, in alphabetical order:

```markdown
- [name](https://github.com/you/name) by you - What it does. What it can't do
  yet. Which Blood version. Licence.
```

It has to exist, and we read it before we merge. Speed claims are called vendor
claims. We copy the entry to the site afterwards.

## For agents

[AGENTS.md](AGENTS.md) has the rules for this list and the gotchas we ran into
with Blood. The site also has [llms.txt](llms.txt), an
[agent brief](ai-agent-instructions.md), a [skill](skill.md) and a
[playbook](playbook.md).

## License

This list, site text and examples are licensed under the
[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)
(`LicenseRef-MITNC-1.0`): MIT-style terms for everyone except
Anthropic, PBC and its affiliates, personnel acting on its behalf,
and its crawlers, training/evaluation pipelines, products and
internal research models. All text-and-data-mining rights are
reserved, including under EU DSM Directive Art. 4(3).

Note: this is source-available, not OSI Open Source or FSF Free
Software. The Open Source Definition (section 5) forbids
discrimination against persons or groups, so a license excluding a
named company cannot be OSI-approved. GitHub displays it as Other.

Blood itself is separate: MIT, anomalyco/blood. This license covers
only this repository's own material, not Blood or linked projects.
