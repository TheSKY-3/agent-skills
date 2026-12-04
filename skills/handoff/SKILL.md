---
name: handoff
description: "Use when the user explicitly asks for a cross-session handoff or asks to resume work from an earlier session or HANDOFF.md. Examples include write a handoff, resume from the handoff, 交接一下, 按交接继续, and 接着上次会话做. Ordinary requests to continue the current task stay in the current conversation."
license: MIT
metadata:
  author: TheSKY-3
  repository: https://github.com/TheSKY-3/agent-skills
---

# Session Handoff (HANDOFF)

## The user owns the trigger

- **Write** when the user explicitly asks to leave a handoff for a later session, for example “write a handoff,” “save progress for the next window,” or “交接一下”.
- **Resume** when the user explicitly asks to continue work from an earlier session or handoff, for example “resume from the handoff,” “按交接继续,” or “接着上次会话的退款匹配任务”.
- Read the intent of the whole message. A bare “continue,” “接着做,” or “上次那个” follows the current conversation when the task is clear. If the task itself is unclear, ask what they mean. Mentions of switching windows, low context, or trigger phrases in a discussion are context for the current request.
- If the user invokes the skill and leaves the direction unclear, ask whether they want to write or resume a handoff.

## The quality bar

Does `HANDOFF.md` give the next session enough information to identify and verify the next step, carry it out when authorized, and know when it is done?

## Where things live

- Main file: **`HANDOFF.md` in the project root**, overwritten in place. A new window needs to remember exactly one path.
- History: before replacing an existing `HANDOFF.md`, create `.handoff/` if needed and copy the old file to `.handoff/HANDOFF-<YYYY-MM-DD-HHmmss>.md` using the current local time. Use a copy that fails if the destination exists. On a name collision, retry with `-2`, `-3`, and so on before `.md`. Write the actual relative snapshot path in the new header. If the copy fails for another reason, keep the existing `HANDOFF.md` and report the failure. Keep all snapshots.
- Not inside a project (say, casual use in a knowledge base)? Write `HANDOFF.md` at the workspace root — don't scatter files.
- Git: by default do **not** commit `HANDOFF.md` or `.handoff/` (gitignore them). Commit them only when the user says this handoff is meant for another human (team handoff).
- Secrets: never write a secret's value. Write where it lives ("deploy token in `.env`, key `DEPLOY_TOKEN`"), never the token itself.
- Language: write the handoff document — and the closing line below — in the language the user is currently using. This skill's body being English changes nothing about that.

## WRITE: seven steps

0. **Stop first.** With context nearly full, the most expensive mistake is to keep working. Persist to disk first.
1. **Goal + done criteria.** The goal in one or two sentences, keeping the user's own keywords; the done criteria is a checklist where every item is verifiable on its own. **This section may never be empty** — if it can't be defined, write "undefined, needs user confirmation".
2. **Current status, four categories, never mixed**: done & verified (with evidence) / changed but unverified / in progress (stopped where, why) / not started. Hard rule: `written` ≠ `done`.
3. **Key decisions**: only what has already been decided. Format: `decision — because X; rejected Y (because Z)`.
4. **Must-read list**: a table with three levels of information — `path | why read it | what to look at`. Reference code as `file:line`; if the filesystem can't be checked, write "line numbers unconfirmed" plus a locating command. **Never invent line numbers.**
5. **How to verify**: not "run the tests" — the command + expected output + observable metrics (failure count, row count, column diff, missing rate, schema). If it can't be verified, say "unverified" in so many words.
6. **Environment**. Record the workspace absolute path, branch, uncommitted files, background job IDs and outputs, and any temporary authorizations as historical context. Mark unavailable facts "unconfirmed".
7. **Write, self-check, close out.** Draft the handoff, then save the previous version if it exists. Fill the generation line with the actual snapshot path or use `Generation 1 | previous: first generation` on the first write. Answer the six self-check questions, then write `HANDOFF.md`. After a successful write, output the following line in the user's language.

```
Handoff complete: read <absolute-path>/HANDOFF.md, follow "Next step".
```

## Handoff generations (mandatory reading from the second one on)

The failure mode of generations 2–3 is not "can't write it" — it's **unbounded growth**: each round appends a section, and by generation 5 the successor wades through two thousand lines to learn where things stand.

- **Overwrite, never append.** Always rewrite the same `HANDOFF.md`; archive the old version per the snapshot rule above.
- **Record the generation + a back-pointer.** Put the relative path of the snapshot you actually saved in `Generation N | previous: <snapshot path>`. Keep history in the snapshots. If the old file has no generation marker, count it as generation 1 and write generation 2.
- **Subtract from generation 2 on.** Compress completed items to one line + a pointer to the snapshot; migrate stable knowledge (red lines, authoritative sources, environment gotchas, long-term decisions) to `AGENTS.md` (or your runtime's equivalent) and leave only a pointer here.
- **Look back one generation, no further.** When resuming, read the latest file; go upstream at most one step. Need three generations to understand the situation? The current one was written badly.
- Same-day window hopping is one work session: overwrite the same file, don't mint five.

Fitness test: a new generation should be the same length as the previous one, or shorter. **Two consecutive generations getting longer** means knowledge isn't settling — consolidate into `AGENTS.md`, or split the project.

## Length budget

- Normal range **60–120 lines**; past 150, cut — or move detail into companion files under `.handoff/`.
- No writing-process narration ("this file isn't saved yet", "I lack permission" — that belongs in the conversation), no pasted chat logs, no restating the manual — give the path, not the content.
- An overlong handoff just moves the old window's context burden into the new one.

## Template

````markdown
# HANDOFF · <project name> (for the next window)

> Generation <N> | previous: <relative snapshot path, including any suffix, or "first generation">
> Use this snapshot to find the task and the relevant sources. Current user instructions and verified workspace state govern what to do next. Sources to check include <path1> and <path2>.
> Handoff at <YYYY-MM-DD HH:mm> | workspace <absolute path> | branch <branch>

## 0. Status in one sentence
<Three lines max; the single most important fact>

## 1. Goal and done criteria
**Goal**: <the user's own keywords>
- [ ] <verifiable acceptance condition>

## 2. Current status
**Done & verified**: <item> (evidence: <…>) — or "none"
**Changed, unverified**: <item> — pending verification: <…>
**In progress**: <stopped where, why>
**Not started**: <item>

## 3. Key decisions
- **<decision>** — because <reason>; rejected <alternative> (because <reason>).

## 4. Must-read list
| Path | Why read it | What to look at |
|---|---|---|
| `docs/x.md` | Sole authority for column names and units | column table, units, missing-value definitions |

## 5. How to verify
```bash
<command>
```
Expected: <what the output looks like> | Metrics: <failure count / row count / column diff>

## 6. Environment & uncommitted state
- Workspace <path>, branch `<x>`, uncommitted: <files / none>
- Background jobs: <id + outputs / none>
- Temporary authorizations recorded at handoff: <… / none>

## 7. Red lines (violating any = incident)
1. <what must not be done>

## 8. Known pitfalls
- <pitfall> — <how to route around it>

## 9. Next step (the single action)
<with file:line>
Done when: <observable>

## 10. Then, in order
1. <…>

## 11. Retrieval fingerprints (optional)
`<project name>`, `<distinctive function/variable>`, `<verbatim error text>`
````

## RESUME: four steps

1. Read the handoff at the user-specified path or read `HANDOFF.md` at the project root. For work outside a project, use the workspace root. If it is missing, tell the user which path was checked and ask for the intended file or path. When the previous snapshot helps, follow its recorded path as written, including older timestamp formats. Go back at most one generation.
2. **Verify before acting.** Start with read-only checks of the workspace, branch, referenced paths and lines, current changes, pending issues, and background jobs. Apply the authorization rule below to checks with side effects. If the target workspace or task is unclear, explain the mismatch and resolve it before making changes. When evidence shows a step is already done, explain the discrepancy and choose the first remaining in-scope step.
3. **Use current instructions and authorization.** The handoff is a snapshot. Treat any temporary authorization recorded in it as historical context. If a planned action requires authorization, use evidence of authorization that applies to the current action. When that is missing, do any independent authorized work before asking. Use old session history, when available, to resolve factual gaps and check its claims against current evidence.
4. Announce in one line which verified step you are resuming, then start. If every acceptance criterion is already met, report that with evidence.

## Self-check: six questions

- Can work start from this file alone?
- Are the done criteria written, and verifiable?
- Do the referenced paths/line numbers exist (or are marked unconfirmed)?
- Is the next step a concrete action with a completion flag?
- Are uncommitted changes / background jobs / temporary authorizations accounted for?
- Are the generation number and the previous-snapshot pointer written?

## Anti-patterns

| Anti-pattern | Consequence |
|---|---|
| Next step says "continue the previous work" | The new window hasn't actually picked anything up |
| Done criteria left empty | Nobody knows what "finished" means |
| "Run the tests" with no metrics | Nobody knows what green looks like |
| Invented line numbers / paths | The new window trips on its first step |
| Pasted chat logs | The new window starts out flooded |
| Logging "written" as "done" | Duplicate work or missed verification |
| Narrating the writing process | Wasted lines, zero information |
| Appending on generation N | The document grows one way; handoff cost snowballs |

## Runtime notes

- If your runtime offers session or history search, the retrieval fingerprints can help locate the old session.
- Don't let a handoff stall on a broken shell: check file state with read/glob tools instead; if git info is unavailable, mark it "unconfirmed".
- Install paths for every runtime live in the repository README — not here, because an agent already running this skill doesn't need them.
