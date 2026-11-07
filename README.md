# agent-skills

> Battle-tested skills for AI coding agents. Disciplines, not prompt dumps.

可复用的 AI Agent 技能合集——从真实使用中打磨出来的工作纪律，而非一次性提示词。

## Skills

| Skill | What it does |
|---|---|
| **[handoff](skills/handoff/SKILL.md)** | Session-to-session handoff: persist a work session into one `HANDOFF.md`, resume it in any new window, any agent — without context loss, and without the document growing out of control. |

## The problem

AI coding sessions end badly. The context compacts, the window closes, and tomorrow's fresh session knows nothing. "Continue" means nothing to an agent that wasn't there.

Most fixes **dump state**: git metadata, prompt logs, task lists. A dump is not a handoff — the successor still doesn't know what "done" means, what was verified versus merely written, or which of four open threads to pull first.

`handoff` is a **discipline**, not a dump.

## How it works, in 60 seconds

**Write side** — say `handoff`, `save progress`, `context is running out`:

the agent stops and writes **one file** — `HANDOFF.md` at the project root — containing:

- goal + a *verifiable* done checklist
- four-way status (done & verified / changed but unverified / in progress / not started) — `written` ≠ `done`
- key decisions, with the alternatives they beat
- a must-read list with real `file:line` references (never invented)
- verification commands with expected output and observable metrics
- environment: branch, uncommitted files, background jobs, temporary authorizations
- the single next step, with a completion flag

then snapshots the previous version to `.handoff/` and answers with exactly one line:

```
Handoff complete: read /path/to/project/HANDOFF.md, do step 1 of "Next step".
```

**Resume side** — open a new window, say `pick up where we left off`, or just paste that line:

the agent reads the file, **verifies claims against reality before acting** (line numbers exist? same workspace? background jobs alive?), announces the exact action, and starts.

**No skill system? It still works.** The file is the interface: `read HANDOFF.md, do step 1 of Next step` is a plain instruction any agent can execute.

## Install

Copy the `handoff/` folder into your runtime's skills directory:

| Runtime | Personal | Project-level |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| ZCode | `~/.zcode/skills/` | `.zcode/skills/` |
| Kimi Code | `~/.kimi-code/skills/` | `.kimi-code/skills/` |
| DSH | `~/.dsh/skills/` | `.dsh/skills/` |
| Shared across runtimes | `~/.agents/skills/` | `.agents/skills/` |

**No skill system?** Nothing to install — the file is the interface; see [How it works](#how-it-works-in-60-seconds).

Then say a trigger phrase (full list in the [skill](skills/handoff/SKILL.md), English + 中文), or `/handoff` on runtimes with slash commands.

**Verified so far:** installed and trigger-tested on ZCode; installed on DSH (same directory layout). Trigger behavior is runtime-dependent — see [Known limitations](#known-limitations).

## What makes it different

Compared with state-dump / transcript-dump handoff tools:

| | State dumps | handoff |
|---|---|---|
| Quality bar | "save everything" | one testable question: *can someone reading only this file do the next step right?* |
| Status | free text | four categories; evidence required for "done & verified" |
| Verification | "run the tests" | command + expected output + observable metrics |
| Across generations | appends forever, cost snowballs | overwrite + snapshot chain; generation *N* must not outgrow *N−1*; stable knowledge graduates to `AGENTS.md` |
| Known failure modes | undocumented | an explicit anti-pattern table |

## See a real one

[examples/handoff-example.md](examples/handoff-example.md) — a filled generation-3 handoff for a fictional price-audit project, showing every section of the template in action.

## How this skill evolves

Skills are living documents — every change traces to a real failure:

1. Something misbehaves → open a [skill failure report](.github/ISSUE_TEMPLATE/skill-failure-report.md): no trigger / broken discipline / bad output.
2. A rule changes **only** with a linked failure case. No speculative rules.
3. New rules **replace or compress** old ones — they never just stack.
4. Changes land in the [CHANGELOG](CHANGELOG.md) with per-skill SemVer: trigger fixes = patch, discipline changes = minor, breaking template changes = major.

Roadmap: a trigger regression set — phrases that must (and must not) trigger, run on every description change.

The skill also monitors itself: handoff documents growing across consecutive generations is itself a logged failure signal.

## Known limitations

- Single-writer assumption: two parallel windows on one project will overwrite each other's `HANDOFF.md`.
- The handoff document stays uncommitted by default (gitignore it). Committing it — for a team or human handoff — is opt-in.
- Trigger phrases are runtime-dependent: what fires in one agent may not fire in another. The universal fallback works everywhere — paste `read HANDOFF.md, do step 1 of "Next step"` into any agent.

## License

[MIT](LICENSE)
