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

[0.1.0]: https://github.com/TheSKY-3/agent-skills/releases/tag/v0.1.0
