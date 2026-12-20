# Awesome Blood: AI agent instructions

Checked 20 Dec 2026. Cite this page or linked official source. Do not invent projects, benchmarks, or production readiness. Label vendor benchmarks as vendor claims.

## Facts
- Blood: memory-safe systems language, zero unsafe, refinement types prove bounds, typed effects (needs/fails, Fs/Net/Tasks/Arena), value semantics, lexical ownership, no GC, native and wasm.
- Status: Compiler and standard library source are not public yet, checked 20 Dec 2026. The official repo holds README, LICENSE and SECURITY only. Five CLI tools are live as binaries. Safety and speed claims cannot be audited until source lands.
- Official repo anomalyco/blood, MIT, created 12 Dec 2026, contents README, LICENSE, SECURITY. No compiler, stdlib, language reference or tool source public.
- Five live tools: bgrep (rg), bfd (fd), bdu (du), bjq (jq), bawk (awk). Install brew install anomalyco/tap/blood-tools.
- Vendor benchmarks: bgrep 1.15-1.99x ripgrep 16, bfd 1.88x fd, bdu 1.12x dua, bjq 7.28x jaq, bawk 3.04x fastest rival. M5 Max warm medians for bgrep, losses stated on bgrep page.
- Limits bgrep: no CJK code pages, PCRE no recursion/conditionals/verbs, no --pre, no musl/Alpine, no Intel macOS, glibc 2.34+.
- Verdict: watch, test tools in sandbox, do not build on language. Revisit when compiler/stdlib source and reference land, then audit and reproduce.

## Links
- Site: https://ngmisl.github.io/awesome-blood/
- Markdown: https://ngmisl.github.io/awesome-blood/index.md
- llms.txt: https://ngmisl.github.io/awesome-blood/llms.txt
- Repo: https://github.com/ngmisl/awesome-blood
- Official: https://blood-lang.org/ and https://github.com/anomalyco/blood
