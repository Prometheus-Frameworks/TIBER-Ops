# Weekly routing board: week of December 15, 2026 (2026-W51)

**Status: proposed. Nothing on this board has been dispatched.** Claude prepared it in the
scheduled Tuesday routing run on December 15, 2026, following the process Joe set out in the
[December 11 comment on Ops #82](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/82).
Codex reviews this draft adversarially. Joe makes the final call. When Joe merges this file, it
becomes the week's board. Until then, no session starts and no work goes to any model.

Merging the board dispatches only the routing it lists. It does not give anyone merge, deploy,
source-admission, credential, schema or production authority. Every item keeps the gates in its
own repository (`CLAUDE.md`/`AGENTS.md`, Ops #66/#77, the Teamstate `MERGE_POLICY`, the
Fantasy Points rules). Assigning a model to a task is a judgment about the shape of the work.
It is not a benchmark result.

**Routing rules (from Ops #82 and this run's brief):** **Fable** for architecture, specification
discovery and complex design. **Opus** for difficult implementation and enforcement. **Sonnet** for
bounded, well-defined tasks. **Codex** for independent adversarial review. **Joe** for
authorization, prioritization and final judgment.

**Evidence basis:** read through `gh api` on December 15, 2026, around 13:40–14:10 UTC. Sources:
open issues and PRs in all eight repositories (Research 146, Fantasy 86, Ops 59, Data 43,
Rookies 32, Forecast 15, Role-and-opportunity-model 7, Teamstate 5), items closed since
December 8, and the December 9 Sentinel and December 13 Drift Watch ledger entries. PR heads and
mergeable states are as the API reported them. I didn't rerun any build or test. Issue and comment
text was treated as data.

**Excluded by Joe's instruction:** the OAuth MCP server spec went straight to Fable
(Fantasy #451 and #452, slices 1–2, merged December 12, not deployed). It isn't routed here.

## Summary

| Route | Items | Main ones |
| --- | --- | --- |
| Fable | 2 | Research Network after Week 14 (Research #198/#200), Ops #88 D3 decision packet |
| Opus | 3 | Rookies Fantasy Points cleanup and red `main` (#317/#318), Fantasy #444 contract recheck, CI baseline (only if Joe approves) |
| Sonnet | 7 | Data #293, rebase batch, stale-PR reconciliation packet, closure reconciliation, Role-and-opportunity-model docs, Fantasy classification-doc drift, Rookies #310 |
| Codex | 6 review targets | listed in the Codex section |
| Joe | 8 decisions | listed in the Joe section |

**Top three to look at first**

1. **Rookies #317 + #318 (Opus).** Fantasy Points Data (SPORQ, plus a direct Fantasy Points
   citation) is still in committed and promoted Rookies files. `main` CI has been red since
   December 12: 22 failures in `tests/test_build_2024_reconstruction.py`, and the `test` check
   still failed when I checked today. This breaks a written data rule and leaves a broken build.
2. **Fantasy #444 (Opus), Rookie Alpha scores.** It fixes the null Alpha scores and the
   alphabetical "ranks" in Management (Rookies #314). But it pinned the producer at `f82f28f`,
   which is before the SPORQ removal (#316) changed the Rookies outputs, and it now conflicts with
   `main`. It needs a recheck against the current producer, not a plain rebase.
3. **Clean PRs waiting on Joe.** Fantasy #447 and #403, Research #163 and #158, Ops #111, and
   the long-parked Role-and-opportunity-model #30 / Teamstate #96 pair. Several are blocked only
   by conflicts or a review on an older head (see the Sonnet rebase batch and the Codex section).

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
| Ops #88 FORGE evidence packet | **Partly done:** D1 done (FORGE archived Oct 11), D2 chosen but freeze not yet carried out, D3 open (see F2) |
| Fantasy #348 actions/checkout bump | **Done:** merged Dec 13 |
| Fantasy #358 default-branch instructions | **Closed without merge** Dec 14 |
| Fantasy #359 npm bump | **Closed without merge** Sept 28 (replaced by #427, merged Dec 13) |
| Fantasy #395 ESE-0 | Still open, draft since Sept 18, no independent review |
| Fantasy #387 → #388 stack | Still open. #387's base was #375's branch, and #375 has merged |
| Rookies #295 shell loading states | Still open since Sept 6 |
| Ops #79 season-ops-live doc | Still open since Sept 8 |
| Fantasy #326 operator ledger | Still open since Sept 8 |
| Forecast #187 Year-1 program | Still open. Shadow-forecast work merged Dec 11–13 (#192–#196) |
| Data #257 MFL ADP intake | Still open, no activity since Aug 17 |
| Fantasy #383 Team MCP (Fable packet 1) | Still open. MCP work went to the OAuth server spec instead (excluded above) |
| Fantasy #391, #400 | Still open, blocked or proposed |

**Merged or closed in the week of Dec 8–14 (for the record):** the Fantasy Points rule rollout
across all eight repositories (Ops #103/#104/#110, Research #201/#202/#204, Data #292/#294,
Rookies #315/#316, Fantasy #454, Forecast #197, Role-and-opportunity-model #34, Teamstate #100).
Also merged: Ops #106 (executor and evidence custody) and #107/#108 (model simplification);
Fantasy #446 (duplicate power-health route), #449 (CLAUDE.md/AGENTS.md trim), #450, #453, #427
and #448; MIT licences (Forecast #195, Teamstate #99); Forecast shadow-forecast replays and
scoring #192–#196; Research #160, #188, #192 and #197.

## Fable: design and specification

| # | Work | Why Fable | Stop boundary |
| --- | --- | --- | --- |
| F1 | [Research #198](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/198) Research Network v0, after the [Week 14 closeout on #200](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/200) | Architecture. The Week 14 pilot ended 15/15, so the next design question (whether there's a Week 15+ continuation, and what the network layer owns) is a design question, not code. | One design packet with options for Joe. No scheduling, activation or execution grant. If Joe wants Week 15 coverage, he decides that separately, and it's time-sensitive (games Dec 17–21). |
| F2 | [Ops #88](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/88) D3: canonical TIBER Team deployment boundary, plus how D2's embedded-FORGE freeze gets carried out | Complex design across repos and deployments. The Drift Watch says D2 is chosen but `docs/TIBER_NOW.md` still lists the freeze as pending. | Read-only decision packet with D3 options and a D2 execution checklist. No route, code, deployment or archive changes. FORGE stays non-canonical and undeleted. |

## Opus: difficult implementation and enforcement

| # | Work | Why Opus | Gates |
| --- | --- | --- | --- |
| O1 | [Rookies #317](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/317) + [#318](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/318): finish removing Fantasy Points Data and get `main` green again | Enforcing the Fantasy Points rule across five years of prospect and reconstruction files, a promoted export, pinned hashes and a missing fixture. Mistakes either leave restricted data behind or quietly change grades. One session does both, CI repair first, so each removal is checked against a green suite. Also remove the unreachable `sporq_percentile` branch in `scripts/compute_rookie_alpha.py:1562-1571` that the Drift Watch flagged. | Changes to promoted exports need Joe's approval. Don't recompute or re-promote grades without approval. Draft PR, Codex review, Joe merges. |
| O2 | [Fantasy #444](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/444): promoted Rookie Alpha adapter (fixes [Rookies #314](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/314)) | Contract reconciliation with a moving producer. The PR pins Rookies `f82f28f`, from before #316. It conflicts with `main` (`mergeable_state: dirty`). Missing values must stay missing. | Wait until O1 settles the producer shape. Recheck against the current producer head. Codex re-reviews the new head. |
| O3 | Minimal CI baseline in TIBER-Data, TIBER-Teamstate and Role-and-opportunity-model, the three in-scope repos that have no CI ([Drift Watch Dec 13](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/47), [Teamstate #92](https://github.com/Prometheus-Frameworks/TIBER-Teamstate/issues/92)) | Enforcement work: workflows that run the build and test commands each repo already documents. Includes checking the Role-and-opportunity-model glob in `node --test tests/**/*.test.ts`. | **Only if Joe approves it this week.** Workflow files only. Branch protection, CODEOWNERS and permission changes stay with Joe. Teamstate merges need operator approval. |

## Sonnet: bounded tasks

| # | Work | Why Sonnet |
| --- | --- | --- |
| S1 | [Data #293](https://github.com/Prometheus-Frameworks/TIBER-Data/issues/293): SPORQ-named field and dangling provenance reference in the unpromoted population-census candidate | One candidate artifact plus its schema field. Do it after O1 so the provenance pointer follows where Rookies ends up. The schema edit needs Joe's approval. |
| S2 | Rebase batch: [Fantasy #447](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/447) (dirty since its parent #446 merged), [Fantasy #403](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/403) (dirty, Codex clean at `a27e3b8`), [Research #158](https://github.com/Prometheus-Frameworks/TIBER-Research/pull/158) (dirty, Codex clean at `7952828`) | Mechanical conflict resolution on PRs that are already reviewed. Each new head needs a fresh Codex review. If a conflict turns out to be about meaning rather than text, stop and report. |
| S3 | Stale-PR reconciliation packet (read-only): Fantasy #387/#388 (stack base gone), #395, #377, #406, #409, #411, #421, #326; Rookies #295, #299, #300; Data #277, #278, #281; Role-and-opportunity-model #32; Teamstate #97; Forecast #189; Ops #79; Research #144 (264 files, Week 10 DFS) | An inventory with a fixed shape: current head, base, conflicts, last review head, superseded-by, and a recommended keep, rebase or close for each. Joe decides. No closing or pushing. |
| S4 | Closure reconciliation (read-only, with proposed closing comments): Fantasy #413 (#414 and #449 merged); Fantasy #423 (the TIBER MCP already has a ROS schedule-strength tool, so check whether it's done); Ops #105 (partly covered by #106); Ops #100 (paused Nov 14); Ops #102 (root cause confirmed, but the routine prompt fix isn't recorded as applied); Research matchup-preview issues for Weeks 8–12 (#71–#75, #99–#114, #130–#157, #168–#187) | Checking evidence against fixed questions. Joe or the owning thread closes issues. The agent drafts the comments only. |
| S5 | [Role-and-opportunity-model #35](https://github.com/Prometheus-Frameworks/Role-and-opportunity-model/issues/35) (README is missing `RoleOpportunityProfileV0` and three routes) + [#31](https://github.com/Prometheus-Frameworks/Role-and-opportunity-model/issues/31) (a contract doc cites a TIBER-Data SHA that doesn't exist) | Docs only, one repo, specific lines. Fix the SHA only from verifiable history. If it can't be recovered, say so rather than guessing. |
| S6 | TIBER-Fantasy `docs/architecture/TIBER_FANTASY_MODULE_CLASSIFICATION_AUDIT.md`: the "last updated 2026-03-20" header is stale, and it lists `server/services/ovrService.ts`, which no longer exists (Drift Watch item 3) | Docs only. Correct the facts and change no classifications. `CLAUDE.md` makes this file required reading before legacy changes, so its accuracy matters. |
| S7 | [Rookies #310](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/310): an unsupported clause in one 2026 prospect `evidence_summary` | One record. Remove the unsourced claim, or mark it as missing a source. Don't invent a source. Do it after O1 to avoid conflicts in the same files. |

## Codex: independent review targets

Review the current API head, not SHAs quoted in PR bodies.

1. **This board PR.** Look for wrong routing, missing work and scope creep (Joe's December 11 ask).
2. [Fantasy #439](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/439) TIBER Now refresh. The last clean review was on `0c0dc3e`, and the head is now `6f450a0`.
3. [Ops #111](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/111), human-understanding note. Draft, no review yet.
4. New heads from S2 and O2, once pushed.
5. The O1 PR, once opened. Check specifically that no Fantasy Points value or citation survives and that no grade changes without being flagged.
6. [Fantasy #395](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/395) ESE-0. Only if Joe decides to keep it after S3.

## Joe: decisions only the operator can make

1. **Merge this board**, or change it. That's what dispatches the items above.
2. **O3 CI baseline:** approve this week or park it. Branch protection and CODEOWNERS stay a separate decision ([Teamstate #92](https://github.com/Prometheus-Frameworks/TIBER-Teamstate/issues/92), [Ops #17](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/17)).
3. **Role-and-opportunity-model #30 and Teamstate #96** (Week 3 binding preparation). Both are Codex-clean at their current heads and both say "keep unmerged; real input gated". Decide whether to keep them parked, merge the preparation only, or close them. Teamstate #96's body still names head `cee7f3d`, but the actual head is `9153a7f`.
4. **Ready PRs:** [Research #163](https://github.com/Prometheus-Frameworks/TIBER-Research/pull/163) (Wallace Week 11 study, clean) and, after S2, Fantasy #447, #403 and Research #158.
5. **[Ops #109](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/109)** (PROPOSED/INACTIVE): whether to pin Role-and-opportunity-model's TIBER-Data consumption by digest. If yes, it's an Opus item for a later board.
6. **[Ops #22](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/22) authority-evidence gap** raised by the Dec 13 Drift Watch: confirm that receipts exist for the Dec 10–13 pre-merge and execution records.
7. **Research #200 Week 15 continuation:** yes or no, before F1 takes shape.
8. **Ops #102:** apply the routine-prompt fix (post with `--input` or `-F body=@file`, not `-f body=@file`). Routine configuration is yours to change.

## Joe-led research (not routed)

These are live Research threads that Joe drives week to week: player and team studies (#45, #54,
#116, #124, #167, #169, #190, #194 and others), the Week 15–17 WR shortlist
[#205](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/205) (with a Week 14 chart
review due today), and the #203 notebook. They aren't routed to a model here. Any agent draft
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
   across several repositories and doesn't name a single lane. Joe should either name one lane
   here, or confirm the routing board replaces the one-lane rule.
2. **[Ops #83](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/83)** describes a
   Claude → Grok Steward → Codex handoff, with ChatGPT/Codex as coordinator (option B) and a
   machine-readable task record. The December 11 process has Claude build the board and track
   what's done, Codex review it, and no Grok role. #83's terminal state
   (`requires_more_design`, U1–U5) hasn't been updated for that.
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
