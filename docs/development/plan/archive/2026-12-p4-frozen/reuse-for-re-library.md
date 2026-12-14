# Reuse list for the RE risk library

Written on 2026-12-14 at the freeze (ADR-014). The RE risk library is built as a standalone repository (RE library DR-29, DR-30), not instantiated from the template. It may copy template files, from the frozen tree at `v0.9.0` (`b1c4462`) or later on `main`. This list says which files are worth copying, what each needs, and the licence terms that come with them. It is a starting point, not a decision: the RE library records what it takes in its own decision record.

Paths are from the repository root. Line counts are at the freeze. "Needs" lists the other `okfprofile` modules a file imports, then third-party packages.

## Licence terms

- The template is Apache 2.0 (`LICENSE`, `NOTICE`). Files carry no per-file licence header, so the attribution is the notice.
- A library that copies files keeps the Apache 2.0 licence text for them (as `LICENSE-template` when its own code licence is different) and adds a `NOTICE` entry naming the template, its copyright line and the copied paths. Changed files should say they were changed (Apache 2.0 §4 b).
- `scripts/vendor/okf/validate.py` is Google's, under Apache 2.0: copy it with `LICENSE.md` and `VENDORED.md` unchanged, and keep the third-party line from the template's `NOTICE`.

## Candidates

| What | Files (lines) | Needs | Notes |
| --- | --- | --- | --- |
| OKF v0.3 validator | `scripts/vendor/okf/validate.py` (605), `LICENSE.md`, `VENDORED.md` | PyYAML | Standalone. Pinned at `527e81a`; `VENDORED.md` holds its SHA-256 |
| Mapping of the validator's codes | `scripts/okfprofile/checks/conformance.py` (231) | `document`, `indexes`, `report` | Maps every validator code to an `OKF1xx` finding; the frontmatter-first and offset-datetime rules (`OKF120`) live here |
| Finding codes and output | `codes.py` (159), `report.py` (126) | none; `codes` | The stable-code registry and JSON, annotation and summary output. Copy with `docs/guide/finding-codes.md` |
| Concept reader | `document.py` (545) | `report`; ruamel.yaml, markdown-it-py, mdit-py-plugins | YAML 1.2 frontmatter as strings, headings, sections, list items with lines, links, footnotes. The base of everything below |
| Profile loader | `config.py` (567) | `document`; jsonschema, ruamel.yaml | Reads `profile.yaml` against its meta-schema. Nearly every check depends on it; take it with `profile/schemas/` or replace it with the RE library's own settings |
| Vocabularies | `vocab.py` (128) | `config`, `document`, `report` | Reads `knowledge/vocab/` concepts |
| Body, tag and link checks | `checks/body.py` (199), `checks/tags.py` (117), `checks/links.py` (188) | `config`, `document`, `report`; `revision`, `bundle`, `vocab` | Checks 3 and 4: declared sections and formats, vocabulary membership and path rules, relative links and anchors |
| uid registry | `registry.py` (260), `checks/identifiers.py` (152) | `document`; `config`, `report`; jsonschema, ruamel.yaml | Check 6; `renumber.py` and `rename_type.py` build on it |
| New concept | `scaffold.py` (254) | `bundle`, `config`, `document`, `registry` | Behind `new_concept.py --set` |
| Index generation | `indexes.py` (267) | `config`, `document`, `history`, `revision` | Status and trust tier on each line; ADR-010 folder headers |
| Revision lines and tiers | `revision.py` (203), `history.py` (32) | none; `config`, `document`, `revision` | The I-08 line grammar and the tier derivation, without any platform code |
| Revision writer | `revision_writer.py` (476), `platforms/` | `bundle`, `codeowners`, `config`, `document`, `gitutil`, `history`, `indexes`, `report`, `revision` | Catch-up writing for `github` and `git-local`; heavy, take only with the modules above |
| Reproducible archive | `archive.py` (294) | `bundle`, `config`, `document`, `gitutil`, `history`, `revision` | Sorted, fixed-time tar with a tar digest (ADR-004) |
| Staleness report | `stale.py` (204) | `config`, `document`, `history`, `report` | W-06 |
| Scanner | `scanner.py` (214), `profile/scan.yaml` (28), `profile/schemas/scan.schema.json` | `document`; jsonschema | Confidentiality markers and secret patterns; rules are data |
| Standalone helpers | `codeowners.py` (112), `gitutil.py` (174), `licences.py` (321), `site.py` (401) | none (`site`: ruamel.yaml) | CODEOWNERS last-match-wins; git calls; dependency-licence allowlist; one-`mkdocs.yml` site helpers |
| Section format | `profile/formats/check.md` | data | The Pass, Flag and Automatable children the RE Checks format came from |
| Skills | `.agents/skills/use-bundle/`, `.agents/skills/author-concept/` | `scripts/` for `author-concept` | Provider-neutral (ADR-002); `check_skills.py` checks them |
| CI and tasks | `.github/workflows/`, `[tool.poe.tasks]` in `pyproject.toml`, `.pre-commit-config.yaml` | the scripts they call | Actions pinned by SHA; jobs call only `uv run poe <task>` (AD-20) |

Thin command-line scripts in `scripts/*.py` are six lines each and are copied with the modules they call.

## Tests

The tests for these modules are in `tests/template/`, with fixtures in `tests/template/fixtures/`. Copying a module's test file with it keeps the coverage that the template measured (97.99 % of `okfprofile` at the freeze).

## Known limits to carry over

The template's open known gaps (`docs/development/testing/known-gaps.md`) apply to copied code as well, notably G23 (primary-type rename), G35 (second approver not run live), G42 (folder-index headers are not OKF v0.3 conformant), G45 (no acceptance run) and G47 (`filelock` advisory in the dev lock).
