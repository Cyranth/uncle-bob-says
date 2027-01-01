# Uncle Bob Says

Uncle Bob Says watches your code for DRY, SOLID, and Clean Code habits. It is a
language-agnostic code-quality monitor written in Blood: it scans Blood,
JavaScript, and TypeScript (including `.jsx` and `.tsx`) with text/token
heuristics and declarative per-language profiles, flags suspects, and returns an
exit code for CI. Findings are suspects; a human makes the final semantic call.

## Status: scanner core and six checks

The Blood package, language-agnostic scanner, per-language profiles, six
checks, and unit test suites are implemented. Score trends across commits and
configuration files are not implemented yet (see [docs/spec.md](docs/spec.md)
and [AGENTS.md](AGENTS.md) for design and review rules).

## Build, test, and run with Blood

Requires [Blood](https://github.com/anomalyco/blood) 0.0.28 and Clang 16+ (Clang
18 is used here). Put Blood on `PATH`:

```sh
export PATH="$HOME/.blood/bin:$HOME/.local/bin:$PATH"
export LD_LIBRARY_PATH="$HOME/.local/clang18/usr/lib/llvm-18/lib:$HOME/.local/clang18/usr/lib/x86_64-linux-gnu"
```

```sh
blood check   # type and effect check
blood test    # run *_tests.blood suites
blood lint    # lint pass
blood run     # scan the current directory
blood build   # build a native executable (optional)
```

`blood guide`, `blood guide std`, and `blood guide list` document the language
and standard library offline.

## Usage

```sh
blood run                 # scan the current directory
blood run -- path/to/dir  # scan a directory recursively
blood run -- path/to/file.blood
```

The tool prints `Uncle Bob Says v0.1.0` first, then one line per violation:

```text
path/to/file.blood:12 [warning] Clean Code: function 'many' takes 5 parameters (max 3)
```

Exit status is `0` when no violations are found and `1` when any violation is
found, so it can gate CI. The scan recurses through `.blood`, `.js`, `.jsx`,
`.ts`, and `.tsx` files, skipping `.git`, `node_modules`, `.blood`, and
`__tests__` directories. Test files are excluded because they intentionally
contain bad fixtures or framework-owned tests: Blood `*_tests.blood`; JS/TS
`.test.*` and `.spec.*` (`.js`, `.jsx`, `.ts`, `.tsx`); and files inside
`__tests__` directories. Scanning test files with looser thresholds is a later
decision (see `docs/spec.md` open questions).

## Implemented checks

Thresholds are Uncle Bob / Clean Code defaults defined as named constants in
`thresholds.blood`; a config file is planned for issue #10.

| Check | Principle | Default heuristic |
| --- | --- | --- |
| Oversized functions | SRP / Clean Code | More than 20 lines |
| Oversized modules | SRP | More than 300 code lines (blanks and comments excluded) |
| Deep nesting | Clean Code | Brace/block depth over 3 inside a function |
| Too many arguments | Clean Code | More than 3 parameters |
| Flag arguments | Clean Code | Any boolean-typed parameter (`bool` / `boolean`) |
| Duplication | DRY | 6 or more consecutive normalized code lines repeated within or across files |

Language syntax (comment prefix, function-declaration starters and prefixes,
boolean type token) is declarative in `profile.blood`. Adding a language means
adding a profile; adding a check means adding a rule, not rewriting the scanner.

Duplication is a text heuristic, not a parser: it trims leading and trailing
whitespace, skips blank and comment-only lines, and hashes 6-line windows
across the scanned files. Windows with fewer than 24 ASCII identifier
characters (`A-Z`, `a-z`, `0-9`, `_`) in total (average under 4 per line) are
skipped so runs of braces, punctuation, and short tokens stay quiet. Each
duplicated block is reported once under `DRY` at its first occurrence in sorted
`(path, line)` order, naming the other `path:line` locations. Renamed variables
are not detected (see [docs/spec.md](docs/spec.md) for the full rules and
limits).

## Planned checks

Further checks in `docs/spec.md` (fan-out, comment ratio, TODO age, naming
smells, missing tests, missing documentation) and a per-commit score trend
remain planned.

## Contributing

Work on a topic branch, never push to `main`, and open a pull request for Scott
to review and approve. Run `blood check`, `blood test`, and `blood lint` before
asking for review, and verify that `blood run` is clean on this repository.

## Licence

MIT — see [LICENSE](LICENSE).
