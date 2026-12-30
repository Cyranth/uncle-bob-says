# Uncle Bob Says

Uncle Bob Says watches your code for DRY, SOLID, and Clean Code habits. It is a
language-agnostic code-quality monitor written in Blood: it will scan Blood,
JavaScript, and TypeScript with text/token heuristics and per-language
profiles, flag suspects, and help teams keep projects tidy with human review
for the final call.

## Status: early scaffold

The Blood package, a one-line banner (`Uncle Bob Says v0.1.0`), and a small
test suite are in place. **No scanning, scoring, or CI reporting is implemented
yet.** See [docs/spec.md](docs/spec.md) for the v0 design and open questions,
and [AGENTS.md](AGENTS.md) for coding and review rules.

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
blood run     # print the current banner
blood build   # build a native executable (optional)
```

`blood guide`, `blood guide std`, and `blood guide list` document the language
and standard library offline.

## Planned checks

Text/token heuristics with per-language profiles, each reporting `file:line`,
severity, and the principle cited:

- Duplication (DRY)
- Oversized functions and modules (SRP / Clean Code)
- Deep nesting and too many arguments (Clean Code)
- Flag arguments (Clean Code)
- Fan-out / imports (SRP / ISP)
- Comment ratio and TODO age (Clean Code)
- Naming smells (Clean Code)

Planned output: violations, a score trend per commit, and a CI exit code.
Findings are suspects; a human makes the final semantic call. Thresholds (Uncle
Bob defaults vs Scott's taste) are still open in `docs/spec.md`.

## Contributing

Work on a topic branch, never push to `main`, and open a pull request for Scott
to review and approve. Run `blood check` and `blood test` before asking for
review.

## Licence

MIT — see [LICENSE](LICENSE).
