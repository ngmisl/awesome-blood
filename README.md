# Awesome Blood

Curated resources for [Blood](https://blood-lang.org/), a memory-safe
systems language with zero unsafe, refinement types, typed effects,
value semantics, no garbage collector, native and wasm targets.

Status warning, read first: Compiler and standard library source are not public yet, checked 20 Dec 2026. The official repo holds README, LICENSE and SECURITY only. Five CLI tools are live as binaries. Safety and speed claims cannot be audited until source lands.
This list exists so claims, tools and limits are tracked honestly.
No invented projects. Checked 20 Dec 2026.

## Official

- [blood-lang.org](https://blood-lang.org/) - site, tools, benchmarks.
- [anomalyco/blood](https://github.com/anomalyco/blood) - official repo,
  MIT, created 12 Dec 2026. Currently README, LICENSE, SECURITY only.
  Compiler and stdlib source promised next week, not public yet.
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

## Claims, labelled vendor claims until source lands

- Zero unsafe in compiler, stdlib and tools. Unauditable today.
- Refinement types prove bounds at compile time.
- Typed effects: functions declare services used (Fs, Net, Tasks,
  Arena) and errors they can fail with (needs / fails).
- Incremental, definition-addressed compiler: recheck in milliseconds.
- bgrep limits stated plainly: no CJK code pages, PCRE without
  recursion/conditionals/verbs, no --pre/--generate, no musl/Alpine,
  no Intel macOS. Platforms macOS arm64, Linux x86_64/arm64 glibc
  2.34+, Windows x86_64.

## Community

- [rattle-vs-rust](https://github.com/ngmisl/rattle-vs-rust) - wc clone
  in Rattle and Rust, with Blood on its published claims. No Blood
  version exists: compiler not public, so no language reference to
  write against. That absence is the finding.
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

Community section is honestly near-empty. Add only things that exist
and that you have opened.

## Concepts worth stealing

- Effects as capability declarations: test replaces filesystem or
  clock at compile time, in-memory handlers, static dispatch.
- Zero unsafe as a language guarantee, not a lint: SIMD loads proved
  in bounds instead of documented safety preconditions.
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

Watch it, test the tools, do not build on the language yet. Revisit
when compiler and stdlib source land with a language reference, then
audit zero-unsafe claims and reproduce benchmarks.

## Contributing

One line each: what it is, why it matters, maturity. Vendor claims
labelled as vendor claims. No production claims before source.

## License

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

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
