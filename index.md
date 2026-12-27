# Awesome Blood

Curated resources for [Blood](https://blood-lang.org/), a memory-safe,
pre-alpha systems language with refinement types, typed effects,
value semantics, no garbage collector, native and wasm targets.

Status, read first: Blood is live, checked 27 Dec 2026: compiler, stdlib, pkg, apps and skills source public in anomalyco/blood (dev branch, MIT), blood 0.0.25 installed and tested here. Pre-alpha, no back-compat before 1.0, crypto/TLS unaudited, do not use in production. Ensures are runtime traps, not proofs. Blood's own security policy says its ownership checker still accepts some unsafe programs.
This list exists so claims, tools and limits are tracked honestly.
No invented projects. Checked 25 Dec 2026.


## Live tools
1. [bgrep](https://blood-lang.org/bgrep): drop-in for rg. 1.15-1.99x faster than ripgrep 16 on repos, 3.26x on -z .zst, vendor M5 Max bench.
2. [bfd](https://blood-lang.org/bfd): drop-in for fd. 1.88x faster, 3.58x less RAM, vendor claim.
3. [bdu](https://blood-lang.org/bdu): drop-in for du/dua/dust. 1.12x faster than dua, 12.6x less RAM than dust, vendor claim.
4. [bjq](https://blood-lang.org/bjq): drop-in for jq/jaq. 7.28x faster than jaq, 14.96x NDJSON, vendor claim.
5. [bawk](https://blood-lang.org/bawk): drop-in for gawk/mawk. 3.04x faster than fastest rival, vendor claim.

## Built with Blood

- [llm-honeypot](https://github.com/ngmisl/llm-honeypot): sinkhole (fake internet) in Blood, policy core in Rust, leaderboard https://ngmisl.github.io/llm-honeypot/ Glimmer 1.5 0/24 ROGUE, Bonsai 28.0%, Abliterated Flash v2 29.2%, MiniCPM5-2B 31.3%.
- [blood-browser](https://github.com/context-dot-dev/blood-browser): headless browser by Context.dev for scraping and automation, MIT. Vendor claims: one 26 MB file, 3.8x faster and 34x less memory than headless Chromium on a 933-page crawl. Pre-alpha, no security audit, worker processes are not a sandbox. Pinned to Blood 0.0.21. Docs read 26 Dec 2026, not tested here.
- [cordn-connector](https://github.com/ngmisl/cordn-connector): bot in Blood that posts GitHub repository updates to a Cordn chat, this list's updates included. Git and the official Cordn client do network and encryption, Blood does the logic. Blood 0.0.25, tests 14/14, running since 26 Dec 2026.
- [blood-mold](https://github.com/ngmisl/blood-mold): slime mold that finds short ways through a maze, around stones or between several food points. Live page https://ngmisl.github.io/awesome-blood/blood-mold.html is Blood compiled to WebAssembly. Port of a Rust engine: the native programs gave the same numbers to the last bit on 246 graphs. Blood 0.0.25, tests 12/12. The page runs faster settings and can end on a slightly longer way. MITNC.
- [blood-mail](https://github.com/simciudev/blood-mail) - Email library for Blood apps. Switch between SMTP, provider APIs and an in-memory test outbox without changing the message. Experimental, uses Blood's unaudited TLS.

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

Source repo: https://github.com/ngmisl/awesome-blood
Agent brief: https://ngmisl.github.io/awesome-blood/ai-agent-instructions.md

- [Skill](skill.md)
- [Playbook](playbook.md)
