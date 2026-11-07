# Changelog

All notable changes to this repository are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning follows [SemVer](https://semver.org/) applied **per skill**: trigger-word fixes bump the patch, discipline changes bump the minor, breaking template changes bump the major.

## [0.1.0] - 2026-11-01

### Added

- **`handoff` skill** — session-to-session handoff discipline: a single `HANDOFF.md` at the project root, overwritten per generation with a snapshot chain under `.handoff/`.
  - Write side: seven steps + an 11-section template (goal & done criteria, four-way status with evidence, key decisions, must-read list, verification commands with observable metrics, environment, red lines, next step).
  - Resume side: verify-before-acting, then act on "Next step" step 1.
  - Multi-generation decay control: overwrite, never append; each generation should be the same length or shorter than the previous one; stable knowledge graduates to `AGENTS.md`.
  - Bilingual trigger surface (English + 中文触发词) in the skill description.
  - Language rule: the handoff document is written in the language the user is currently using.
  - Runtime-agnostic: works with any skill-system runtime (Claude Code, ZCode, Kimi Code, DSH, …) and without one — the file is the interface.

## [0.1.1] - 2026-11-07

### Changed

- **`handoff` skill** — compatibility release, no behavior change:
  - SKILL.md frontmatter now declares `license: MIT` and `metadata` (author, repository) per the [Agent Skills specification](https://agentskills.io/specification).
  - README: install section notes verified runtimes (ZCode: install + trigger; DSH: install); Known limitations now states that trigger phrases are runtime-dependent, with the universal fallback (`read HANDOFF.md, do step 1 of "Next step"`).

[0.1.1]: https://github.com/TheSKY-3/agent-skills/releases/tag/v0.1.1
[0.1.0]: https://github.com/TheSKY-3/agent-skills/releases/tag/v0.1.0
