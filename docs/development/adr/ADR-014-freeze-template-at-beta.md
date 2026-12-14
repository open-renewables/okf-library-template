# ADR-014: Freeze template development at beta

**Status:** Accepted (owner, 2026-12-14). **Cause:** RE risk library decision DR-31, with RE DR-29 and DR-30. **Amends:** the template v1.0.0 gate (SRS "Next steps", SDD §14), which is not pursued while this decision stands. **Plan:** P4, stopped at step 5 and archived in `../plan/archive/2026-12-p4-frozen/`.

ADR-014 was reserved in the P4 plan for the site-generator default (PR 6, step 13a, PP-10). That step will not happen, so this decision takes the number. The site-generator default stays as ADR-011 left it: `mkdocs`, revisited if development resumes.

## Context

The template was built to be piloted and released as stable `v1.0.0` before any library was built from it (DDR QA-30). P0 to P3 are complete. In P4 the owner merged the folder-scope header (#49), the authoring aids (#50), test readiness (#51), the user guide (#55) and the OKF v0.3 move (#54), and published the release candidate `v0.9.0` on 2026-12-14 (on `b1c4462`, by `release.yml`, as a pre-release).

The rest of P4 is a pilot library of about 20 concepts, a timed library build (FR6.1, V-06), a pilot on the platform, a traced agent run (FR7.2), the Master Test Plan run, verification closure, hardening and `v1.0.0`. It serves a template that, at present, has one intended user: the RE risk library. The owner decided in RE DR-29 and DR-30 to build the RE library as a standalone repository, not as an instance of the template, and in RE DR-31 to stop template development at beta.

## Decision

1. **Freeze.** Template development stops at beta. `v0.9.0` is the last release. No further P4 step is run, and `v1.0.0` is not tagged.
2. **What stays.** Nothing is removed. The tooling, CI, skills, site build, user guide and development documents stay as they are at the freeze, and `poe check` and `poe test` pass on the frozen tree. The repository stays public and marked as a template, so a library can still be instantiated from `v0.9.0`, as a beta.
3. **Reuse.** The RE library may copy template scripts and files under Apache 2.0, keeping their notices and adding a `NOTICE` entry. `../plan/archive/2026-12-p4-frozen/reuse-for-re-library.md` lists the candidates and their dependencies.
4. **Record.** The P4 plan is closed as stopped and archived; each step is recorded as done, partial or not started. The v1.0.0 gate items that were not met are known gaps G43 to G47.
5. **Revisit.** The freeze is revisited when the RE library reaches its MVP **and** a second domain asks for a library. Resuming starts from a new plan built on `v0.9.0` and the archived P4 plan.

## Consequences

- The SRS stays `accepted`, not `Done`. Its FR6.1, FR7.2 and parts of FR3.5, FR5.3 and FR8.2 have no acceptance result. The SRS still names OKF v0.2 in places, because the owner's wording for PP-16 was not applied before the freeze. SDD §14 and §15 are not brought up to date beyond a dated note.
- `v0.9.0` is a pre-release and its assets are not immutable (immutable releases were to be turned on before `v1.0.0`, OD-15). It is not for citing as stable.
- The lock is frozen with a known advisory: `filelock` 4.2.5 (G47).
- Scheduled workflows, Dependabot version updates and the revision App are the owner's to switch off or keep; the freeze pull request changes no workflow or setting.
- A later release on the frozen line (for example a security fix) is still possible. It needs the owner's instruction and follows `GOVERNANCE.md`.
