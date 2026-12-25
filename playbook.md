# Blood playbook

Checked 25 Dec 2026. Sources: https://blood-lang.org/ https://github.com/anomalyco/blood
Site: https://ngmisl.github.io/awesome-blood/ Skill: https://ngmisl.github.io/awesome-blood/skill.md

## Verdict: watch, test tools, bank building on language

Known: Blood is live, checked 25 Dec 2026: compiler, stdlib, pkg, apps and skills source public in anomalyco/blood (dev branch, MIT), blood 0.0.22 installed and tested here. Pre-alpha, no back-compat before 1.0, crypto/TLS unaudited, do not use in production. Ensures are runtime traps, not proofs. That decides building: no. Testing five drop-in tools in a sandbox is cheap and is the only evidence available today.

Revisit trigger: compiler and stdlib source plus language reference public. Then audit zero unsafe, reproduce bgrep bench, write a small program.

## What it is
- Zero unsafe, refinement types, typed effects needs/fails, value semantics, lexical ownership, no GC, native plus wasm.
- Incremental definition-addressed compiler, recheck milliseconds, vendor claim.
- Tools bgrep bfd bdu bjq bawk, pure Blood, vendor benchmarks 1.12x to 7.28x vs rivals.

## Fit screen
- Cost: MIT official, tools free binaries, brew or install scripts.
- Runs: macOS arm64, Linux x86_64/arm64 glibc 2.34+, Windows x86_64 tools. No musl, no Intel macOS.
- Safety: unaudited binaries, read install scripts, sandbox, no client data.
- Maturity: repo 12 Dec 2026, no source, no reference, no registry known.

## Risks
- Claims unauditable, benchmark hardware M5 Max, warm medians, losses exist.
- Single vendor, compiler cleanup may slip, API will move.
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
