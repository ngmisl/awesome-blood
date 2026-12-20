# Blood playbook

Checked 20 Dec 2026. Sources: https://blood-lang.org/ https://github.com/anomalyco/blood
Site: https://ngmisl.github.io/awesome-blood/ Skill: https://ngmisl.github.io/awesome-blood/skill.md

## Verdict: watch, test tools, bank building on language

Known: Compiler and standard library source are not public yet, checked 20 Dec 2026. The official repo holds README, LICENSE and SECURITY only. Five CLI tools are live as binaries. Safety and speed claims cannot be audited until source lands. That decides building: no. Testing five drop-in tools in a sandbox is cheap and is the only evidence available today.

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
