# Blood playbook

Sources: https://blood-lang.org/ https://github.com/anomalyco/blood
Site: https://ngmisl.github.io/awesome-blood/ Skill: https://ngmisl.github.io/awesome-blood/skill.md

## Verdict: test tools, experiment with the language, no production

Known: Blood is live and public, pre-alpha, no back-compat before 1.0, crypto and TLS unaudited. The current status, tested version, projects and test results are in https://ngmisl.github.io/awesome-blood/index.md, and only there. That decides production: no. Testing five drop-in tools in a sandbox is cheap, and so is a small program.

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
- Single vendor, API will move. 0.0.30 refuses every project pinned to an older version, even to 0.0.29.
- 0.0.21 and 0.0.22 could miscompile some loops, fixed in 0.0.23. Rebuild what they built.
- Drop-in parity gaps: encodings, PCRE scope, niche flags.

## Checklist
- Source public? Reference public? Licence read?
- Install script read, checksum verified, sandbox run
- Parity hash before timing, warm runs, losses recorded
- Verdict and revisit trigger recorded
