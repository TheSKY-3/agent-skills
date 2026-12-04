<div align="center">

# agent-skills

**Battle-tested skills for AI coding agents. Disciplines, not prompt dumps.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Format: Agent Skills](https://img.shields.io/badge/format-agentskills.io-8A2BE2)](https://agentskills.io)
[![skill: handoff](https://img.shields.io/badge/skill-handoff%20v0.1.2-2ea44f)](CHANGELOG.md)

*One file. Any agent. The next window picks up exactly where the last one stopped.*

可复用的 AI Agent 技能合集——从真实使用中打磨出来的工作纪律，而非一次性提示词。

</div>

## Why

AI coding sessions end badly. The context compacts, the window closes, and tomorrow's fresh session knows nothing. "Continue" means nothing to an agent that wasn't there.

Most fixes **dump state**: git metadata, prompt logs, task lists. A dump is not a handoff — the successor still doesn't know what "done" means, what was verified versus merely written, or which of four open threads to pull first.

`handoff` is a **discipline**, not a dump. Its whole quality bar is one testable question:

> **Does `HANDOFF.md` give the next session enough information to identify and verify the next step, carry it out when authorized, and know when it is done?**

## How it works, in 60 seconds

```mermaid
flowchart LR
    A["Window N<br/>working session"] -->|"say: write a handoff · 交接一下"| B["HANDOFF.md<br/>one file at the project root<br/>.handoff/ keeps past generations"]
    B -->|"say: resume from the handoff · 按交接继续"| C["Window N+1<br/>fresh session<br/>verify → announce → continue"]
    C -.->|"next handoff overwrites in place<br/>generation N+1 ≤ N"| B
```

**Write side** — say `write a handoff`, `save progress for the next window`, or `交接一下`:

the agent drafts `HANDOFF.md` for the project root. It includes

- goal + a *verifiable* done checklist
- four-way status (done & verified / changed but unverified / in progress / not started) — `written` ≠ `done`
- key decisions, with the alternatives they beat
- a must-read list with real `file:line` references (never invented)
- verification commands with expected output and observable metrics
- environment: branch, uncommitted files, background jobs, temporary authorizations
- the single next step, with a completion flag

Before replacing `HANDOFF.md`, the agent saves the previous version to a unique path under `.handoff/`. After the write succeeds, it replies with one line.

```
Handoff complete: read /path/to/project/HANDOFF.md, follow "Next step".
```

**Resume side** — open a new window and say `resume from the handoff` or `按交接继续`:

the agent reads the file and verifies the workspace, branch, and pending work. It follows current user instructions and uses any recorded approvals as history. A bare `continue` or `接着做` follows the current conversation when the task is clear.

**No skill system? It still works.** The file is the interface: `read HANDOFF.md, follow Next step` is a plain instruction any agent can execute.

## Install

One command with the standard installer (verified against this repo):

```bash
npx skills add TheSKY-3/agent-skills
```

Or copy the `handoff/` folder into your runtime's skills directory:

| Runtime | Personal | Project-level |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| ZCode | `~/.zcode/skills/` | `.zcode/skills/` |
| Kimi Code | `~/.kimi-code/skills/` | `.kimi-code/skills/` |
| DSH | `~/.dsh/skills/` | `.dsh/skills/` |
| Shared across runtimes | `~/.agents/skills/` | `.agents/skills/` |

Then say a trigger phrase (full list in the [skill](skills/handoff/SKILL.md), English + 中文), or `/handoff` on runtimes with slash commands.

**Verified so far:** installed and trigger-tested on ZCode; installed on DSH (same directory layout); `npx skills add` discovers and installs from this repo. Trigger behavior is runtime-dependent — see [Known limitations](#known-limitations).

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

The flavor, in ten lines:

```markdown
> Generation 3 | previous: `.handoff/HANDOFF-2026-10-31-214025.md`
> Handoff at 2026-10-31 21:40 | workspace D:\work\sku-price-audit | branch feat/refund-flag

## 0. Status in one sentence
Diff engine done and verified on the demo subset; blocked on refund-row matching —
duplicate refund ids in the platform export make naive joins over-count flagged rows by ~1.8%.

## 3. Key decisions
- **Dedup refunds by (order_id, amount, time-bucket), not refund_id** — the platform export
  re-issues the same refund_id after partial retries; rejected refund_id-only (over-counts,
  the generation-2 bug).
```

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
- Trigger phrases are runtime-dependent: what fires in one agent may not fire in another. The universal fallback works everywhere — paste `read HANDOFF.md, follow "Next step"` into any agent.

## License

[MIT](LICENSE)
