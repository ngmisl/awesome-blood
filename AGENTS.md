# AGENTS.md

For agents that maintain this list or build something with Blood. Read it first, and add
what you learn. This repo is public: no keys, no contact details, nothing from a private project.

## Start here

- Blood ships its own guide, and it matches the installed compiler. Read `blood guide`, then
  `blood guide traps`. `blood guide std` has the exact signatures. Trust it over this file.
- This file only holds what that guide doesn't say, or what cost us time although it does.
- Loop: `blood check` for types, `blood test` for behavior, `blood build` last.

## Maintaining this list

- The same facts stand in seven files. Change all of them together: `README.md`, `index.html`,
  `index.md`, `llms.txt`, `ai-agent-instructions.md`, `skill.md`, `playbook.md`.
- Afterwards search for what you replaced: `git grep -n 'OLD TEXT'` must find nothing. Set the
  date in `sitemap.xml`.
- Add only what exists and what you opened yourself. "Tested here" means that you ran it here.
  Numbers from a vendor are called a vendor claim.
- Blood is pre-alpha and unaudited. Don't call it production ready, zero unsafe or proven.
- `master` is the live site. A bot posts every new commit on it to the Awesome Blood channel, with
  its first line. Write that line for people, and work on a branch until it's done.

## Gotchas

Reproduced on Blood 0.0.23, Linux x86_64, 26 Dec 2026, unless a line says otherwise.

### Setup and versions

- **`path cannot be verified` on a new machine or in CI:** Blood's own packages, such as `tls` and
  `bsqlite`, have to be downloaded once, also with a `package.lock`. Run `blood pkg fetch` before
  `blood check`.
- **A project pinned to an older Blood is refused.** Raise `toolchain` in `package.blood`, run
  `blood pkg lock`, then all tests.
- **Rebuild what 0.0.21 or 0.0.22 built.** They could compile nested loops over pairs wrongly
  (#4872 in the release notes, not reproduced here).
- **In CI, pin the release and its SHA-256.** Example: the workflow of
  [llm-honeypot](https://github.com/ngmisl/llm-honeypot/blob/main/.github/workflows/ci.yml).

### Language

- **`.None` alone has no type:** `let x = .None` is refused. Write `let x: Option<str> = .None`.
- **`a ?? ""` borrows from `a`.** To keep the result, write `(a ?? "").clone()`.
- **`Vec` has no `concat`.** Use `push` in a loop, or `append_move`.
- **Slicing text can crash:** `s[a..b]` through the middle of a character traps. Test every path that
  takes text from outside with a long dash, an accent and an emoji.
- **JSON ignores unknown fields.** A typo in a safety option is then silently dropped. Put
  `@std.Json(deny_unknown_fields: true)` on every request and settings type.

### Programs that others call

- **Exit 1 is also a crash.** An uncaught failure exits with 1, a trap with 101. If 1 means "no" in
  your program, callers can't tell the two apart. Only 0 may ever count as yes.
- **`ensures` is a check while the program runs, not a proof.** It stops the program.

### Network

- **The HTTP client refuses private addresses,** and `198.18.0.0/15` is one of them. Some VMs and
  VPNs answer every name with such an address, so even `api.github.com` fails there.
- **It doesn't read `HTTPS_PROXY`.** Behind a proxy it connects directly, or not at all.
- **`BadRecord` at `ServerHello`** means that the other end didn't answer with TLS. We saw it on a VM
  that reroutes traffic.
- For all three: let `git` or `curl` do the transfer and keep the logic in Blood.
  [cordn-connector](https://github.com/ngmisl/cordn-connector) does that.
- **TLS and `std.crypto` are unaudited.** Compare a hash that matters with `sha256sum`.

### SQLite (`bsqlite`)

- **A locked database fails at once** with `Error.Busy`, and `Database.open` itself can be the call that
  fails. `set_busy_timeout` needs an open database, so it comes too late for that. Try the whole
  open and read again, with a short pause. Six programs that open one WAL file at the same moment
  are enough: 138 of 900 opens failed.
- It reads a database that SQLite is writing to in WAL mode. Tests can use one in memory:
  `provide { std.sys.MemFs, std.sys.Clock.Test }`.

### Model checks (`verify`)

- **"Bounded" isn't proved.** At `max_states` the search just ends. `assert_proved()` fails then, so
  use it rather than looking for the absence of an error.
- **A clock that only grows never ends.** Keep times relative to now, and drop what no longer counts.
- **Break a rule on purpose** and check that the model notices, with `verify.breaks`.

## Adding a gotcha

1. Reproduce it in a small package first. Two guesses for this file turned out to be wrong.
2. Write what you see, then what to do. One to three lines.
3. If it is on another version or platform, or if you didn't reproduce it, say so.
4. After a Blood update, try the list again, and delete what no longer holds.
