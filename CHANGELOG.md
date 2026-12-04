# Changelog

All notable changes to this repository are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning follows [SemVer](https://semver.org/) applied **per skill**: trigger-word fixes bump the patch, discipline changes bump the minor, breaking template changes bump the major.

## [Unreleased]

### Changed

- **`handoff`** activates for explicit cross-session requests. Bare requests to continue follow the active conversation.
- Resume checks current workspace state and authorization for the next action. Recorded approvals are historical context.

### Fixed

- Snapshot names include seconds and use a numbered suffix on collision. Older snapshot paths remain readable.

## [0.1.0] - 2026-11-01

### Added

- **`handoff` skill** — session-to-session handoff discipline: a single `HANDOFF.md` at the project root, overwritten per generation with a snapshot chain under `.handoff/`.
  - Write side: seven steps + an 11-section template (goal & done criteria, four-way status with evidence, key decisions, must-read list, verification commands with observable metrics, environment, red lines, next step).
  - Resume side: verify-before-acting, then act on "Next step" step 1.
  - Multi-generation decay control: overwrite, never append; each generation should be the same length or shorter than the previous one; stable knowledge graduates to `AGENTS.md`.
  - Bilingual trigger surface (English + 中文触发词) in the skill description.
  - Language rule: the handoff document is written in the language the user is currently using.
  - Runtime-agnostic: works with any skill-system runtime (Claude Code, ZCode, Kimi Code, DSH, …) and without one — the file is the interface.

## [0.1.2] - 2026-11-07

### Fixed

- **`handoff` skill** — the `description` frontmatter value is now quoted, making SKILL.md valid YAML for strict parsers. Real failure: the `npx skills` CLI failed to parse the file ("Nested mappings are not allowed in compact mappings") and reported "No skills found"; unquoted `): ` colons inside the description were the cause. Runtimes with lenient parsers (ZCode, DSH) are unaffected — the parsed string is byte-identical, and `npx skills add TheSKY-3/agent-skills` now discovers and installs the skill (verified end-to-end).

### Changed

- README redesigned: centered hero with badges, a "Why" section, a lifecycle diagram (mermaid), a verified quick start, and an excerpt from the worked example.

## [0.1.1] - 2026-11-07

### Changed

- **`handoff` skill** — compatibility release, no behavior change:
  - SKILL.md frontmatter now declares `license: MIT` and `metadata` (author, repository) per the [Agent Skills specification](https://agentskills.io/specification).
  - README: install section notes verified runtimes (ZCode: install + trigger; DSH: install); Known limitations now states that trigger phrases are runtime-dependent, with the universal fallback (`read HANDOFF.md, do step 1 of "Next step"`).

[Unreleased]: https://github.com/TheSKY-3/agent-skills/compare/v0.1.2...main
[0.1.2]: https://github.com/TheSKY-3/agent-skills/releases/tag/v0.1.2
[0.1.1]: https://github.com/TheSKY-3/agent-skills/releases/tag/v0.1.1
[0.1.0]: https://github.com/TheSKY-3/agent-skills/releases/tag/v0.1.0
