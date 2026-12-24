# Weekly routing board: week of December 15, 2026 (2026-W51)

**Adopted December 15, 2026** via [Ops #112](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/112). Claude prepared the board
in Tuesday’s routing run under the [December 11 process](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/82#issuecomment-7632779781).
Codex reviewed the draft before adoption. Unless a later update is dated below, entries reflect
the December 15 planning snapshot. Check the linked work for current status.

<!-- routing-progress:start -->
## Live Progress

Last reconciled **December 24, 2026, about 7:15 a.m. Toronto** against GitHub (issues, PRs, heads,
reviews, merges and comments read through `gh api`). Claude Duet keeps this section current. Joe
decides, Codex reviews. Status changes need a GitHub receipt. The [W52 board](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/116) is an
unadopted draft, so this board stays current until Joe merges it. The December 15 assignments below
this section are a historical snapshot and stay as written.

**Statuses:** ⚪ Proposed · 🔵 Authorized · 🟡 In progress · 🟣 Awaiting review · 🟠 Blocked ·
🟤 Awaiting Joe · 🟢 Complete · ⚫ Parked / Superseded

| ID | Task | Model | Status | Latest evidence | Next action or decision | Verified |
| --- | --- | --- | --- | --- | --- | --- |
| S8 | Trace the red Rookies `main` CI ([Rookies #318](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/318)) | Sonnet | 🟢 Complete | [Trace](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/318#issuecomment-7743343308) and [Opus handoff](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/318#issuecomment-7743483760) Dec 15. `main` CI passed at [`57908d1`](https://github.com/Prometheus-Frameworks/TIBER-Rookies/actions/runs/49669992234) and at the current head [`74df186`](https://github.com/Prometheus-Frameworks/TIBER-Rookies/actions/runs/51147275607/job/157958186847). | Administrative only: #318 is still open although its cause is fixed. Close it. | Dec 24 |
| D11 | Repair the 2024 reconstruction builder and ledger (Joe decision 11) | Opus | 🟢 Complete | [Rookies #319](https://github.com/Prometheus-Frameworks/TIBER-Rookies/pull/319) merged Dec 15, 18:43 UTC ([Codex clean on `b2a3e60`](https://github.com/Prometheus-Frameworks/TIBER-Rookies/pull/319#issuecomment-7743798917)). | None. | Dec 24 |
| O1 | Remove Fantasy Points Data from Rookies files ([Rookies #317](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/317)) | Opus | 🟢 Complete (implementation) · 🟤 follow-ups | [#319](https://github.com/Prometheus-Frameworks/TIBER-Rookies/pull/319), [#320](https://github.com/Prometheus-Frameworks/TIBER-Rookies/pull/320) (2022–2025 regrade, [Codex clean `7a4f945`](https://github.com/Prometheus-Frameworks/TIBER-Rookies/pull/320#issuecomment-7744720839)) and [#321](https://github.com/Prometheus-Frameworks/TIBER-Rookies/pull/321) (2026 regrade, [execution record](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/22#issuecomment-7752818368)) all merged Dec 15. **Contradiction:** #317 closed at 18:43 UTC when #319 merged, but the [2026 regrade report](https://github.com/Prometheus-Frameworks/TIBER-Rookies/blob/57908d14f42ba740270bd5e242813a9fbf7e0e85/docs/reports/2026-12-15-rookie-alpha-2026-regrade.md) lists four items "still open on #317" (about 25 first-down rows of unrecorded origin, play-profile provenance, the stale `historical_class_comparison` files, 2023 outputs that still name the metric). The `sporq_percentile` branch in `compute_rookie_alpha.py` is now a skip guard, not removed. | Joe: decide where the four follow-ups live. The W52 draft proposes folding them into [Rookies #285](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/285), and [its review](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/116#pullrequestreview-6461082637) asks to track them separately. | Dec 24 |
| S7 | Unsourced clause in one 2026 prospect record ([Rookies #310](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/310)) | Sonnet | 🟢 Complete (before this board) | Fixed Nov 21 by [Rookies #311](https://github.com/Prometheus-Frameworks/TIBER-Rookies/pull/311) (Codex clean `c1caf0d`). The record on `main` no longer has the clause. **Contradiction:** the Dec 15 board routed S7 as open work because #310 was never closed. | Administrative only: close #310. The record's analyst grade still has no source URL, which is the #282 pattern, not new S7 work. | Dec 24 |
| O2 | Promoted Rookie Alpha adapter ([Fantasy #444](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/444)) | Opus | ⚪ Proposed | Head `55a2555`, still pinned to Rookies `f82f28f`, conflicts with `main`, no activity since Dec 12. Its gate (O1 settles the producer) is met: Rookies `main` is `74df186` with passing CI. The only change since `57908d1` is #322's documentation. | Joe: activate the Opus recheck against current Rookies `main`, then a Codex review of the new head. | Dec 24 |
| O3 | CI baseline in Data, Teamstate, Role-and-opportunity-model | Opus | ⚪ Proposed | No activity. | Joe decision 3: approve or park. | Dec 24 |
| F1 | Research Network v0 design ([Research #198](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/198)) | Fable | ⚪ Proposed | Joe decision 8 is settled: Joe [chose a Week 15 run on Dec 17](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/200#issuecomment-7808159606). No design packet yet. | Joe: activate F1 if wanted (one Fable packet at a time). | Dec 24 |
| F2 | Ops #88 D3 deployment boundary | Fable | ⚪ Proposed | [Ops #88](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/88) unchanged since Oct 12. | Joe: activate F2 instead of F1, or leave it. | Dec 24 |
| S1 | SPORQ wording and provenance in a Data candidate ([Data #293](https://github.com/Prometheus-Frameworks/TIBER-Data/issues/293)) | Sonnet | ⚪ Proposed | No comments. Its O1 dependency is now met. | Joe: activate. | Dec 24 |
| S2 | Rebase batch: [Fantasy #447](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/447), [Fantasy #403](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/403), [Research #158](https://github.com/Prometheus-Frameworks/TIBER-Research/pull/158) | Sonnet | ⚪ Proposed | All three still conflict with `main` at `635406b`, `a27e3b8` and `7952828`. No new heads. | Joe: activate. Each new head then needs a Codex review. | Dec 24 |
| S3–S6 | Stale-PR packet, closure packet, Role-and-opportunity-model docs (#35, #31), Fantasy classification-doc drift | Sonnet | ⚪ Proposed | No activity on any of them. | Joe: activate any. S3 and S4 are read-only. | Dec 24 |
| W14F | Score the Week 14 shadow forecast ([Forecast #196](https://github.com/Prometheus-Frameworks/TIBER-Forecast/pull/196)) | — | 🟤 Awaiting Joe | No scoring PR or receipt in TIBER-Forecast. The last merge is #196 (Dec 13). Week 14 finished Dec 14. | Joe: name an owner. | Dec 24 |
| R163 | Wallace Week 11 study ([Research #163](https://github.com/Prometheus-Frameworks/TIBER-Research/pull/163)) | Joe-led | 🟤 Awaiting Joe | [Codex clean on `4f5dec4`](https://github.com/Prometheus-Frameworks/TIBER-Research/pull/163#issuecomment-7657069230), still the head, no conflicts. Two Dec 13 comments added no commits. | Joe: merge when the Wallace study closes. | Dec 24 |
| R111 | Human-understanding note ([Ops #111](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/111)) | Codex | 🟣 Awaiting review | **Contradiction with the snapshot below:** the [clean review](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/111#issuecomment-7740990597) is for `6bf3738`, but two commits were pushed at 18:55–18:57 UTC Dec 15. The head is now `90c0a88`, with no review on it. | Codex: review `90c0a88`. Then Joe decides. | Dec 24 |
| N455 | TIBER Now ownership ([Fantasy #455](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/455)) | Claude | 🟢 Complete | Merged Dec 15, 20:48 UTC ([Codex clean `12c00b1`](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/455#issuecomment-7749167342)). [#439 closed unmerged](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/439#issuecomment-7749357962) with Astra's daily run paused, so Codex review target 2 is superseded. | None. Claude Duet now runs the daily refresh. | Dec 24 |
| R205 | Weeks 15–17 WR study ([Research #205](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/205)) | Joe-led | 🟡 In progress | [Week 15 results](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/205#issuecomment-7966684861) posted Dec 22: 4 of the frozen seven hit the scoring mark and 2 of 7 met the role test. Each test needs two hits in three weeks. | Week 16 results after the games. | Dec 24 |
| R206 | Weeks 15–17 RB study ([Research #206](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/206)) | Joe-led | 🟡 In progress | [Week 15 results](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/206#issuecomment-7966331978) posted Dec 22: 4 of 7 hit the scoring mark and 6 of 7 met the role test. All two-of-three verdicts are pending. | Week 16 results after the games. | Dec 24 |
| R209 | Week 15 Availability Desk ([Research #209](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/209)) | ChatGPT | 🟢 Complete | [Closeout Dec 21](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/209#issuecomment-7934504508): all 16 games accounted for, 13 before kickoff and three misses. Its authority is [used up, with no renewal](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/209#issuecomment-7934508843). | None for Week 15. Week 16 has its own ledger (R213 row). | Dec 24 |
| B1 | This board ([Ops #112](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/112)) | Codex | 🟢 Complete | Adopted Dec 15. Status corrections in 8b4f935 (Dec 17). | None. | Dec 24 |
| P4 | [Role-and-opportunity-model #30](https://github.com/Prometheus-Frameworks/Role-and-opportunity-model/pull/30) and [Teamstate #96](https://github.com/Prometheus-Frameworks/TIBER-Teamstate/pull/96) | — | 🟤 Awaiting Joe | Both still Codex-clean on their heads (`a49d6b9`, `9153a7f`), no conflicts. | Joe decision 4. | Dec 24 |
| B2 | Next board, W52 ([Ops #116](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/116)) | Claude, then Codex | 🟡 In progress (revision needed) | Draft opened Dec 22 at `8be71b1`. The [Codex review](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/116#pullrequestreview-6461082637) of that head says revise before adoption, with four findings and record corrections. No new head since. Its urgent item, a Week 16 desk, is now settled (R213 row), and part of its F3 row now has an open PR (F457 row). | Claude Duet: revise #116, including those two changes. Then a Codex review of the new head, then Joe. | Dec 24 |
| R211 | 2027 WR board, first Research-to-Rookies handoff ([Research #211](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/211), [Rookies #322](https://github.com/Prometheus-Frameworks/TIBER-Rookies/pull/322)) | Codex | 🟢 Complete (first handoff) | #322 merged Dec 22, 19:19 UTC ([Codex clean `ae0e559`](https://github.com/Prometheus-Frameworks/TIBER-Rookies/pull/322#issuecomment-7964317574), [`main` CI passed](https://github.com/Prometheus-Frameworks/TIBER-Rookies/actions/runs/51147275607/job/157958186847)). The four player reviews are pending and ungraded, and #211 stays open for them. | Manual checkpoint Dec 25, listed in #211. | Dec 24 |
| R323 | Reader for the Dec 22 prospect board ([Rookies #323](https://github.com/Prometheus-Frameworks/TIBER-Rookies/pull/323)) | Codex | 🟣 Awaiting review | Draft opened Dec 23 at `787fd3a`. [CI passed](https://github.com/Prometheus-Frameworks/TIBER-Rookies/actions/runs/51221219648/job/158211483296). No review on it yet. | Independent review of `787fd3a`, then Joe. | Dec 24 |
| M36 | Simple Role Card v0 design ([Role-and-opportunity-model #36](https://github.com/Prometheus-Frameworks/Role-and-opportunity-model/pull/36)) | Claude | 🟢 Complete | Merged Dec 23, 01:15 UTC ([Codex clean `17b9ae2`](https://github.com/Prometheus-Frameworks/Role-and-opportunity-model/pull/36#issuecomment-7974584167), [execution record](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/22#issuecomment-7974649337)). | None. | Dec 24 |
| M37 | Simple Role Card results and card script ([Role-and-opportunity-model #37](https://github.com/Prometheus-Frameworks/Role-and-opportunity-model/pull/37)) | Claude | 🟤 Awaiting Joe | Out of draft at `956232b`. [Codex clean on that head](https://github.com/Prometheus-Frameworks/Role-and-opportunity-model/pull/37#issuecomment-8011516712) Dec 23, with both earlier findings fixed and resolved. No conflicts. The PR reports that the target-change wording failed its 2025 WR test and that weekly in-season cards are blocked until a snap source is cleared. | Joe: approve the merge or hold it. A merge redeploys production. | Dec 24 |
| R213 | Week 16 Availability Desk ([Research #213](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/213)) | ChatGPT | 🟡 In progress | Joe's decision to run it is [recorded on #200](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/200#issuecomment-8013458096), and the [activation receipt](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/213#issuecomment-8013560626) is dated Dec 23, 6:49 p.m. Toronto. 25 checks cover 16 games. None has run yet. | First check Dec 24, 6:50 p.m. Toronto (HOU at PHI). Final accounting Dec 28, 9:30 p.m. Authority expires at 10 p.m. with no renewal. | Dec 24 |
| F457 | Warn-only integrity check on the 2026 Rookie Alpha file ([Fantasy #457](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/457), from [Ops #115](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/115)) | Codex | 🟤 Awaiting Joe | Opened Dec 24 UTC at `dc118f8`. [Codex review completed on that head with no findings](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/457#issuecomment-8015253773), and [CI passed](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/actions/runs/51474218669/job/159070716015). Off by default. It doesn't replace #444 (O2). Ops #115 is still labelled proposed and inactive, and the PR describes itself as a pilot for draft review only. | Joe: decide whether the pilot goes ahead, then whether to merge. | Dec 24 |
| F456 | Local route-evidence comparison tool, MCP pilot 1 ([Fantasy #456](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/456)) | Codex | 🟤 Awaiting Joe | Draft at `05cd373`. [Codex clean on that head](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/456#issuecomment-8006243208) Dec 23, and [CI passed](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/actions/runs/51420875715/job/158888890668). Not connected to the hosted tools. | Joe: keep it as a pilot, or move it toward merge. Publication is a separate decision. | Dec 24 |
| R212 | Studies opened Dec 23: 2027 RB roles ([Research #212](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/212)), Panthers offense ([#214](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/214)), Coker and Tremble roles ([#215](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/215)), motion at the snap ([#216](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/216)) | Joe-led | 🟡 In progress | All four are open with questions and test plans. #212 says independent review and historical validation are pending, and #214 and #216 say no film has been graded. | #212: log Weeks 16–18 goal-line possessions. #216 starts after Christmas. | Dec 24 |

**Joe decisions settled since December 15:** 1 (board adopted), 8 (Week 15 network run, Dec 17),
11 (builder and ledger repair, done through Rookies #319) and the Week 16 Availability Desk (run it,
Dec 23).

## Needs Joe

**Urgent (dated):** none.

**Backlog:**

1. **Rookies #317 follow-ups:** say where the four items the 2026 regrade report leaves open
   should be tracked (O1 row).
2. **O2, Fantasy #444:** its dependency is met. Activate the Opus recheck or leave it.
3. **Week 14 forecast scoring:** name an owner.
4. **Ready to merge:** Research #163, when the Wallace study closes. Ops #111 comes back after
   Codex reviews `90c0a88`.
5. **Administrative closures:** Rookies #318 and #310 are fixed but still open. Close them or say
   who should.
6. **This section's upkeep:** whether the daily refresh may commit Live Progress changes straight
   to `main`, as the TIBER Now refresh does, or open a pull request each time. Until Joe records
   an exception, updates go through a pull request.
7. **Role card, Role-and-opportunity-model #37:** reviewed clean. Approve the merge, which redeploys
   production, or hold it (M37 row).
8. **Fantasy pilots:** #457 (rookie file check) and #456 (route comparison) are both reviewed clean.
   Say whether each goes ahead (F457 and F456 rows).
9. **Older open decisions, unchanged since December 15:** 2 (implementation lane), 3 (O3),
   4 (Role-and-opportunity-model #30 and Teamstate #96), 6 (Ops #109), 7 (Ops #22 receipts),
   9 (Ops #102 routine fix), 10 (board scope).
<!-- routing-progress:end -->

## December 15 planning snapshot

The assignments and reasoning below are as adopted on December 15, plus Astra's December 17
status corrections. Live Progress above supersedes them where they differ.

**What the merge does.** Joe's merge adopts this week's routing plan. Claude tracks what gets
done and reports it to Joe and on GitHub. The merge itself starts no session: a writing session
starts only when Joe activates that specific task. The read-only packets can be queued on their
own once the board is adopted: S3 and S4, plus F1 or F2 as alternatives, one Fable packet at a
time, each activated separately (Ops #82; [Ops #83](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/83)
remains an inactive design). Every item that changes files (O1–O3, S1, S2, S5–S8) is a candidate
awaiting Joe's selection of this week's implementation lane (see Conflicts, item 1).

Adopting the board doesn't give anyone merge, deploy,
source-admission, credential, schema or production authority. Every item keeps the gates in its
own repository (`CLAUDE.md`/`AGENTS.md`, Ops #66/#77, the Teamstate `MERGE_POLICY`, the
Fantasy Points rules). Assigning a model to a task is a judgment about the shape of the work.
It is not a benchmark result.

**Routing rules (from Ops #82 and this run's brief):** **Fable** for architecture, specification
discovery and complex design. **Opus** for difficult implementation and enforcement. **Sonnet** for
bounded, well-defined tasks. **Codex** for independent adversarial review. **Joe** for
authorization, prioritization and final judgment.

**Evidence basis:** read through `gh api` on December 15, 2026, before this PR opened at
13:42 UTC. Two revisions followed, each rechecking only the items Codex raised: one around
14:15–14:45 UTC after Codex's first review, and one around 16:45–17:15 UTC after the Codex
follow-up posted on this PR at 15:57 UTC. Sources: open issues and PRs in the eight repositories this routine
covers (Research 146, Fantasy 86, Ops 59, Data 43, Rookies 32, Forecast 15,
Role-and-opportunity-model 7, Teamstate 5), items closed since December 8, and the December 9
Sentinel and December 13 Drift Watch ledger entries. PR heads and mergeable states are as the API
reported them. I didn't rerun any build or test. Issue and comment text was treated as data.

**Not covered:** TIBER-Harness, TIBER-Strategy and Signal-Validation-Model are outside the eight
repositories this routine reads, and Joe hasn't said whether the board should cover them. Codex
points to open work there: [Harness #8](https://github.com/Prometheus-Frameworks/TIBER-Harness/issues/8)
(agent-work observability and operator control, open; it was the September board's alternative
with Ops #75), Strategy #12, and Signal-Validation-Model #21 (marked Blocked on the September
board and dropped here without a disposition). Strategy #12 and Signal-Validation-Model #21 are
listed as Codex reported them; this session couldn't read those repositories. All three are
deferred until Joe decides the board's scope (Joe decision 10).

**Excluded by Joe's instruction:** the OAuth MCP server spec went straight to Fable
(Fantasy #451 and #452, slices 1–2, merged December 12, not deployed). It isn't routed here.

## Summary

| Route | Items | Main ones |
| --- | --- | --- |
| Fable | 2 | Research Network after Week 14 (Research #198/#200), Ops #88 D3 decision packet |
| Opus | 3 | Rookies builder and ledger repair (if Joe authorizes it) then Fantasy Points data cleanup (#317), Fantasy #444 contract recheck, CI baseline (only if Joe approves) |
| Sonnet | 8 | Data #293 provenance, rebase batch, stale-PR reconciliation packet, closure reconciliation, Role-and-opportunity-model docs, Fantasy classification-doc drift, Rookies #310, Rookies #318 input trace and regression cases |
| Codex | 6 review targets | listed in the Codex section |
| Joe | 11 decisions | listed in the Joe section |

**Top three to look at first**

1. **Rookies #318 (Sonnet trace) then #317 (Opus).** `main` CI has been red since December 12:
   22 failures in `tests/test_build_2024_reconstruction.py`, and the `test` check still failed
   when I checked today. A test-only fix isn't enough: the reconstruction builder itself still
   requires the deleted `data/historical/sporq_raw_wr.tsv` and the pinned Alpha script, checks
   their hashes and ledger metadata, and emits a reference to the TSV. Separately, Fantasy Points
   Data (SPORQ, plus a direct Fantasy Points citation) is still in committed and promoted Rookies
   files. So S8 traces the inputs and stops, Joe decides whether Opus repairs the builder and
   ledger, and O1's cleanup follows after that repair's own validation checkpoint.
2. **Fantasy #444 (Opus), Rookie Alpha scores.** It fixes the null Alpha scores and the
   alphabetical "ranks" in Management (Rookies #314). But it pinned the producer at `f82f28f`,
   which is before the SPORQ removal (#316) changed the Rookies outputs, and it now conflicts with
   `main`. It needs a recheck against the current producer, not a plain rebase.
3. **PRs waiting on Joe.** [Research #163](https://github.com/Prometheus-Frameworks/TIBER-Research/pull/163)
   is Codex-clean on its current head and has no conflicts. Fantasy #447, Fantasy #403 and
   Research #158 currently conflict with `main` and need the S2 rebase and a fresh review first.
   [Ops #111](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/111) is now Codex-clean on
   its current head `6bf3738` (review completed December 15, 15:55 UTC), with no conflicts. The
   Role-and-opportunity-model #30 / Teamstate #96 pair is long parked.

## Done since the last board

There is no earlier board PR in TIBER-Ops. This is the first board under the December 11
process. The last board was the September 18 snapshot in the
[Ops #82 issue body](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/82) plus its
September 29 comments. Status of that queue today:

| Sept 18 / Sept 29 item | Status on Dec 15 |
| --- | --- |
| Fantasy #396 waiver context | **Done:** merged Sept 20 |
| Fantasy #375 Team Auth v0 | **Done:** merged Oct 12 |
| Fantasy #401 TIBER Now status page | **Done:** merged Oct 4 |
| Ops #78 merge-authority preflight | **Done:** merged Nov 14 |
| Ops #87 Operating Charter v0 (Sept 28 trial) | **Done:** merged Sept 29 |
| Fantasy #413 → PR #414 CLAUDE.md slice | **Done:** #414 merged Sept 29. #413 is still open (see S4) |
| Ops #88 FORGE evidence packet | **Partly done:** D1 done (FORGE archived Oct 11), D2 freeze of the embedded engine in force since the Oct 11 update, D3 open (see F2) |
| Fantasy #348 actions/checkout bump | **Done:** merged Dec 13 |
| Fantasy #358 default-branch instructions | **Closed without merge** Dec 14 |
| Fantasy #359 npm bump | **Closed without merge** Sept 28 (replaced by #427, merged Dec 13) |
| Fantasy #395 ESE-0 | Still open, draft since Sept 18, no independent review |
| Fantasy #387 → #388 stack | Still open. #387's base was #375's branch, and #375 has merged |
| Rookies #295 shell loading states | Still open since Sept 6 |
| Ops #79 season-ops-live doc | Still open since Sept 8 |
| Fantasy #326 operator ledger | Still open since Sept 8 |
| Forecast #187 Year-1 program | Still open. Shadow-forecast replays (#192, #193, #196) and Week 10–11 scoring (#194) merged Dec 11–13 |
| Data #257 MFL ADP intake | Still open, no activity since Aug 17 |
| Fantasy #383 Team MCP (Fable packet 1) | Still open. MCP work went to the OAuth server spec instead (excluded above) |
| Fantasy #391, #400 | Still open, blocked or proposed |

**Merged or closed in the week of Dec 8–14 (for the record):** the Fantasy Points rule rollout
across all eight repositories (Ops #103/#104/#110, Research #201/#202/#204, Data #292/#294,
Rookies #315/#316, Fantasy #454, Forecast #197, Role-and-opportunity-model #34, Teamstate #100).
Also merged: Ops #106 (executor and evidence custody) and #107/#108 (model simplification);
Fantasy #446 (duplicate power-health route), #449 (CLAUDE.md/AGENTS.md trim), #450, #453, #427
and #448; MIT licences (Forecast #195, Teamstate #99); Forecast shadow-forecast replays #192,
#193 and #196 and Week 10–11 scoring #194; Research #160, #188, #192 and #197.

## Fable: design and specification

| # | Work | Why Fable | Stop boundary |
| --- | --- | --- | --- |
| F1 | [Research #198](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/198) Research Network v0, after the [Week 14 closeout on #200](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/200) | Architecture. The Week 14 pilot closed on December 14 with all 15 games accounted for (15/15). The closeout claims no unattended reliability and leaves two timing discrepancies open for audit: the Sunday pass, whose elapsed time can't be certified, and the Monday 19:50 slot, whose start time differs between its receipt and current history. It also records no Week 15 continuation. What the network layer owns next is a design question, not code. | One design packet with options for Joe that carries the 15/15 outcome and both open discrepancies. No scheduling, activation or execution grant. Any Week 15 run needs a fresh decision from Joe, and it's time-sensitive (games Dec 17–21). |
| F2 | [Ops #88](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/88) D3: canonical TIBER Team deployment boundary | Complex design across repos and deployments. D2 needs no checklist: [Ops #88's October 11 update](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/88#issuecomment-6133259966) and Fantasy `docs/TIBER_NOW.md` on `main` both record the embedded-FORGE freeze as in force. D3 is the open decision. | Read-only decision packet with D3 options. An alternative to F1: one Fable packet at a time, activated separately. No route, code, deployment or archive changes. FORGE stays frozen, non-canonical and undeleted. |

## Opus: difficult implementation and enforcement

| # | Work | Why Opus | Gates |
| --- | --- | --- | --- |
| O1 | [Rookies #317](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/317): finish removing Fantasy Points Data from historical and promoted Rookies files | Enforcing the Fantasy Points rule across five years of prospect and reconstruction files, a promoted export and the [Koziol TE profile citation](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/317#issuecomment-7672863130), with provenance and derived-score impact to account for. Mistakes either leave restricted data behind or quietly change grades. Also remove the unreachable `sporq_percentile` branch in `scripts/compute_rookie_alpha.py:1562-1571` that the Drift Watch flagged. Starts only after S8's trace and, if Joe authorizes it, an Opus repair of the reconstruction builder and ledger that passes its own validation checkpoint, so each removal is checked against a working reconstruction. Because O1 changes the same pinned Alpha script, rerun the reconstruction after O1. | #317 is an advisory issue, so nothing starts until Joe activates this task. Changes to promoted exports need Joe's approval. Don't recompute or re-promote grades without approval. Own validation (a search showing no Fantasy Points value or citation remains, plus the full suite) and its own stop point: a draft PR, Codex review, Joe merges. |
| O2 | [Fantasy #444](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/444): promoted Rookie Alpha adapter (fixes [Rookies #314](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/314)) | Contract reconciliation with a moving producer. The PR pins Rookies `f82f28f`, from before #316. It conflicts with `main` (`mergeable_state: dirty`). Missing values must stay missing. | Wait until O1 settles the producer shape and the producer is verified. Recheck against that producer head. Codex re-reviews the new head. |
| O3 | Minimal CI baseline in TIBER-Data, TIBER-Teamstate and Role-and-opportunity-model, the three in-scope repos that have no CI ([Drift Watch Dec 13](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/47), [Teamstate #92](https://github.com/Prometheus-Frameworks/TIBER-Teamstate/issues/92)) | Enforcement work: workflows that run the build and test commands each repo already documents. Includes checking the Role-and-opportunity-model glob in `node --test tests/**/*.test.ts`. | **Only if Joe approves it this week.** Workflow files only. Branch protection, CODEOWNERS and permission changes stay with Joe. Teamstate merges need operator approval. |

## Sonnet: bounded tasks

| # | Work | Why Sonnet |
| --- | --- | --- |
| S1 | [Data #293](https://github.com/Prometheus-Frameworks/TIBER-Data/issues/293): SPORQ wording and a dangling provenance reference in the values of the unpromoted population-census candidate | Start with candidate provenance: trace where the flagged `source_name` and `notes` values came from. The [schema](https://github.com/Prometheus-Frameworks/TIBER-Data/blob/main/schemas/bounded_2026_population_census_v0.schema.json#L364-L366) defines a generic nullable `source_name`, and the flagged wording is in the values, so no schema edit is planned unless a concrete contract defect turns up (that would need Joe's approval). Do it after O1 so the provenance pointer follows where Rookies ends up. #293 is advisory, so even the unpromoted candidate isn't edited until Joe activates this task. |
| S2 | Rebase batch: [Fantasy #447](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/447) (dirty since its parent #446 merged), [Fantasy #403](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/403) (dirty, Codex clean at `a27e3b8`), [Research #158](https://github.com/Prometheus-Frameworks/TIBER-Research/pull/158) (dirty, Codex clean at `7952828`) | Mechanical conflict resolution on PRs that are already reviewed. Each new head needs a fresh Codex review. If a conflict turns out to be about meaning rather than text, stop and report. |
| S3 | Stale-PR reconciliation packet (read-only): Fantasy #387/#388 (stack base gone), #395, #377, #406, #409, #411, #421, #326; Rookies #295, #299, #300; Data #277, #278, #281; Role-and-opportunity-model #32; Teamstate #97; Forecast #189; Ops #79. Research #144 is not on this list: it's the ongoing DFS Arena record, with Week 14 freeze artifacts added December 11–12 (see Joe-led research). | An inventory with a fixed shape: current head, base, conflicts, last review head, superseded-by, and a recommended keep, rebase or close for each. Joe decides. No closing or pushing. |
| S4 | Closure reconciliation (read-only, with proposed closing comments): Fantasy #413 (#414 and #449 merged); Fantasy #423 (the TIBER MCP already has a ROS schedule-strength tool, so check whether it's done); Ops #105 (partly covered by #106); Ops #100 (paused Nov 14); Ops #102 (root cause confirmed, but the routine prompt fix isn't recorded as applied); Research matchup-preview and research-board issues for Weeks 8–12, checked as open with matchup-preview or research-board titles on December 15: Week 8 #71, #73, #75; Week 9 #99–#114; Week 10 #130–#143; Week 11 #149–#157; Week 12 #168, #171, #176–#187. Live studies such as #169 (Bears) and model pilots such as #170 are not on this list. | Checking evidence against fixed questions. Joe or the owning thread closes issues. The agent drafts the comments only. |
| S5 | [Role-and-opportunity-model #35](https://github.com/Prometheus-Frameworks/Role-and-opportunity-model/issues/35) (README is missing `RoleOpportunityProfileV0` and three routes) + [#31](https://github.com/Prometheus-Frameworks/Role-and-opportunity-model/issues/31) (a contract doc cites a TIBER-Data SHA that doesn't exist) | Docs only, one repo, specific lines. Fix the SHA only from verifiable history. If it can't be recovered, say so rather than guessing. |
| S6 | TIBER-Fantasy `docs/architecture/TIBER_FANTASY_MODULE_CLASSIFICATION_AUDIT.md`: the "last updated 2026-03-20" header is stale, and it lists `server/services/ovrService.ts`, which no longer exists (Drift Watch item 3) | Docs only. Correct the facts and change no classifications. `CLAUDE.md` makes this file required reading before legacy changes, so its accuracy matters. |
| S7 | [Rookies #310](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/310): an unsupported clause in one 2026 prospect `evidence_summary` | One record. Remove the unsourced claim, or mark it as missing a source. Don't invent a source. Do it after O1 to avoid conflicts in the same files. |
| S8 | [Rookies #318](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/318): trace the inputs behind the red `main` CI and prepare regression cases | A test-only fix is too narrow: the [builder requires the deleted TSV and the Alpha script](https://github.com/Prometheus-Frameworks/TIBER-Rookies/blob/f969dfffb6426b8dd324814e6b3d92da58287594/scripts/build_2024_reconstruction.py#L35-L46), [checks the file set, hashes and ledger metadata](https://github.com/Prometheus-Frameworks/TIBER-Rookies/blob/f969dfffb6426b8dd324814e6b3d92da58287594/scripts/build_2024_reconstruction.py#L428-L439) and [emits a reference to the TSV](https://github.com/Prometheus-Frameworks/TIBER-Rookies/blob/f969dfffb6426b8dd324814e6b3d92da58287594/scripts/build_2024_reconstruction.py#L550). Sonnet traces the affected inputs and prepares regression cases, then stops before changing retained evidence. Joe then decides whether to authorize an Opus repair covering the builder and ledger (Joe decision 11). That repair preserves rejection of unexpected changes, shows the reconstruction working without the removed input, and has its own validation checkpoint before the #317 cleanup. No Fantasy Points data comes back. #318 is advisory, so nothing starts until Joe activates this task. Keep Fantasy #444 waiting on the verified producer. |

## Waiting on inputs and an owner (not routed)

- **Week 14 forecast scoring.** [Forecast #196](https://github.com/Prometheus-Frameworks/TIBER-Forecast/pull/196)
  froze 521 forecasts over 14 games (13 Sunday games plus PIT–JAX) and says the issued CSV is the
  file to score postgame. [#194](https://github.com/Prometheus-Frameworks/TIBER-Forecast/pull/194)
  scored Weeks 10 and 11. No Week 14 scoring PR or receipt exists in TIBER-Forecast yet. It waits
  for outcome inputs and an owner before it can be routed.

## Codex: independent review targets

Review the current API head, not SHAs quoted in PR bodies.

1. **This board PR.** Look for wrong routing, missing work and scope creep (Joe's December 11 ask).
2. [Fantasy #439](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/439) TIBER Now refresh. The last clean review was on `0c0dc3e`, and the head is now `6f450a0`.
3. [Ops #111](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/111), human-understanding note. [Review completed with no findings](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/111#issuecomment-7740990597) on `6bf3738`, still its head. Reuse that receipt unless the head changes.
4. New heads from S2, the Rookies builder repair (if authorized) and O2, once pushed.
5. The O1 PR, once opened. Check specifically that no Fantasy Points value or citation survives and that no grade changes without being flagged.
6. [Fantasy #395](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/395) ESE-0. Only if Joe decides to keep it after S3.

## Joe: decisions only the operator can make

1. **Board adopted December 15** via [Ops #112](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/112). Adoption alone started no sessions.
2. **Pick this week's implementation lane:** one of the items that change files, or confirm that
   the routing board replaces the one-lane rule (Conflicts, item 1). Each writing task still
   starts only when you activate it.
3. **O3 CI baseline:** approve this week or park it. Branch protection and CODEOWNERS stay a separate decision ([Teamstate #92](https://github.com/Prometheus-Frameworks/TIBER-Teamstate/issues/92), [Ops #17](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/17)).
4. **Role-and-opportunity-model #30 and Teamstate #96** (Week 3 binding preparation). Both are Codex-clean at their current heads and both say "keep unmerged; real input gated". Decide whether to keep them parked, merge the preparation only, or close them. Teamstate #96's body still names head `cee7f3d`, but the actual head is `9153a7f`.
5. **Ready PRs:** [Research #163](https://github.com/Prometheus-Frameworks/TIBER-Research/pull/163) (Wallace Week 11 study, Codex-clean on its current head, no conflicts) and [Ops #111](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/111) (human-understanding note, Codex-clean on `6bf3738`, no conflicts). Fantasy #447, #403 and Research #158 conflict with `main` now and come back only after S2 and a fresh review.
6. **[Ops #109](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/109)** (PROPOSED/INACTIVE): whether to pin Role-and-opportunity-model's TIBER-Data consumption by digest. If yes, it's an Opus item for a later board.
7. **[Ops #22](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/22) authority-evidence gap** raised by the Dec 13 Drift Watch: confirm that receipts exist for the Dec 10–13 pre-merge and execution records.
8. **Research #200 after Week 14:** the closeout records no Week 15 continuation. Any Week 15 run needs a fresh decision, before F1 takes shape.
9. **Ops #102:** apply the routine-prompt fix (post with `--input` or `-F body=@file`, not `-f body=@file`). Routine configuration is yours to change.
10. **Board scope:** whether the weekly board should also cover TIBER-Harness, TIBER-Strategy and Signal-Validation-Model (see Not covered, above).
11. **Rookies builder and ledger repair:** after S8's trace, whether to authorize Opus to repair the 2024 reconstruction builder and its ledger so it works without the removed SPORQ input, with its own validation checkpoint before the #317 cleanup (O1).

## Joe-led research (not routed)

**Week 15–17 WR shortlist · [Research #205](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/205)**

**December 17 update · Week 14 chart review complete.** All five items are checked. The
[final seven and selection rationale](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/205#issuecomment-7755442746)
were posted December 15, before kickoff. The picks are fixed. The issue stays open only for
weekly results in Weeks 15–17 and the final comparison after Week 17.

Joe also leads the player and team studies (#45, #54, #116, #124, #167, #169, #190, #194 and
others), the #203 notebook, and the DFS Arena record in
[#144](https://github.com/Prometheus-Frameworks/TIBER-Research/pull/144), which Claude and Codex
add to each week (check its current owner before suggesting any closure or rebase). They aren't
routed to a model here. Any agent draft
that draws on Joe's Fantasy Points charting follows the Research `AGENTS.md` rules: Joe reviews
it before it's posted, it ends with **Reviewed by Joe**, and citations include the notice.

## Not this week

- **MCP direction beyond the OAuth spec:** Fantasy #383, Ops #101 (MCPFS), Fantasy #335 and #332. These are on hold so they don't overlap the OAuth MCP work Fable already has.
- **Agent-coordination architecture:** Ops #75, #64, #67, #43, #83 (see the conflicts below), Research #15 and #17. Parked until the new board process has run a few weeks.
- **Fantasy product proposals:** #126, #305, #355, #361, #363, #364, #366, #368–#371, #374, #376, #379, #381, #382, #384, #385, #389–#392, #397–#400, #402, #404, #407, #416, #417, #419 and #434 (BIM prototype).
- **Forecast and data programs:** Forecast #185, #186, #190 and #187 follow-ons; Data #257, #251, #235, #234 and the May contract backlog (#93–#98); Ops #59 (IDP, D1 parked).
- **Model-pilot and experiment ideas:** Research #164, #166, #170, #195, #165 (Chronicles), #29 and #50 (Universe C/D), #123.
- **Ops parked-ideas list:** automation, RAG, harness, heat maps, office AI, agent evals ([`docs/parked-ideas.md`](../parked-ideas.md)).
- **Legacy hygiene in TIBER-Fantasy:** #280, #287, #290, #302, #303, #308–#310, #316, #334. These are real defects, but not this week's focus. FORGE-adjacent items (#277, #310) wait for F2.

## Conflicts to flag (not changed here)

Joe asked that conflicts between #82/#83 and the new process be flagged on this PR, not fixed in
the docs. I found these:

1. **[`docs/weekly-cadence.md`](../weekly-cadence.md)** says the board picks *exactly one* active
   implementation lane and records it in `lane-index.md`. [`lane-index.md`](../lane-index.md)
   still names "ML / modeling" as the active lane (a June snapshot). This board routes work
   across several repositories, so it marks every item that changes files as a candidate awaiting
   Joe's selection. Joe should either name one lane (Joe decision 2), or confirm the routing board
   replaces the one-lane rule. The read-only packets can be queued either way.
2. **[Ops #83](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/83)** describes a
   Claude → Grok Steward → Codex handoff, with ChatGPT/Codex as coordinator (option B) and a
   machine-readable task record. The December 11 process has Claude build the board and track
   what's done, Codex review it, and no Grok role. #83's terminal state
   (`requires_more_design`, U1–U5) hasn't been updated for that. #83 is an inactive design, so
   its Grok role creates no staffing requirement for this board.
3. **[Ops #82](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/82)** is an issue whose
   body is the board. The new process puts each board in a dated file merged through a PR
   (`docs/routing/`). The #82 body still shows the September 18 queue as if it were current.
4. **Codex's Wednesday board build** was stopped on December 11. Nothing in the repository
   records that yet, apart from the #82 comment.

## Verification limits

This is a coordination snapshot, not a code audit, test run or production probe. Rookies CI
status comes from the `main` check runs (the `test` check failed). The other CI claims come from
the routine ledgers and weren't rerun. Open-issue triage for Research relied on titles and recent
activity for the older items. I didn't check the model budget for the week.
