# Uncle Bob Says — v0 Specification

Status: v0 in progress. The language-agnostic scanner, three language profiles,
and six checks (oversized functions, oversized modules, deep nesting, too many
arguments, flag arguments, and duplication) are implemented; scoring, trend
reporting, and the remaining checks below are still planned.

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
| Duplication | Implemented | DRY | 6 or more consecutive normalized code lines repeated within or across files |
| Oversized functions | Implemented | SRP / Clean Code | Function body length over 20 lines |
| Oversized modules | Implemented | SRP | More than 300 code lines (blanks and comments excluded) |
| Deep nesting | Implemented | Clean Code | Maximum brace/block nesting depth over 3 in a function |
| Too many arguments | Implemented | Clean Code | More than 3 parameters in a declaration |
| Flag arguments | Implemented | Clean Code | Boolean-typed parameters (`bool` / `boolean`) |
| Fan-out / imports | Planned | SRP / ISP | Number of imports/dependencies and outgoing references per module |
| Comment ratio | Planned | Clean Code | Comment lines relative to code lines |
| TODO age | Planned | Clean Code | TODO/FIXME/HACK markers attributed to commit date/age |
| Naming smells | Planned | Clean Code | Cryptic names, inconsistent casing, misleading abbreviations per profile |
| Missing unit tests | Planned | Clean Code | Source files/modules with no corresponding unit tests |
| Missing documentation | Planned | Clean Code | Public functionality lacking documentation that explains why, a constraint, or non-obvious behaviour (not a name restatement) |

### Duplication (DRY) rules and limits

- **Text heuristic, not parsing:** lines are compared as normalized text, with
  no syntax tree or type model. Lines are trimmed with `trim_line` in
  `text.blood` (spaces and tabs on the left; spaces, tabs, and carriage returns
  on the right); blank lines and lines starting with the profile's line-comment
  prefix (`//` for all three profiles) are skipped, so blank or comment lines
  between code lines do not break a block. Inline or block comments on a code
  line remain part of that line's text.
- **Window size and matching:** windows are `min_duplication_lines()` = 6
  consecutive normalized lines. A 6-line window key (the six lines joined by
  newlines) is hashed in a single map across all scanned source files of all
  supported languages, so windows match within one file and across files
  (including across languages) without comparing every pair of files line by
  line. Test files and skipped directories are excluded as for other checks.
- **Noise rule (exact):** a 6-line window is skipped as trivial when the six
  lines contain **fewer than 24 ASCII identifier characters** (`A-Z`, `a-z`,
  `0-9`, `_`) in total — an average of fewer than 4 per line. Runs of closing
  braces, punctuation, or short tokens below this average never start a
  finding. Once a non-trivial window matches, the block extends forward for as
  long as all copies of that window match the next normalized line (so trailing
  shared lines such as `}` can be included in the reported length).
- **Collapse, anchor, and format:** each reported block produces one violation
  under principle `DRY` with severity `warning` in the standard format, e.g.
  `path/to/a.blood:12 [warning] DRY: duplicated block of 8 lines also appears at path/to/b.blood:4, path/to/c.blood:9`.
  The anchor is the first occurrence in sorted `(path, line)` order. Candidate
  windows in that file whose 6-line range overlaps an already reported span
  there are suppressed rather than reported per offset. A block repeated 3 or
  more times is one finding listing all extra locations; extra offsets falling
  inside the anchor's own reported span are omitted from the location list.
  Duplication findings affect the exit status exactly like other checks (`1` if
  any finding exists, `0` if clean).
- **Determinism:** `scan_dir` sorts directory entries before recursing and the
  duplication pass sorts source files by path before indexing, so the anchor
  choice, the order of extra locations in the message, and finding order do not
  depend on filesystem walk order.
- **Limits:** matching is exact after line normalization. Renamed variables or
  functions, changed literals, or reordered tokens within a line are not
  detected. Token-aware or syntax-aware matching that tolerates identifier
  renaming would be a later refinement, if ever; v0 deliberately stays a fast
  text heuristic.

## Thresholds decision

Thresholds are settled for v0: **classic Uncle Bob / Clean Code defaults**,
defined as named constants in one place (`thresholds.blood`): 20 function
lines, 300 module code lines, nesting depth 3, 3 parameters, and 6 normalized
lines for a duplicated block; boolean flag arguments are always violations. A
configuration file to override defaults is deferred to **issue #10**. The
codebase is expected to pass its own checks without weakening these thresholds.

Test files are excluded from scans: they hold deliberately bad fixtures or
framework-owned tests, so scanning them would report intentional data as
findings. Blood: `*_tests.blood`. JS/TS: `.test.js`, `.test.jsx`, `.test.ts`,
`.test.tsx`, `.spec.js`, `.spec.jsx`, `.spec.ts`, `.spec.tsx`, and files inside
`__tests__` directories. Generated/vendored directories (`.git`, `node_modules`,
`.blood`) are also skipped.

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
4. Concrete numbers for the remaining planned checks: maximum fan-out /
   imports per module, acceptable comment ratio, TODO age thresholds for
   warning vs error, naming patterns allowed per language profile, and what
   counts as a corresponding unit test or useful documentation (not a name
   restatement).
5. Whether test files should be scanned with looser thresholds instead of being
   excluded entirely (and which checks would apply).
