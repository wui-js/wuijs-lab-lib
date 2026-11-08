# CODING

Coding rules of `wuijs-lab-lib`. The universal specs are copies of `wuijs-specs-lib`, kept with their versioned file
names in `docs/specs/` and `docs/specs/coding/` and never edited here (`specs-0.1.md` §6). A change to a universal spec
goes to `wuijs-specs-lib` first and reaches this library as a new version.

## Scope

The specs apply to:

- `docs/`, `NPM.md`: documentation.
- `src/wui-js/lab/`: classes in development. It is empty today; when a class is added, this file enables `js-0.1.md`,
  `js-components-0.1.md`, `css-0.1.md` and `css-components-0.1.md` for it.

Excluded:

- `legacy/`: archived versions, never edited.
- `docs/specs/specs-0.1.md` and `docs/specs/coding/`: copies of the universal specs, validated in their source library.
- Files ignored by git (`.claude/`, `CLAUDE.md`, `MEMORY.md`, `NOTES.md`, `__pycache__/`), except `NPM.md`.
- Files whose format a tool defines: `package.json`, `.gitignore`, `.npmignore`.
- `imgs/`: logos.

## Specs

| Spec               | Version | Applies to          |
| ------------------ | ------- | ------------------- |
| `specs-0.1.md`     | `0.1`   | every file in scope |
| `coding/md-0.1.md` | `0.1`   | the documentation   |

## Verification

Validation follows `specs-0.1.md` §7: read this file and every enabled spec, run every command of the `Verification`
section of each spec with `{scope}` replaced by the value below, then go through its `Manual review`, and report a table
of spec, rule and status.

| Spec               | `{scope}`                                                                                                             |
| ------------------ | --------------------------------------------------------------------------------------------------------------------- |
| `coding/md-0.1.md` | `docs/README-es.md` `docs/README-en.md` `docs/CHANGELOG-es.md` `docs/CHANGELOG-en.md` `docs/specs/CODING.md` `NPM.md` |

## Transversal rules

`specs-0.1.md` §8 applies to every language: a comment only labels, with one line; it never explains. The rules of this
library that apply to every language:

- A class graduates from this library to its target library with the `wuijs-add-lab-class` workspace skill, which
  removes it from here.
- Documentation is kept in Spanish and English with the same structure and the same line count (`*-es.md` / `*-en.md`).
- `.DS_Store` files are never tracked.

## Explanations

The reasons behind non-obvious decisions (specs-0.1.md §8) live in the class documentation (`docs/classes/<name>/`) and
in the CHANGELOG entry of the change, never in code comments. This library has no codemap.

## Project specs

None.
