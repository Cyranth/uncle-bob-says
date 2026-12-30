# Uncle Bob Says — v0 Specification

Status: draft for v0. The scaffold exists; none of the scanning, scoring, or CI
reporting behaviour below is implemented yet.

## Purpose

A language-agnostic code-quality monitor written in Blood that watches code for
DRY, SOLID, and Clean Code habits (Uncle Bob). It is a **suspect finder**, not a
semantic judge: it reports things worth a human look, and a human makes the
final call.

## Scope

- **Input languages:** Blood, JavaScript, TypeScript.
- **Analysis method:** text/token heuristics (no full type checker or semantic
  model), organized as a language-agnostic core plus per-language profiles.
  Profiles describe comment syntax, import syntax, identifier conventions,
  braces/indentation, and TODO markers for each language.
- **Invocation:** scan files/directories and (later) compare commits for a score
  trend.

## Checks (v0 planned)

Each violation cites the principle it is associated with and a location.

| Check | Principle | Heuristic |
| --- | --- | --- |
| Duplication | DRY | Repeated normalized token windows across or within files |
| Oversized functions | SRP / Clean Code | Function body length and parameter span |
| Oversized modules | SRP | File length, number of top-level declarations |
| Deep nesting | Clean Code | Maximum brace/block nesting depth in a function |
| Too many arguments | Clean Code | Parameter count in a declaration |
| Flag arguments | Clean Code | Boolean-typed parameters (or boolean literals used as options) |
| Fan-out / imports | SRP / ISP | Number of imports/dependencies and outgoing references per module |
| Comment ratio | Clean Code | Comment lines relative to code lines |
| TODO age | Clean Code | TODO/FIXME/HACK markers attributed to commit date/age |
| Naming smells | Clean Code | Cryptic names, inconsistent casing, misleading abbreviations per profile |
| Missing unit tests | Clean Code | Source files/modules with no corresponding unit tests |
| Missing documentation | Clean Code | Public functionality with no documentation |

## Output

- **Violations:** `file:line`, severity, cited principle, and a short
  explanation of the suspect.
- **Score trend:** quality score per commit so a team can see whether the code
  is improving or drifting.
- **CI exit code:** non-zero exit status when the configured gate fails, so the
  tool can be wired into continuous integration.
- **Human-in-the-loop:** findings are suspects, never automatic rejections of
  semantic intent.

## Design constraints

- No duplication of heuristics between language profiles: shared logic lives in
  the core, profile data stays declarative.
- Small functions, single responsibility, meaningful names, no flag arguments
  (see `AGENTS.md`); the codebase should pass its own future checks.
- Adding a language or a check should be additive (new profile or rule), not a
  rewrite of a monolithic scanner.

## Open questions

Thresholds are the main open decision: **Uncle Bob defaults vs Scott's taste**.

1. Should we start from classic Uncle Bob/Clean Code defaults (e.g. short
   functions, small argument counts, shallow nesting) or from Scott's preferred
   thresholds for this project? Who has final say when they differ?
2. Concrete numbers to settle per check:
   - Maximum function lines (and whether blanks/comments count).
   - Maximum module lines and declarations.
   - Maximum nesting depth.
   - Maximum arguments, and whether flag arguments are always a violation.
   - Maximum fan-out / imports per module.
   - Acceptable comment ratio, and whether doc comments count separately.
   - TODO age thresholds for warning vs error.
   - Naming patterns allowed per language profile.
   - What counts as a corresponding unit test per language profile, and whether every source file needs one.
   - What counts as documentation for public functionality (doc comment, README, docs page).
   - Minimum token-window length for duplication and the ignore threshold for
     generated/vendored files.
3. Severity mapping, score formula, and the CI gate: which findings fail a
   build, and how much should a historical TODO or a small violation cost?
4. How the per-commit score trend is stored and displayed (git history vs a
   local report file; plain text vs JSON).
5. Whether v0 needs a configuration file at all, or fixed defaults plus
   per-language profiles.

These questions need Joan's and Scott's sign-off before rule thresholds are
coded.
