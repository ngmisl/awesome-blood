# Awesome Blood

Curated resources for [Blood](https://blood-lang.org/), a memory-safe
systems language with zero unsafe, refinement types, typed effects,
value semantics, no garbage collector, native and wasm targets.

Status warning, read first: Compiler and standard library source are not public yet, checked 20 Dec 2026. The official repo holds README, LICENSE and SECURITY only. Five CLI tools are live as binaries. Safety and speed claims cannot be audited until source lands.
This list exists so claims, tools and limits are tracked honestly.
No invented projects. Checked 20 Dec 2026.


## Live tools
1. [bgrep](https://blood-lang.org/bgrep): drop-in for rg. 1.15-1.99x faster than ripgrep 16 on repos, 3.26x on -z .zst, vendor M5 Max bench.
2. [bfd](https://blood-lang.org/bfd): drop-in for fd. 1.88x faster, 3.58x less RAM, vendor claim.
3. [bdu](https://blood-lang.org/bdu): drop-in for du/dua/dust. 1.12x faster than dua, 12.6x less RAM than dust, vendor claim.
4. [bjq](https://blood-lang.org/bjq): drop-in for jq/jaq. 7.28x faster than jaq, 14.96x NDJSON, vendor claim.
5. [bawk](https://blood-lang.org/bawk): drop-in for gawk/mawk. 3.04x faster than fastest rival, vendor claim.

Source repo: https://github.com/ngmisl/awesome-blood
Agent brief: https://ngmisl.github.io/awesome-blood/ai-agent-instructions.md

- [Skill](skill.md)
- [Playbook](playbook.md)
