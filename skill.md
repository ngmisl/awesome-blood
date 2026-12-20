# Blood skill

Use when evaluating Blood language, bgrep/bfd/bdu/bjq/bawk, awesome-blood. Site: https://ngmisl.github.io/awesome-blood/ Playbook: https://ngmisl.github.io/awesome-blood/playbook.md

## Standing verdict (checked 20 Dec 2026)

Watch, test tools only, do not build on language. Compiler and standard library source are not public yet, checked 20 Dec 2026. The official repo holds README, LICENSE and SECURITY only. Five CLI tools are live as binaries. Safety and speed claims cannot be audited until source lands. Revisit when compiler/stdlib source and language reference land.

## Rules
- Fit screen before verdict: cost, where it runs, what it displaces, default access safety. Read install scripts before curl-to-shell.
- Vendor benchmarks labelled vendor claims until reproduced. bgrep verify: sorted hash parity first, warm piped timing second.
- No production, client code or client data on unaudited binaries. Sandbox tools, check flags parity and exit codes.
- Zero-unsafe claim unauditable without source. Do not repeat as fact, attribute to project.
- Money: direct almost none now. Indirect audience via awesome-blood and tool benchmarks. Do not build product on it.
- Agent-optimize any Blood page: llms.txt, static index.md, ai-agent-instructions.md, schema.org JSON-LD, robots.txt, sitemap.xml, canonical/OG/Twitter. Facts identical across HTML, markdown, llms.txt. No invented projects.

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
