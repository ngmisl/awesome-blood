# AGENTS.md

For agents that maintain this list or build something with Blood. Read it first, and add
what you learn. This repo is public: no keys, no contact details, nothing from a private project.

## Start here

- Blood ships its own guide, and it matches the installed compiler. Read `blood guide`, then
  `blood guide traps`. `blood guide std` has the exact signatures. Trust it over this file.
- This file only holds what that guide doesn't say, or what cost us time although it does.
- Loop: `blood check` for types, `blood test` for behavior, `blood build` last.

## Maintaining this list

- Status, tools, projects, limits and concepts stand in `README.md`, between the two `list:` marks. Edit
  them only there, then run `python3 sync.py`. It copies them to `index.html`, `index.md` and `llms.txt`.
- A pull request only has to change `README.md`. After the merge, read the project, put the entry into
  its group in alphabetical order, name its author, limits, Blood version and licence, and run `sync.py`.
- `ai-agent-instructions.md`, `skill.md` and `playbook.md` point to that list and hold no copy of it. After a
  Blood update, search the whole folder for the old version: `git grep -n '0\.0\.30'`.
- Set the dates in `sitemap.xml`, and "checked" at the top of `index.html`.
- `blood-mold.html` is a copy of `page/index.html` from [blood-mold](https://github.com/ngmisl/blood-mold),
  under that project's licence (MITNC). Change it there and copy it here, then put back the line with the
  three icon links below its title: the icons (`favicon.svg`, `favicon.ico`, `apple-touch-icon.png`) are only here.
- Add only what exists and what you opened yourself. "Tested here" means that you ran it here.
  Numbers from a vendor are called a vendor claim.
- Blood is pre-alpha and unaudited. Don't call it production ready, zero unsafe or proven.
- `master` is the live site. A bot posts every new commit on it to the Awesome Blood channel, with
  its first line. Write that line for people, and work on a branch until it's done.

## Gotchas

Reproduced on Blood 0.0.30, Linux x86_64, 1 Jan 2027, unless a line says otherwise.

### Setup and versions

- **`needs blood pkg lock`, `is not cached` or `path cannot be verified`** on a new machine or in CI:
  Blood's own packages, such as `tls` and `bsqlite`, have to be downloaded first. Run
  `blood pkg update` before `blood check`. If `package.lock` is there and fits the
  release, 0.0.30 downloads them itself, and `is not cached` only comes with `--offline`. (The third message was
  seen on 0.0.26, not on 0.0.30.)
- **To follow the latest Blood, don't pin it.** Leave `toolchain` out of `package.blood` and
  `package.lock` out of git, and run `blood pkg update` before each build. A word like `latest` is no
  valid `toolchain`. The price: a new release can break the build without a change of yours.
- **`exceeds its package.blood edge: the ref pin`** means that `package.lock` is from another Blood
  release than the one running. Look at `blood --version`, then run `blood pkg update`.
- **An older pin is refused.** 0.0.30 refuses every pin to an older version, even to 0.0.29. To build such a
  project as it is, install the version it names with `blood toolchain install 0.0.29` and set
  `BLOOD_TOOLCHAIN=0.0.29`.
- **On ARM, 0.0.30 needs Clang 18 or newer,** on a Mac Apple Clang 17 or newer. Clang 16 is still enough on
  x86-64. Debian 12 on ARM: install `clang-19` and `lld-19`. (By the release notes, not reproduced here.)
- **Skip 0.0.24.** It can wrongly report `view_escapes` for a `?` inside a loop, and 0.0.25 fixes that
  (by the release notes, we didn't run into it). From 0.0.23 to 0.0.30 our projects needed no
  other change than two permissions: `bsqlite` in 0.0.27 and `std.os.Libc` in 0.0.29, see below.
- **If you skip a release, read its notes too.** The installed `share/migrations/UPGRADE.md` covers
  only the newest one. `gh release download v0.0.27 -R anomalyco/blood -p UPGRADE.md -O -` prints another.
  Without a pin, `blood rewrite --to 0.0.30` also wants `--from` and the version you come from.
- **Rebuild what 0.0.21 or 0.0.22 built.** They could compile nested loops over pairs wrongly
  (#4872 in the release notes, not reproduced here).
- **In CI, use Blood's own installer.** It takes the latest release and checks it against the
  checksums of that release. Example: the workflow of
  [llm-honeypot](https://github.com/ngmisl/llm-honeypot/blob/main/.github/workflows/ci.yml).

### Language

- **`{ NAME }` in a pattern is always a new variable since 0.0.26,** even if a `const NAME` exists.
  `if job is .Run { LIMIT } { … }` was a comparison on 0.0.25 and is now true for every `.Run`, without a
  warning. Write `{ LIMIT: LIMIT }` to compare. Search for capitals in patterns before you update.
- **`.None` alone has no type:** `let x = .None` is refused. Write `let x: Option<str> = .None`.
- **`a ?? ""` borrows from `a`.** To keep the result, write `(a ?? "").clone()`.
- **`Vec` has no `concat`.** Use `push` in a loop, or `append_move`.
- **Slicing text can crash:** `s[a..b]` through the middle of a character traps. Test every path that
  takes text from outside with a long dash, an accent and an emoji.
- **JSON ignores unknown fields.** A typo in a safety option is then silently dropped. Put
  `@std.Json(deny_unknown_fields: true)` on every request and settings type.

### System calls

- **``this call needs `std.os.Libc` ``** for `std.os.from_raw` since 0.0.29. Add `std.os.Libc` to `needs` on every
  function up to `main`, and to its `provide`.

### Programs that others call

- **Exit 1 is also a crash.** An uncaught failure exits with 1, a trap with 101. If 1 means "no" in
  your program, callers can't tell the two apart. Only 0 may ever count as yes.
- **`ensures` is a check while the program runs, not a proof.** It stops the program.

### Network

- **`needs tls.Tls, which nothing provides here`** since 0.0.27. The README of `http` names the layers since
  0.0.29. For `tls.Unaudited`, add it to `provide` and a `Dep` for `tls` with `caps: [.Fs]`, and remove the
  `Grant` via `["http", "tls"]`: `blood pkg lock` refuses to have both.
- **The HTTP client refuses private addresses,** and `198.18.0.0/15` is one of them. Some VMs and
  VPNs answer every name with such an address, so even `api.github.com` fails there.
  `ClientFetchConfig` has `allow_private_ips: true`. Don't set it if others choose the address.
- **It doesn't read `HTTPS_PROXY`.** Behind a proxy it connects directly, or not at all.
- **`BadRecord` at `ServerHello`** means that the other end didn't answer with TLS. We saw it on a VM
  that reroutes traffic.
- For the last three: let `git` or `curl` do the transfer and keep the logic in Blood.
  [cordn-connector](https://github.com/ngmisl/cordn-connector) does that.
- **TLS and `std.crypto` are unaudited.** Compare a hash that matters with `sha256sum`.

### SQLite (`bsqlite`)

- **`cannot grant 'bsqlite' capability '.Random'`** or `requires caps: [.Random]` since 0.0.27, whose
  `bsqlite` has SQL's `random()`. Add `.Random` to `caps` in its `Dep` and in your `Package`. If another
  package uses yours, publish yours first, then add `.Random` in the other one: its `Dep` for your
  package needs it too.
- **A locked database fails at once** with `Error.Busy`, and `Database.open` itself can be the call that
  fails. `set_busy_timeout` needs an open database, so it comes too late for that. Try the whole
  open and read again, with a short pause. Six programs that keep opening one WAL file are enough:
  in three runs without any pause, 87%, 80% and 76% of the reads failed.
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
