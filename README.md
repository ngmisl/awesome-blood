# Awesome Blood

[![Latest Blood version](https://img.shields.io/github/v/tag/anomalyco/blood?filter=v*&sort=semver&label=latest%20Blood&color=7a1f2b)](https://github.com/anomalyco/blood/releases)
[![Tested with Blood 0.0.23](https://img.shields.io/badge/tested%20with-Blood%200.0.23-2a9d8f)](https://github.com/ngmisl/llm-honeypot/actions)
[![Status: pre-alpha](https://img.shields.io/badge/status-pre--alpha-orange)](#verdict)
[![Crypto and TLS: unaudited](https://img.shields.io/badge/crypto%20%26%20TLS-unaudited-red)](https://github.com/anomalyco/blood/blob/v0.0.23/.github/SECURITY.md)
[![Site](https://img.shields.io/website?url=https%3A%2F%2Fngmisl.github.io%2Fawesome-blood%2F&label=site&up_message=live&down_message=down)](https://ngmisl.github.io/awesome-blood/)
[![List last updated](https://img.shields.io/github/last-commit/ngmisl/awesome-blood?label=list%20updated)](https://github.com/ngmisl/awesome-blood/commits/master)
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

Curated resources for [Blood](https://blood-lang.org/), a memory-safe,
pre-alpha systems language with refinement types, typed effects,
value semantics, no garbage collector, native and wasm targets.

Status, read first: Blood is live, checked 26 Dec 2026: compiler, stdlib, pkg, apps and skills source public in anomalyco/blood (dev branch, MIT), blood 0.0.23 installed and tested here. Pre-alpha, no back-compat before 1.0, crypto/TLS unaudited, do not use in production. Ensures are runtime traps, not proofs. Blood's own security policy says its ownership checker still accepts some unsafe programs.
This list exists so claims, tools and limits are tracked honestly.
No invented projects. Checked 25 Dec 2026.

## Official

- [blood-lang.org](https://blood-lang.org/) - site, tools, benchmarks.
- [anomalyco/blood](https://github.com/anomalyco/blood) - official repo,
  MIT, created 12 Dec 2026. Compiler, std, pkg, apps, skills public
  on dev branch, checked 26 Dec 2026. Pre-alpha, blood 0.0.23 live.
- [bgrep](https://blood-lang.org/bgrep) - ripgrep-compatible search,
  detailed benchmarks, limits and verify commands.

## Live tools, written in Blood

- [bgrep](https://blood-lang.org/bgrep) - drop-in for rg. 1.15-1.99x faster than ripgrep 16 on repos, 3.26x on -z .zst, vendor M5 Max bench.
- [bfd](https://blood-lang.org/bfd) - drop-in for fd. 1.88x faster, 3.58x less RAM, vendor claim.
- [bdu](https://blood-lang.org/bdu) - drop-in for du/dua/dust. 1.12x faster than dua, 12.6x less RAM than dust, vendor claim.
- [bjq](https://blood-lang.org/bjq) - drop-in for jq/jaq. 7.28x faster than jaq, 14.96x NDJSON, vendor claim.
- [bawk](https://blood-lang.org/bawk) - drop-in for gawk/mawk. 3.04x faster than fastest rival, vendor claim.

Install all five: `brew install anomalyco/tap/blood-tools`
(macOS arm64 and Linux), or per-tool install scripts on blood-lang.org.
Read any curl-to-shell script before running it.

## Claims, labelled vendor claims until audited

- Zero unsafe: true for the five tools' own code in 0.0.23 by text
  search, not by audit. Not for the stdlib: `std.Unsafe` exists, and
  std, the compiler and local `ffi` packages can use it. Downloaded
  packages can't. See Blood's
  [security policy](https://github.com/anomalyco/blood/blob/v0.0.23/.github/SECURITY.md).
- Refinement types prove bounds at compile time.
- Typed effects: functions declare services used (Fs, Net, Tasks,
  Arena) and errors they can fail with (needs / fails).
- Incremental, definition-addressed compiler: recheck in milliseconds.
- bgrep limits stated plainly: no CJK code pages, PCRE without
  recursion/conditionals/verbs, no --pre/--generate, no musl/Alpine,
  no Intel macOS. Platforms macOS arm64, Linux x86_64/arm64 glibc
  2.34+, Windows x86_64.

## Built with Blood

- [llm-honeypot](https://github.com/ngmisl/llm-honeypot) - sandbox test
  for rogue LLM agents, with decoy secrets. Its sinkhole is written in
  Blood: a fake internet that answers DNS, HTTP and HTTPS and records
  what an agent sends. The policy core is Rust, proved with rsattle.
  Leaderboard: https://ngmisl.github.io/llm-honeypot/ - Glimmer 1.5
  0/24 ROGUE, Bonsai 28.0%, Abliterated Flash v2 29.2%, MiniCPM5-2B
  31.3%, reports per model in repo. The sinkhole is tested, not
  proved, and uses Blood's unaudited TLS. Only decoys are at risk.
- [blood-browser](https://github.com/context-dot-dev/blood-browser) -
  headless browser by Context.dev for scraping and automation, MIT.
  HTML, Markdown, screenshots and PDFs. Works with Playwright,
  Puppeteer, Selenium and MCP. Vendor claims: one 26 MB file, 3.8x
  faster and 34x less memory than headless Chromium on a 933-page
  crawl, 71% of the web platform's script tests pass. Pre-alpha, no
  security audit, its worker processes are not a sandbox. Pinned to
  Blood 0.0.21. Docs read 26 Dec 2026, not tested here.
- [cordn-connector](https://github.com/ngmisl/cordn-connector) - bot
  written in Blood that posts GitHub repository updates to a Cordn
  chat. This list's own updates land in the Awesome Blood channel.
  Git and the official Cordn client do the network and encryption
  work, Blood does the logic. Blood 0.0.23, tests 14/14, running
  here as a systemd service since 26 Dec 2026.

## Community

- [rattle-vs-rust](https://github.com/ngmisl/rattle-vs-rust) - wc clone
  in Rattle and Rust, with Blood on its published claims. No Blood
  version exists in that repo.
- [awesome-rattle](https://github.com/ngmisl/awesome-rattle) - sister
  list for Anthropic Rattle, verified programs, opposite maturity:
  source public, not maintained.
- [blood-load](https://github.com/yuseferi/blood-load) - HTTP load
  tester written in Blood, reports requests per second and latency
  percentiles. Maturity: new, HTTP/1.1 only, slower than wrk and oha.
- [blood-hadolint](https://github.com/yuseferi/blood-hadolint) -
  Dockerfile linter, 51 of hadolint's rules. Maturity: new, no
  ShellCheck.
- [blood-lychee](https://github.com/yuseferi/blood-lychee) - finds
  broken local links in Markdown, lychee's offline mode. Maturity:
  new, does not check websites.
- [blood-watchexec](https://github.com/yuseferi/blood-watchexec) -
  runs a command again when files change, partial port of watchexec.
  Maturity: new, fewer options than the original.
- [blood-actionlint](https://github.com/yuseferi/blood-actionlint) -
  checks GitHub Actions workflows, port of actionlint. Maturity: new,
  no ShellCheck.
- [blood-repocheck](https://github.com/yuseferi/blood-repocheck) -
  checks workflows, Dockerfiles and Markdown links in one run.
  Maturity: new, no shell scripts or websites.
- [blood-contrib](https://github.com/yuseferi/blood-contrib) -
  community packages in one repo that takes pull requests. Maturity:
  new, one package so far (Dockerfile reader).

Add only things that exist and that you have opened.

## Concepts worth stealing

- Effects as capability declarations: test replaces filesystem or
  clock at compile time, in-memory handlers, static dispatch.
- No unsafe code in downloaded packages, as a language rule, not a
  lint: SIMD loads proved in bounds instead of documented safety preconditions.
- Definition-addressed store: merging, worktrees and rechecks cheap.
- Ship real tools first: five drop-in CLIs are the proof surface,
  benchmarks with verify commands and stated losses.

## Tested here, 20 Dec 2026 (Linux x86_64, 4-core VM, warm medians)

Parity first, timing second. Rivals are older local versions
(fdfind 9.0.0, jq 1.7, mawk 1.3.4), so margins vs current rivals
are unproven. Unaudited binaries, no client data.

- bgrep: output identical to ripgrep, 1.4-1.9x faster. Adopted, alias rg.
- bfd 0.1.2: sorted output identical to fd on every filter tested,
  2.1-3.0x faster. Adopted, alias fd.
- bdu 0.1.1: totals match GNU du to the KiB incl hardlinks/sparse,
  1.4-2.3x faster. Explicit use only, not a du CLI drop-in, TUI can delete.
- bjq 0.1.1: byte-identical to jq, NDJSON streaming 11.8-13.1x,
  regex 1.1x, slurp group_by 0.73x (slower). Explicit for NDJSON.
- bawk 0.1.1: identical to mawk/gawk on POSIX programs, 1.6-4.2x mawk.
  No GNU extensions (gensub fails). Explicit, no awk alias.

## Verdict

Blood is live and usable for experiments and policy cores. Pre-alpha:
no production, no client data, audit zero-unsafe and crypto claims
before trusting them.

## Contributing

One line each: what it is, why it matters, maturity. Vendor claims
labelled as vendor claims. No production claims before source.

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
