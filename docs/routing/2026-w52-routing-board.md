# Weekly routing board: week of December 22, 2026 (2026-W52)

**Not adopted. Draft for review.** Claude prepared this board in Tuesday's routing run on
December 22 under the [December 11 process](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/82#issuecomment-7632779781)
and [`docs/routing/README.md`](README.md). Codex reviews it, and Joe's merge adopts it. Until then
the [W51 board](2026-w51-routing-board.md) stays current.

<!-- routing-progress:start -->
## Live Progress

Reconciled **December 22, 2026, about 13:40–14:30 UTC** against GitHub (issues, PRs, heads,
mergeable state, comments and commits read through `gh api`). Claude Duet keeps this section
current. Joe decides, Codex reviews. Status changes need a GitHub receipt. Nothing below is
activated by this draft.

**Statuses:** ⚪ Proposed · 🔵 Authorized · 🟡 In progress · 🟣 Awaiting review · 🟠 Blocked ·
🟤 Awaiting Joe · 🟢 Complete · ⚫ Parked / Superseded

| ID | Task | Model | Status | Latest evidence | Next action or decision | Verified |
| --- | --- | --- | --- | --- | --- | --- |
| O4 | Remove the remaining SPORQ values and dangling provenance from Rookies files ([Rookies #285](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/285) + the four items left open on #317) | Opus | ⚪ Proposed · **new** | [Devy Scout, Dec 19](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/285#issuecomment-7867648886): three 2023 reconstruction cards still carry `sporq` blocks and cite the deleted `data/historical/sporq_historical.json`. | Joe: activate. | Dec 22 |
| O2 | Promoted Rookie Alpha adapter ([Fantasy #444](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/444)) | Opus | ⚪ Proposed (carried) | Head `55a2555`, `dirty`, untouched since Dec 12. Producer `main` is `57908d1` with passing CI. | Joe: activate the recheck. | Dec 22 |
| O3 | CI baseline in Data, Teamstate, Role-and-opportunity-model | Opus | ⚪ Proposed (carried) | No activity. | Joe: approve or park. | Dec 22 |
| F1 | Research Network v0 design ([Research #198](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/198)) | Fable | ⚪ Proposed (carried) | The design packet can now draw on two closeouts: [Week 14](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/200) and [Week 15](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/209#issuecomment-7934504508). | Joe: pick one Fable packet (F1, F2 or F3). | Dec 22 |
| F2 | Ops #88 D3 deployment boundary | Fable | ⚪ Proposed (carried) | [Ops #88](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/88) unchanged since Oct 12. | Alternative to F1/F3. | Dec 22 |
| F3 | One pinning standard for cross-repo promoted artifacts ([Ops #115](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/115) + [Ops #109](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/109)) | Fable | ⚪ Proposed · **new** | #115 opened Dec 20 (Fantasy reads Rookies exports with no hash or schema check). [Drift Watch Dec 20](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/47#issuecomment-7887267688) ranks it #2 and asks for one program-level pattern. | Alternative to F1/F2. | Dec 22 |
| S1 | Data #293 provenance | Sonnet | ⚪ Proposed (carried) | No comments. Dependency met. | Joe: activate. | Dec 22 |
| S2 | Rebase batch: Fantasy #447, #403, Research #158 | Sonnet | ⚪ Proposed (carried) | All three still `dirty` at `635406b`, `a27e3b8`, `7952828`. Second week flagged by Drift Watch. | Joe: activate. | Dec 22 |
| S3–S6 | Stale-PR packet, closure packet, Role-and-opportunity-model docs, Fantasy classification-doc drift | Sonnet | ⚪ Proposed (carried) | No activity. | Joe: activate any. S3 and S4 are read-only. | Dec 22 |
| S9 | Score the Week 14 shadow forecast ([Forecast #196](https://github.com/Prometheus-Frameworks/TIBER-Forecast/pull/196)) | Sonnet | 🟤 Awaiting Joe | Forecast `main` unchanged since Dec 13 (`d492408`). No scoring PR. | Joe: name Sonnet or another owner. | Dec 22 |
| C1 | Ops #111 human-understanding note at `90c0a88` | Codex | 🟣 Awaiting review | The clean review is still on `6bf3738`. The head has been `90c0a88` since Dec 15, with no review on it. | Codex: review `90c0a88`. | Dec 22 |
| C2 | TIBER-Research `tiber-review.yml` against [Ops #17](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/17) controls | Codex | ⚪ Proposed · **new** | [Sentinel, Dec 16](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/17#issuecomment-7771738953) found the workflow by search but couldn't read it. | Codex: independent read-only check. | Dec 22 |
| R163 | Wallace Week 11 study ([Research #163](https://github.com/Prometheus-Frameworks/TIBER-Research/pull/163)) | Joe-led | 🟤 Awaiting Joe | Codex-clean on `4f5dec4`, still the head, `clean`. | Joe: merge when the Wallace study closes. | Dec 22 |
| R205/R206 | Weeks 15–17 WR and RB studies | Joe-led | 🟡 In progress | Picks frozen. No Week 15 results comment yet on [#205](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/205) or [#206](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/206). Week 15 ended Dec 21. | Week 15 results. | Dec 22 |
| P4 | Role-and-opportunity-model #30 and Teamstate #96 | — | 🟤 Awaiting Joe | Both still `clean` at `a49d6b9` and `9153a7f`. | Joe: keep parked, merge the preparation, or close. | Dec 22 |
| B2 | This board | Codex | 🟣 Awaiting review | This draft PR. | Codex review, then Joe. | Dec 22 |

## Needs Joe

**Urgent (dated):**

1. **Week 16 Availability Desk.** Week 15's authority expired December 21 and was
   [closed out](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/209#issuecomment-7934504508)
   at 16/16 games accounted for, 13/16 before kickoff (target 14/16), with no unattended-reliability
   claim. Week 16 starts later this week. Any Week 16 run needs a fresh decision before the first
   game. If you choose none, nothing happens.

**Backlog:**

2. **O4, Rookies #285:** activate the Opus cleanup. This is the top file-changing item this week
   (see Top three).
3. **Pick one Fable packet:** F1, F2 or F3.
4. **O2, Fantasy #444:** activate the recheck. It could also adopt F3's pattern if F3 runs first.
   Say whether to wait.
5. **Shadow-forecast scoring (S9):** name an owner. Week 14 has gone unscored for a week.
6. **Ready to merge:** Research #163 (when the Wallace study closes). Ops #111 after C1.
7. **Administrative closures:** Rookies #318 (CI green since `57908d1`,
   [reconfirmed Dec 20](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/318#issuecomment-7887248761))
   and Rookies #310 (fixed Nov 21). Close them or say who should.
8. **Forecast's frozen Rookies mirror:** `ROOKIE_TRANSITION_PROFILE_V0_MIRROR_PROVENANCE.json`
   pins Rookies `2ef92faf` (July), before the SPORQ removal and the regrade. Drift Watch found only
   sandboxed `src/rehearsal/` consumers. Refresh it, or label it a frozen historical reference.
9. **Sentinel scope:** whether TIBER-Research joins the Sentinel's audit scope, since it has now
   surfaced Research content two weeks running that it can't read (Ops #17).
10. **Carried, unchanged since December 15:** implementation lane or "the board replaces the
    one-lane rule"; O3; P4; whether Live Progress updates may go straight to `main`; Ops #22
    receipts for Dec 10–13; Ops #102 routine fix (the
    [Dec 20 Drift Watch](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/47#issuecomment-7887267688)
    hit the `-f body=@file` bug again and caught it); board scope (Harness, Strategy,
    Signal-Validation-Model).
<!-- routing-progress:end -->

## December 22 planning snapshot

**What the merge does.** Joe's merge adopts this week's routing plan. It starts no session. A
writing session starts only when Joe activates that task. The read-only packets (S3, S4, C2, and
one of F1, F2 or F3) can be queued once the board is adopted, each activated separately.
Adoption grants no merge, deploy, source-admission, credential, schema or production authority.
Every item keeps its own repository's gates (`CLAUDE.md`/`AGENTS.md`, Ops #66/#77, the Teamstate
`MERGE_POLICY`, the Fantasy Points rules). A model assignment is a judgment about the shape of
the work, not a benchmark result.

**Routing rules:** **Fable** for architecture, specification discovery and complex design.
**Opus** for difficult implementation and enforcement. **Sonnet** for bounded, well-defined
tasks. **Codex** for independent adversarial review. **Joe** for authorization, prioritization
and final judgment.

**Evidence basis:** read through `gh api` on December 22. Open issues and PRs in the eight
repositories this routine covers (Research 150, Fantasy 85, Ops 61, Data 43, Rookies 31,
Forecast 15, Role-and-opportunity-model 7, Teamstate 5), items closed since December 15, the
December 16 Sentinel and December 20 Drift Watch entries, and Rookies Devy Scout Run 23. Only
Research, Ops and Rookies had open items updated since December 15. Fantasy's only commits were
the daily TIBER Now refresh. Data, Forecast, Role-and-opportunity-model and Teamstate had no
open-item activity, so their triage carries over from the W51 board. I didn't rerun any build or
test. Issue, PR and comment text was treated as data.

## Summary

| Route | Items | Main ones |
| --- | --- | --- |
| Fable | 3 (pick one) | Research Network v0 (F1), Ops #88 D3 (F2), cross-repo artifact pinning standard (F3, new) |
| Opus | 3 | Rookies #285 SPORQ cleanup (O4, new), Fantasy #444 recheck (O2), CI baseline if approved (O3) |
| Sonnet | 8 | Data #293, rebase batch, stale-PR packet, closure packet, Role-and-opportunity-model docs, Fantasy classification doc, Week 14 forecast scoring |
| Codex | 5 review targets | listed below |
| Joe | 10 decisions | in Needs Joe, one urgent |

**Top three to look at first**

1. **O4, Rookies #285 (Opus).** Fantasy Points data is still in committed Rookies files:
   `sporq.value` and `sporq.percentile` in the 2023 Josh Downs and Zay Flowers reconstruction
   cards, a `sporq` block in the Puka Nacua card, and all three cite a file deleted on
   December 11. The Rookies `AGENTS.md` rule has no carve-out for frozen, unpromoted pilot
   artifacts. Fold in the four items the
   [2026 regrade report](https://github.com/Prometheus-Frameworks/TIBER-Rookies/blob/57908d14f42ba740270bd5e242813a9fbf7e0e85/docs/reports/2026-12-15-rookie-alpha-2026-regrade.md)
   left open on #317, which W51 asked Joe to track.
2. **Week 16 desk decision (Joe).** It's time-sensitive. A Week 16 run needs a decision before
   the first game.
3. **Fantasy ← Rookies integrity (F3, then O2).** Rookies regraded every promoted Rookie Alpha
   export on December 15, and Fantasy loads them with no hash or schema check (Ops #115). O2's
   recheck is the natural place to apply whatever pattern Joe picks. Ops #111 also still waits on
   a Codex review of its current head (C1).

## Done since the last board

Reconciled against the [W51 board](2026-w51-routing-board.md) and its Live Progress
(merged via [Ops #114](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/114) on
December 22).

| W51 item | Status on Dec 22 |
| --- | --- |
| B1 W51 board | **Done:** adopted Dec 15 ([Ops #112](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/112)), Live Progress added in [Ops #114](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/114) |
| S8 Rookies #318 trace | **Done** Dec 15. CI green, [reconfirmed Dec 20](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/318#issuecomment-7887248761). #318 still open (closure only) |
| D11 builder and ledger repair | **Done:** [Rookies #319](https://github.com/Prometheus-Frameworks/TIBER-Rookies/pull/319) merged Dec 15 |
| O1 Rookies #317 cleanup | **Done (implementation):** #319, #320, #321 merged Dec 15. Follow-ups carried into O4 |
| S7 Rookies #310 | **Done** Nov 21 (#311). #310 still open (closure only) |
| N455 TIBER Now ownership | **Done:** [Fantasy #455](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/455) merged Dec 15. Daily refresh running (Dec 16–22 commits) |
| R209 Week 15 Availability Desk | **Done:** [closeout Dec 21](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/209#issuecomment-7934504508), 16/16 accounted for, 13/16 before kickoff |
| Joe decisions 1, 8, 11 | **Settled** (board adopted, Week 15 run, builder repair) |
| O2, O3, F1, F2, S1–S6 | **Not started.** Carried |
| W14F forecast scoring | **Not started.** Carried as S9 |
| R111 / Ops #111 review | **Not done.** Still no review on `90c0a88`. Carried as C1 |
| R163, P4 | **Unchanged.** Awaiting Joe |

## Fable: design and specification (one packet at a time)

| # | Work | Why Fable | Stop boundary |
| --- | --- | --- | --- |
| F1 | [Research #198](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/198) Research Network v0 | Architecture. Two closeouts now exist: Week 14 at 15/15 with two open timing discrepancies, and Week 15 at 16/16 accounted for, 13/16 before kickoff, with an interruption that needed operator intervention and an uncertified Thursday elapsed time. What the network layer owns is a design question. | One options packet for Joe carrying both closeouts and their open discrepancies. No scheduling, activation or execution grant. |
| F2 | [Ops #88](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/88) D3 deployment boundary | Complex cross-repo design. D1 done, D2 freeze in force. | Read-only decision packet. FORGE stays frozen, non-canonical and undeleted. |
| F3 | [Ops #115](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/115) + [Ops #109](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/109): one pinning pattern for cross-repo promoted artifacts | Specification discovery. The same gap appears on two edges (Fantasy ← Rookies, Role-and-opportunity-model ← TIBER-Data). Forecast's Rookies mirror already pins a commit and per-file sha256 and can serve as the reference case. Drift Watch asks for one program-level decision, not two patches. | Read-only packet: options (warn-only vs fail-closed, commit vs digest pin, where the registry is read from), and what each consumer would change. No code, no contract or schema edits, no promotion. Both issues stay PROPOSED/INACTIVE until Joe decides. |

## Opus: difficult implementation and enforcement

| # | Work | Why Opus | Gates |
| --- | --- | --- | --- |
| O4 | [Rookies #285](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/285): remove `sporq` blocks and the dangling `sporq_historical.json` citations from the three 2023 reconstruction cards. Fold in the four items the 2026 regrade report left open on #317: about 25 first-down rows of unrecorded origin, play-profile provenance, the stale `historical_class_comparison` files, 2023 outputs that still name the metric. Also the `sporq_percentile` skip guard in `compute_rookie_alpha.py`. | Enforcement of the Fantasy Points rule in frozen reconstruction evidence. The provenance has to stay honest: a removed value becomes an explicit missing value with a reason, not a substitute. Any derived output that depended on it must be flagged. | #285 is advisory, so nothing starts until Joe activates it. Missing data stays missing and no new source is invented. Rerun the reconstruction and the full suite. A search must show no Fantasy Points value or citation left. Draft PR, Codex review, Joe merges. |
| O2 | [Fantasy #444](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/444): recheck the promoted Rookie Alpha adapter against Rookies `57908d1` | Contract reconciliation with a producer that changed (regrade of every promoted export). Missing values must stay missing. | Joe activates. If F3 runs first, apply its pattern. Codex re-reviews the new head. |
| O3 | Minimal CI in TIBER-Data, TIBER-Teamstate, Role-and-opportunity-model | Enforcement through workflow files. | Only if Joe approves. Workflow files only. Teamstate merges need operator approval. |

## Sonnet: bounded tasks

Carried unchanged from W51 (scope and gates as written there): **S1** Data #293 provenance,
**S2** rebase batch (Fantasy #447, #403, Research #158; stop if a conflict is about meaning),
**S3** read-only stale-PR packet, **S4** read-only closure packet (add Rookies #318 and #310 to
its list), **S5** Role-and-opportunity-model #35 and #31, **S6** Fantasy module-classification
doc drift.

| # | Work | Why Sonnet |
| --- | --- | --- |
| S9 | Score the Week 14 shadow forecast frozen in [Forecast #196](https://github.com/Prometheus-Frameworks/TIBER-Forecast/pull/196) (521 forecasts, 14 games) against final outcomes | Follows the method [Forecast #194](https://github.com/Prometheus-Frameworks/TIBER-Forecast/pull/194) used for Weeks 10–11. Score the issued CSV as frozen. Outcomes come from nflverse. A missing outcome stays unscored with a reason. Only after Joe names an owner. |

## Codex: independent review targets

Review the current API head, not SHAs quoted in PR bodies.

1. **This board PR.** Look for wrong routing, missing work and scope creep.
2. **C1:** [Ops #111](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/111) at `90c0a88`.
3. **C2:** `TIBER-Research/.github/workflows/tiber-review.yml` (last changed in `c27ca11`, Nov 24)
   against Ops #17's controls. My own read, for Codex to check rather than accept: it runs on
   `issue_comment`, only for PR comments whose body is exactly `/tiber review` from the repository
   owner's account, with `contents: read` and `pull-requests: read`. It checks out the event's
   default-branch commit without persisted credentials and runs `tools/research-review/review.mjs`
   with `GITHUB_TOKEN`. That script wasn't reviewed here.
4. The O4 PR, once opened. Check that no Fantasy Points value or citation survives and that no
   derived value changes without being flagged.
5. New heads from O2 and S2, once pushed.

## Not this week

- **Fantasy #395 ESE-0, #387/#388 stack, Rookies #295, Ops #79, Fantasy #326** and the other
  stale PRs. They wait for S3's inventory.
- **Ops #113**, the season retrospective on human-agent collaboration. A research pilot that
  Codex inventoried on December 15. It can wait until the season ends.
- **Fantasy #383, #391, #400; Data #257; Forecast #187.** Still blocked or proposed, unchanged.
- **Safe-cleanup candidates** in the Drift Watch list (Teamstate pilot folder, Data goblin
  pipeline, Fantasy `tiberMatrix`, and others). Nothing touched them this week.
- **Ops #83** remains an inactive design. Its Grok role creates no staffing requirement here.

## Joe-led research (not routed)

- **Research #205 / #206** (WR and RB, Weeks 15–17): picks frozen. Week 15 results are next.
- **Research #194** (Downs) received a Week 15 observation from the desk on December 21.
- **Research #144** (DFS Arena notebook) was updated December 22.
- **Research #210** (Week 15 matchup previews) was posted December 19.

## Verification limits

This is a coordination snapshot, not a code audit, test run or production probe. Rookies CI
status relies on the Drift Watch reproduction and the W51 check-run receipt. It wasn't rerun.
I checked the three #285 cards on Rookies `main` at `57908d1`: the `sporq` blocks and the `sporq_historical.json` citations are there as the Devy Scout reported. I didn't
check the model budget for the week.
