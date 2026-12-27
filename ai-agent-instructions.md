# Awesome Blood: AI agent instructions

Checked 25 Dec 2026. Cite this page or linked official source. Do not invent projects, benchmarks, or production readiness. Label vendor benchmarks as vendor claims.

## Facts
- Blood: memory-safe systems language, zero unsafe outside std, the compiler and local ffi packages, refinement types prove bounds, typed effects (needs/fails, Fs/Net/Tasks/Arena), value semantics, lexical ownership, no GC, native and wasm.
- Status: Blood is live, checked 27 Dec 2026: compiler, stdlib, pkg, apps and skills source public in anomalyco/blood (dev branch, MIT), blood 0.0.25 installed and tested here. Pre-alpha, no back-compat before 1.0, crypto/TLS unaudited, do not use in production. Ensures are runtime traps, not proofs. Blood's own security policy says its ownership checker still accepts some unsafe programs.
- Official repo anomalyco/blood, MIT, created 12 Dec 2026, contents compiler, stdlib, packages, language guide and the source of the five tools.
- Five live tools: bgrep (rg), bfd (fd), bdu (du), bjq (jq), bawk (awk). Install brew install anomalyco/tap/blood-tools.
- Vendor benchmarks: bgrep 1.15-1.99x ripgrep 16, bfd 1.88x fd, bdu 1.12x dua, bjq 7.28x jaq, bawk 3.04x fastest rival. M5 Max warm medians for bgrep, losses stated on bgrep page.
- Limits bgrep: no CJK code pages, PCRE no recursion/conditionals/verbs, no --pre, no musl/Alpine, no Intel macOS, glibc 2.34+.
- Verdict: Blood live pre-alpha, experiments and policy cores, no production, audit claims.

## Links
- Site: https://ngmisl.github.io/awesome-blood/
- Markdown: https://ngmisl.github.io/awesome-blood/index.md
- llms.txt: https://ngmisl.github.io/awesome-blood/llms.txt
- Repo: https://github.com/ngmisl/awesome-blood
- Official: https://blood-lang.org/ and https://github.com/anomalyco/blood

Built with Blood: llm-honeypot https://github.com/ngmisl/llm-honeypot leaderboard https://ngmisl.github.io/llm-honeypot/ sinkhole (fake internet) in Blood, policy core in Rust.

Built with Blood: blood-browser https://github.com/context-dot-dev/blood-browser headless browser by Context.dev for scraping and automation, MIT. Vendor claims: one 26 MB file, 3.8x faster and 34x less memory than headless Chromium on a 933-page crawl. Pre-alpha, no security audit, worker processes are not a sandbox. Pinned to Blood 0.0.21. Docs read 26 Dec 2026, not tested here.

Built with Blood: cordn-connector https://github.com/ngmisl/cordn-connector bot in Blood that posts GitHub repository updates to a Cordn chat, this list's updates included. Git and the official Cordn client do network and encryption, Blood does the logic. Blood 0.0.25, tests 14/14, running since 26 Dec 2026.

Built with Blood: blood-mold https://github.com/ngmisl/blood-mold slime mold that finds short ways through a maze, around stones or between several food points. Live page https://ngmisl.github.io/awesome-blood/blood-mold.html is Blood compiled to WebAssembly. Port of a Rust engine: the native programs gave the same numbers to the last bit on 246 graphs. Blood 0.0.25, tests 12/12. The page runs faster settings and can end on a slightly longer way. MITNC.

Built with Blood: blood-mail https://github.com/simciudev/blood-mail Email library for Blood apps. Switch between SMTP, provider APIs and an in-memory test outbox without changing the message. Experimental, uses Blood's unaudited TLS.
