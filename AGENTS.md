# AGENTS.md

Guidance for coding agents working on Uncle Bob Says.

## What this project is

Uncle Bob Says is a language-agnostic code-quality monitor written in Blood. It
will scan Blood, JavaScript, and TypeScript with text/token heuristics and
per-language profiles, flag suspects against SOLID, DRY, and Clean Code (Uncle
Bob), report scores across commits, and return an exit code for CI. The tool
flags suspects; a human makes the final semantic call.

The Blood package builds, tests, and scans Blood, JavaScript, and TypeScript
for six Clean Code, SOLID, and DRY checks (oversized functions, oversized
modules, deep nesting, too many arguments, flag arguments, and duplication).
Score trends and the remaining checks in `docs/spec.md` are not implemented
yet.

## Code rules (SOLID, DRY, Clean Code)

Follow the same rules the tool will eventually check for:

- **Single responsibility:** one function does one thing; one module owns one
  concern. Keep language profiles, scanners, rules, and reporting separate.
- **Open/closed and substitutable:** add a new language or check by adding a
  profile/rule, not by editing a long branch in a central dispatcher.
- **Interface segregation and dependency inversion:** pass narrow interfaces
  (e.g. a reader or a text extractor) instead of whole hosts; keep the core
  independent of filesystem, git, and CLI details.
- **DRY:** put thresholds, profiles, and shared parsing helpers in one place.
  Do not copy-paste heuristics between languages or between checks.
- **Small pieces:** short functions and modules, shallow nesting, few
  arguments, low fan-out. Prefer a named helper over a boolean option.
- **No flag arguments:** never pass a `bool` to switch behaviour inside a
  function; split into two clear functions or use a dedicated enum/struct.
- **Meaningful names:** names say intent, not implementation mechanics; no
  cryptic abbreviations, no misleading names, no dead code or commented-out
  code.
- **Clean comments:** comments explain why, not what — a constraint, a
  non-obvious behaviour, or a warning. Do not restate the name, signature, or
  obvious behaviour of the code below; let meaningful names carry that. Keep
  any TODOs dated so their age can be judged.
- **Tested and documented:** every source file has corresponding unit tests,
  and public functionality is documented where documentation adds information
  beyond its name and signature (why, a constraint, non-obvious behaviour, or
  a warning). Restating the name is not documentation and must not be added to
  satisfy this rule. The tool will check for both; hold this codebase to it
  from the start.
- **Explicit effects and errors:** declare `needs` and `fails` in Blood
  signatures; keep `main` thin; write tests in sibling `*_tests.blood` files.

## Blood workflow

- Run `blood guide`, `blood guide std`, and `blood guide list` when unsure about
  Blood syntax or stdlib signatures.
- Blood is at `~/.blood/bin/blood`; put `~/.blood/bin` and `~/.local/bin` on
  `PATH`. Clang 18 lives under `~/.local/clang18`; if needed, set
  `LD_LIBRARY_PATH=$HOME/.local/clang18/usr/lib/llvm-18/lib:$HOME/.local/clang18/usr/lib/x86_64-linux-gnu`.
- Remember: `let` is mutable, `.len()` not `.len`, `mut`/`move` at call sites,
  `-> T` with `fails { E }` for failures, `provide { ... }` for effects.

## Branch and pull request workflow

- Work on a topic branch off `main` (for example `joan/scaffold`). **Never push
  directly to `main`.**
- Keep changes focused and the diff reviewable; leave uncommitted work for Joan
  to review unless explicitly asked to commit.
- Open a pull request targeting `main`. Joan is project manager; **Scott
  (@Cyranth, see `.github/CODEOWNERS`) reviews and approves merges.**
- Do not merge, push, or switch branches without an explicit request.
- Post review feedback as a comment on the PR (attributed, dated) before a fix
  is dispatched. Every change traces to a ticket or a recorded review comment.
  Commit message bodies state the why, not just the what. Chat discussion
  leaves no trace in history.

## Verify before handing off

```sh
export PATH="$HOME/.blood/bin:$HOME/.local/bin:$PATH"
blood check
blood test
blood run
```

`blood check` verifies types and effects; `blood test` runs the
`*_tests.blood` suites; `blood run` prints the current banner. Both `blood
check` and `blood test` must pass before requesting review. `blood lint` is
also useful before finishing. Do not commit Blood build artifacts (see
`.gitignore`).
