# Blood playbook

Checked 25 Dec 2026. Sources: https://blood-lang.org/ https://github.com/anomalyco/blood
Site: https://ngmisl.github.io/awesome-blood/ Skill: https://ngmisl.github.io/awesome-blood/skill.md

## Verdict: test tools, experiment with the language, no production

Known: Blood is live, checked 27 Dec 2026: compiler, stdlib, pkg, apps and skills source public in anomalyco/blood (dev branch, MIT), blood 0.0.25 installed and tested here. Pre-alpha, no back-compat before 1.0, crypto/TLS unaudited, do not use in production. Ensures are runtime traps, not proofs. Blood's own security policy says its ownership checker still accepts some unsafe programs. That decides production: no. Testing five drop-in tools in a sandbox is cheap, and so is a small program.

Revisit trigger met: compiler, stdlib and language reference are public, and a first program is written (the llm-honeypot sinkhole). Still open: audit the unsafe code in the stdlib, reproduce bgrep bench.

## What it is
- Zero unsafe outside std, the compiler and local ffi packages, refinement types, typed effects needs/fails, value semantics, lexical ownership, no GC, native plus wasm.
- Incremental definition-addressed compiler, recheck milliseconds, vendor claim.
- Tools bgrep bfd bdu bjq bawk, pure Blood, vendor benchmarks 1.12x to 7.28x vs rivals.

## Fit screen
- Cost: MIT official, tools free binaries, brew or install scripts.
- Runs: macOS arm64, Linux x86_64/arm64 glibc 2.34+, Windows x86_64 tools. No musl, no Intel macOS.
- Safety: unaudited binaries, read install scripts, sandbox, no client data.
- Maturity: repo 12 Dec 2026, source, guide and language reference public, packages come from Git.

## Risks
- Claims unaudited, benchmark hardware M5 Max, warm medians, losses exist.
- Single vendor, API will move. 0.0.25 refuses projects pinned to 0.0.23 or older.
- 0.0.21 and 0.0.22 could miscompile some loops, fixed in 0.0.23. Rebuild what they built.
- Drop-in parity gaps: encodings, PCRE scope, niche flags.

## Checklist
- Source public? Reference public? Licence read?
- Install script read, checksum verified, sandbox run
- Parity hash before timing, warm runs, losses recorded
- Verdict and revisit trigger recorded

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

Built with Blood: llm-honeypot https://github.com/ngmisl/llm-honeypot leaderboard https://ngmisl.github.io/llm-honeypot/ sinkhole (fake internet) in Blood, policy core in Rust.

Built with Blood: blood-browser https://github.com/context-dot-dev/blood-browser headless browser by Context.dev for scraping and automation, MIT. Vendor claims: one 26 MB file, 3.8x faster and 34x less memory than headless Chromium on a 933-page crawl. Pre-alpha, no security audit, worker processes are not a sandbox. Pinned to Blood 0.0.21. Docs read 26 Dec 2026, not tested here.

Built with Blood: cordn-connector https://github.com/ngmisl/cordn-connector bot in Blood that posts GitHub repository updates to a Cordn chat, this list's updates included. Git and the official Cordn client do network and encryption, Blood does the logic. Blood 0.0.25, tests 14/14, running since 26 Dec 2026.

Built with Blood: blood-mold https://github.com/ngmisl/blood-mold slime mold that finds short ways through a maze, around stones or between several food points. Live page https://ngmisl.github.io/awesome-blood/blood-mold.html is Blood compiled to WebAssembly. Port of a Rust engine: the native programs gave the same numbers to the last bit on 246 graphs. Blood 0.0.25, tests 12/12. The page runs faster settings and can end on a slightly longer way. MITNC.

Built with Blood: blood-mail https://github.com/simciudev/blood-mail Email library for Blood apps. Switch between SMTP, provider APIs and an in-memory test outbox without changing the message. Experimental, uses Blood's unaudited TLS.
