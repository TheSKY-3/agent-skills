# HANDOFF · sku-price-audit (for the next window)

> Generation 3 | previous: `.handoff/HANDOFF-2026-10-31-214025.md`
> Use this snapshot to find the task and the relevant sources. Current user instructions and verified workspace state govern what to do next. Sources to check include `docs/column-map.md` and `README.md`.
> Handoff at 2026-10-31 21:40 | workspace D:\work\sku-price-audit | branch feat/refund-flag

## 0. Status in one sentence
Diff engine done and verified on the demo subset; blocked on refund-row matching — duplicate refund ids in the platform export make naive joins over-count flagged rows by ~1.8%.

## 1. Goal and done criteria
**Goal**: audit price discrepancies between the platform export and our ERP dump, output a reviewable CSV (user's words: "把两边价格对不上的行挑出来，标出差异和可能原因")
- [ ] `python -m sku_price_audit run` exits 0 on the demo subset (`data/demo/`)
- [ ] Output CSV columns match `docs/column-map.md` §3; zero missing values in required columns
- [ ] Discrepancy rate on the demo subset within ±0.5pp of the manual audit baseline (14.2%)
- [ ] `--format md` renders a readable report table

## 2. Current status
**Done & verified**: diff engine (`src/matcher/core.py`) — 312/312 unit tests pass (`pytest -q` → `312 passed in 4.1s`); CSV loader handles GBK and UTF-8 (regression test added after generation 2)
**Changed, unverified**: refund-row dedup in `src/matcher/refunds.py` — dedup key changed to (order_id, refund_amount, refund_time_bucket); 27 new tests pass locally but full-subset metrics not rerun
**In progress**: markdown report renderer — stopped at column alignment of the "possible cause" cell (multi-line causes break the table)
**Not started**: wiring `--format md` into the CLI; README quickstart section

## 3. Key decisions
- **Dedup refunds by (order_id, amount, time-bucket), not refund_id** — the platform export re-issues the same refund_id after partial retries; rejected refund_id-only (over-counts, the generation-2 bug) and full-row hash (splits legitimate partial refunds).
- **Pandas is the only dependency** — rejected polars: the team knows pandas and the audit runs offline nightly, speed is not the constraint.
- **Time bucket = 10 minutes** — matches the platform retry window per `docs/platform-export-notes.md`.

## 4. Must-read list
| Path | Why read it | What to look at |
|---|---|---|
| `docs/column-map.md` | Sole authority for column names & units across the two sources | §3 mapping table; "amount" is in fen, not yuan |
| `docs/platform-export-notes.md` | Documents export quirks (retry-duplicated refund rows) | retry window; encoding gotchas |
| `src/matcher/refunds.py` | The unverified change lives here | dedup key + `dedupe_refunds()` |
| `.handoff/HANDOFF-2026-10-31-214025.md` | Generation 2: why the loader grew an encoding branch | only if loader behavior surprises you |

## 5. How to verify
```bash
pytest -q
python -m sku_price_audit run --subset demo --out out/demo.csv
python -m sku_price_audit check --out out/demo.csv --baseline data/demo/manual_audit.csv
```
Expected: `312 passed` (or more); `run` exits 0 and writes 18,204 rows; `check` prints `discrepancy_rate=14.2%±0.5, required_cols_missing=0`
Metrics: failed count = 0; row count = 18,204 (fixed subset, exact); discrepancy rate within [13.7%, 14.7%]

## 6. Environment & uncommitted state
- Workspace D:\work\sku-price-audit, branch `feat/refund-flag`, uncommitted: `src/matcher/refunds.py`, `tests/test_refunds.py` (do not push until the §5 metrics are rerun)
- Background jobs: none (nightly sync job `sync-4471` finished 10-30 23:58, output at `data/exports/20261030/`)
- Temporary authorizations recorded at handoff: none

## 7. Red lines (violating any = incident)
1. Never write back to `data/exports/**` — it is the platform system of record; this tool reads only.
2. Don't "fix" prices in the ERP dump even when a discrepancy looks obvious — this tool only flags rows for human review.

## 8. Known pitfalls
- Platform export is GBK with a BOM — pandas needs `encoding='gbk'` and the loader strips the BOM manually; a bare `read_csv` produces mojibake in column names.
- The ERP dump mixes date formats inside one column (ISO and `YYYY/MM/DD`); `parse_dates` silently nullifies ~2% of dates — use the custom parser in `src/loader/dates.py`.

## 9. Next step (the single action)
Rerun full-subset metrics for the refund-dedup change: `python -m sku_price_audit run --subset full --out out/full.csv`, then `python -m sku_price_audit check --out out/full.csv --baseline data/demo/manual_audit.csv` (dedup implementation at `src/matcher/refunds.py:47`)
Done when: discrepancy rate in [13.7%, 14.7%] and refund-flagged rows ≤ 1.9% of total rows.

## 10. Then, in order
1. Commit the two uncommitted files if current authorization covers the commit.
2. Finish the md renderer column alignment (`src/report/md.py:31`)
3. Wire `--format md` into the CLI
4. README quickstart + first public release of this repo

## 11. Retrieval fingerprints (optional)
`sku-price-audit`, `dedupe_refunds`, `discrepancy_rate=14.2`
