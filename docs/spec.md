# Uncle Bob Says — v0 Specification

Status: v0 in progress. The language-agnostic scanner, three language profiles,
and the first six checks are implemented; scoring, trend reporting, and the
remaining checks below are still planned.

## Purpose

A language-agnostic code-quality monitor written in Blood that watches code for
DRY, SOLID, and Clean Code habits (Uncle Bob). It is a **suspect finder**, not a
semantic judge: it reports things worth a human look, and a human makes the
final call.

## Scope

- **Input languages:** Blood, JavaScript, TypeScript (including `.jsx` and
  `.tsx`).
- **Analysis method:** text/token heuristics (no full type checker or semantic
  model), organized as a language-agnostic core plus per-language profiles.
  Profiles describe comment syntax, function-declaration patterns, boolean type
  tokens, file extensions, and test-file patterns for each language; they are
  declarative data in `profile.blood`.
- **Invocation:** scan files/directories and (later) compare commits for a score
  trend.

## Checks

Each violation cites the principle it is associated with and a location.

| Check | Status | Principle | Heuristic |
| --- | --- | --- | --- |
| Duplication | Planned | DRY | Repeated normalized token windows across or within files |
| Oversized functions | Implemented | SRP / Clean Code | Function body length over 20 lines |
| Oversized modules | Implemented | SRP | More than 300 code lines (blanks and comments excluded) |
| Deep nesting | Implemented | Clean Code | Maximum brace/block nesting depth over 3 in a function |
| Too many arguments | Implemented | Clean Code | More than 3 parameters in a declaration |
| Flag arguments | Implemented | Clean Code | Boolean-typed parameters (`bool` / `boolean`) |
| Fan-out / imports | Planned | SRP / ISP | Number of imports/dependencies and outgoing references per module |
| Comment ratio | Planned | Clean Code | Comment lines relative to code lines |
| TODO age | Planned | Clean Code | TODO/FIXME/HACK markers attributed to commit date/age |
| Naming smells | Planned | Clean Code | Cryptic names, inconsistent casing, misleading abbreviations per profile |
| Missing unit tests | Implemented | Clean Code | Source file with a function declaration and no corresponding unit test file |
| Missing documentation | Planned | Clean Code | Public functionality lacking documentation that explains why, a constraint, or non-obvious behaviour (not a name restatement) |

## Thresholds decision

Thresholds are settled for v0: **classic Uncle Bob / Clean Code defaults**,
defined as named constants in one place (`thresholds.blood`): 20 function
lines, 300 module code lines, nesting depth 3, and 3 parameters; boolean flag
arguments are always violations. A configuration file to override defaults is
deferred to **issue #10**. The codebase is expected to pass its own checks
without weakening these thresholds.

Test files are excluded from scans: they hold deliberately bad fixtures or
framework-owned tests, so scanning them would report intentional data as
findings. Blood: `*_tests.blood`. JS/TS: `.test.js`, `.test.jsx`, `.test.ts`,
`.test.tsx`, `.spec.js`, `.spec.jsx`, `.spec.ts`, `.spec.tsx`, and files inside
`__tests__` directories. Generated/vendored directories (`.git`, `node_modules`,
`.blood`) are also skipped.

## Missing unit tests (implemented)

Each non-test source file in Blood, JS/JSX, or TS/TSX that contains at least one
function declaration and has no corresponding unit test file produces one
`[warning] Clean Code` violation at line 1 (a whole-file concern), with a
message naming the expected test location(s). The check reuses the profile's
function-declaration heuristics; it does not parse the language.

Correspondence is derived from the declarative profile data (`extensions`,
`test_suffixes`, `test_dir_names`) in `profile.blood`, with `<stem>` being the
source file's name without its extension:

- **Blood:** sibling `<stem>_tests.blood` (for example `checks.blood` →
  `checks_tests.blood`).
- **JavaScript:** sibling `<stem>.test.js`, `<stem>.test.jsx`, `<stem>.spec.js`,
  or `<stem>.spec.jsx`; or `<stem>.js`, `<stem>.jsx` (also `.test`/`.spec`
  variants) inside a sibling `__tests__` directory.
- **TypeScript:** the JavaScript pattern with `.ts`/`.tsx`.

Files with no function declarations (package manifests such as `package.blood`,
type-only files, re-export barrels) are exempt: there is no behaviour to
unit-test, so flagging them is noise. A matching test must be a sibling or in a
sibling `__tests__` directory; a wrong stem (`checks2_tests.blood` for
`checks.blood`), a matching name in an unrelated directory (such as a separate
`tests/` tree), or a test inside `.git`, `node_modules`, or `.blood` does not
count. Test files themselves are never flagged and their contents are never
checked by other checks, but a directory walk records their presence, including
descending into `__tests__`. A single-file scan checks the filesystem for the
expected sibling locations. Violation order is sorted by source path so it does
not depend on filesystem walk order.

Limits: this is a naming-convention **presence** check only. Presence does not
prove that the test exercises the source or provides useful coverage. Tests in a
separate `tests/` tree are not recognised until configuration (issue #10) can
declare them; the same configuration work is where alternative test layouts can
be expressed.

## Output

- **Violations (implemented):** `file:line`, severity, cited principle, and a
  short explanation of the suspect, printed after the banner.
- **Score trend (planned):** quality score per commit so a team can see whether
  the code is improving or drifting.
- **CI exit code (implemented):** exit `1` when any violation is found, `0`
  when clean, so the tool can be wired into continuous integration.
- **Human-in-the-loop:** findings are suspects, never automatic rejections of
  semantic intent.

## Design constraints

- No duplication of heuristics between language profiles: shared logic lives in
  the core, profile data stays declarative.
- Small functions, single responsibility, meaningful names, no flag arguments
  (see `AGENTS.md`); the codebase passes its own checks.
- Adding a language or a check should be additive (new profile or rule), not a
  rewrite of a monolithic scanner.

## Open questions

1. Severity mapping, score formula, and the CI gate: which findings fail a
   build, and how much should a historical TODO or a small violation cost?
2. How the per-commit score trend is stored and displayed (git history vs a
   local report file; plain text vs JSON).
3. Configuration file format and precedence for issue #10 (defaults, project
   overrides, per-language overrides).
4. Concrete numbers and rules for the remaining planned checks: maximum fan-out
   / imports per module, acceptable comment ratio, TODO age thresholds for
   warning vs error, naming patterns allowed per language profile, what counts
   as useful documentation (not a name restatement) and meaningful test
   coverage beyond naming presence, and minimum token-window length for
   duplication.
5. Whether test files should be scanned with looser thresholds instead of being
   excluded entirely (and which checks would apply).
