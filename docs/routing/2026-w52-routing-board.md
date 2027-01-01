# Weekly routing board: week of December 22, 2026 (2026-W52)

**Not adopted. Draft for review.** Claude prepared this board in Tuesday's routing run on
December 22 under the [December 11 process](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/82#issuecomment-7632779781)
and [`docs/routing/README.md`](README.md). Codex reviews it, and Joe's merge adopts it. Until then
the [W51 board](2026-w51-routing-board.md) stays current. **Revised December 24** after Codex's
review of the first draft: the planning sections below carry that review's corrections and are
marked where they changed.

<!-- routing-progress:start -->
## Live Progress

Reconciled **January 1, 2027, about 12:06–12:09 UTC** against GitHub (issues, PRs, heads,
mergeable state, reviews, CI and comments read through `gh api`). Joe merged this board on
December 25 at 05:19 UTC ([Ops #116](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/116)), which adopts it under the
[routing process](README.md). The "Not adopted" note at the top of the file predates that merge.
This update also carries in points from the
[Codex advisory review of `85ed946`](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/116#pullrequestreview-6500922144).
Claude Duet keeps this section current. Joe decides, Codex reviews. Status changes need a GitHub
receipt. Adoption activates nothing below.

**Statuses:** ⚪ Proposed · 🔵 Authorized · 🟡 In progress · 🟣 Awaiting review · 🟠 Blocked ·
🟤 Awaiting Joe · 🟢 Complete · ⚫ Parked / Superseded

| ID | Task | Model | Status | Latest evidence | Next action or decision | Verified |
| --- | --- | --- | --- | --- | --- | --- |
| O4 | Dec 19 remediation slice of [Rookies #285](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/285): remove the `sporq` values and dangling provenance from three 2023 reconstruction cards | Opus | ⚪ Proposed · **new** | [Devy Scout, Dec 19](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/285#issuecomment-7867648886). Codex verified two numeric `sporq` entries and one null entry, all three citing the deleted `data/historical/sporq_historical.json`. [Devy Scout, Dec 26](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/278#issuecomment-8093820721) found all three cards unchanged on `main` at `74df186`. | Joe: activate. Gated on a logged re-freeze (see the Opus section). The five original #285 defects stay open. | Jan 1 |
| O1F | The four follow-ups the [2026 regrade report](https://github.com/Prometheus-Frameworks/TIBER-Rookies/blob/57908d14f42ba740270bd5e242813a9fbf7e0e85/docs/reports/2026-12-15-rookie-alpha-2026-regrade.md) left open on the closed [Rookies #317](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/317) | — | 🟤 Awaiting Joe | Joe decided on Dec 24 to track them separately from #285, as the Codex review asked, so an O4 card fix can't close them. No tracking issue exists yet. | Joe: open the tracking issue, or name who opens it. | Jan 1 |
| O2 | Promoted Rookie Alpha adapter ([Fantasy #444](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/444)) | Opus | ⚪ Proposed (carried) | Head `55a2555`, `dirty`, untouched since Dec 12. Rookies `main` is now `74df186` (Dec 22); the only change since `57908d1` is #322's documentation. | Joe: activate the [Rookies #314](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/314) recheck against current Rookies `main`. It doesn't wait for F3. | Jan 1 |
| O3 | CI baseline in Data, Teamstate, Role-and-opportunity-model | Opus | ⚪ Proposed (carried) | No activity. | Joe: approve or park. | Jan 1 |
| F1 | Research Network v0 design ([Research #198](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/198)) | Fable | ⚪ Proposed (carried) | The design packet can draw on earlier closeouts: [Week 14](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/200) and [Week 15](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/209#issuecomment-7934504508). The [Week 16 closeout](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/213#issuecomment-8171857553) makes a third (R213). | Joe: pick one Fable packet (F1, F2 or F3). | Jan 1 |
| F2 | Ops #88 D3 deployment boundary | Fable | ⚪ Proposed (carried) | [Ops #88](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/88) unchanged since Oct 12. | Alternative to F1/F3. | Jan 1 |
| F3 | One pinning standard for cross-repo promoted artifacts ([Ops #115](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/115) + [Ops #109](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/109)) | Fable | ⚪ Proposed · **new** | #115 opened Dec 20 (Fantasy reads Rookies exports with no hash or schema check). [Drift Watch Dec 27](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/47#issuecomment-8120981815) ranks both together at #2 again. Both issues are still labelled proposed and inactive. A warn-only pilot on the Fantasy ← Rookies edge is now open (F457 row). | Alternative to F1/F2. F3 delivers options only. It should compare the F457 pilot with #115 and treat #109's live API compatibility separately, since a file digest can't establish it. | Jan 1 |
| S1 | Data #293 provenance | Sonnet | ⚪ Proposed (carried) | No comments. Dependency met. | Joe: activate. | Jan 1 |
| S2 | Rebase batch: Fantasy #447, #403, Research #158 | Sonnet | ⚪ Proposed (carried) | All three still `dirty` at `635406b`, `a27e3b8`, `7952828`. Untouched since Dec 12–13. | Joe: activate. | Jan 1 |
| S3–S6 | Stale-PR packet, closure packet, Role-and-opportunity-model docs, Fantasy classification-doc drift | Sonnet | ⚪ Proposed (carried) | No activity. | Joe: activate any. S3 and S4 are read-only. S3 should leave out [Research #144](https://github.com/Prometheus-Frameworks/TIBER-Research/pull/144), the weekly lineup notebook, which gets commits every day. | Jan 1 |
| S9 | Week 14 shadow-forecast scoring, readiness check first ([Forecast #196](https://github.com/Prometheus-Frameworks/TIBER-Forecast/pull/196)) | Sonnet | 🟤 Awaiting Joe | Forecast `main` unchanged since #196 merged Dec 13 (`d492408`). No scoring PR or receipt. The [#194 scorer](https://github.com/Prometheus-Frameworks/TIBER-Forecast/blob/d492408dec3e35230460354620a4e78a0c3125a4/sandbox/scoring/score.py#L26-L57) supports Weeks 10 and 11 only. Week 12's 581 forecasts ([Forecast #193](https://github.com/Prometheus-Frameworks/TIBER-Forecast/pull/193)) have no scoring receipt either. | Joe: name an owner for the readiness check (see the Sonnet section). | Jan 1 |
| C1 | Ops #111 human-understanding note at `90c0a88` | Codex | 🟣 Awaiting review | The clean review is still on `6bf3738`. The head has been `90c0a88` since Dec 15, with no review on it. | Codex: review `90c0a88`. | Jan 1 |
| C2 | TIBER-Research `tiber-review.yml` against [Ops #17](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/17) controls | Codex | ⚪ Proposed · **new** | [Sentinel, Dec 16](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/17#issuecomment-7771738953) found the workflow by search but couldn't read it. The [Dec 30 run](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/41#issuecomment-8221868939) reports it still unread, a third week. | Codex: independent read-only check. | Jan 1 |
| C3 | Independent conformance review of [Fantasy #395](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/395) (ESE-0), carried from the [Ops #82](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/82) review queue | Codex | 🟣 Awaiting review (carried) | Draft, head `22202f5`, unchanged since Sep 18. Only the [review request](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/395#issuecomment-5735599662) exists. **Contradiction:** [Core Build failed](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/actions/runs/35091136959) on `22202f5`, while the [validation receipt](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/issues/392#issuecomment-5696862796) reports a passing build of the same head on a fork. The upstream run lists no jobs, and the receipt says it was waiting for fork approval, so it may never have built anything. | Codex: review `22202f5` and settle whether upstream CI needs a run, or Joe defers it explicitly. S3 can inventory the PR but doesn't replace this review. No new implementation lane, O4 included, opens over it. | Jan 1 |
| R163 | Wallace Week 11 study ([Research #163](https://github.com/Prometheus-Frameworks/TIBER-Research/pull/163)) | Joe-led | 🟤 Awaiting Joe | Codex-clean on `4f5dec4`, still the head, `clean`. | Joe: merge when the Wallace study closes. | Jan 1 |
| R205 | Weeks 15–17 WR study ([Research #205](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/205)) | Joe-led | 🟡 In progress | [Week 16 results](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/205#issuecomment-8199537801) posted Dec 29: four of the seven picks met the scoring mark and four met the role mark. Through two weeks, three have passed scoring. | Week 17 results, then the final verdicts. | Jan 1 |
| R206 | Weeks 15–17 RB study ([Research #206](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/206)) | Joe-led | 🟡 In progress | [Week 16 results](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/206#issuecomment-8198627743) posted Dec 29: three of the seven picks met the scoring mark and four met the role mark. Through two weeks, three have passed scoring. | Week 17 results, then the final verdicts. | Jan 1 |
| R212 | Goal-line and receiving roles for 2027 RBs ([Research #212](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/212)) | — | 🟡 In progress · **new** | Tracks eight backs over Weeks 16–18 ([kickoff, Dec 24](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/212#issuecomment-8043314497)). The [Week 16 review](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/212#issuecomment-8198696545) posted Dec 29 with all eight team games final. This row was missing until now. | Week 17 review, then Week 18. | Jan 1 |
| R213 | Week 16 Availability Desk ([Research #213](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/213)) | ChatGPT | 🟢 Complete | [Closeout](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/213#issuecomment-8171857553) posted Dec 29 at 02:34 UTC. It reports both teams verified, published and read back before T−15 in 16 of 16 games (target 14), including all six Sunday early games. All four practice checks ran and six of 12 handoffs were used. The last game was [NYG–DET](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/213#issuecomment-8169663030). No independent review found. | None for the run. Its authority ended Dec 28 at 10 p.m. Toronto time. Week 17 has its own authorization and ledger (R224). The closeout leaves a gap of about 100 seconds in Thursday's HOU–PHI second pass unexplained, along with the Week 14 and 15 timing questions. #213 is still open. | Jan 1 |
| R224 | Week 17 Availability Desk ([Research #224](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/224)) | ChatGPT | 🟡 In progress · **new** | The [activation receipt](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/224#issuecomment-8268177760) says Joe authorized it in chat on Dec 31, with 19 checks scheduled. One of 16 games is done: [both Baltimore–Cincinnati lists](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/224#issuecomment-8269464281) were verified, published and read back before T−15. One of four [practice checks](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/224#issuecomment-8270760982) has run, with two of 12 handoffs used: [#45](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/45#issuecomment-8270751500) (Brian Thomas Jr. out) and [#194](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/194#issuecomment-8270756436) (Xavier Worthy out). | Practice checks Jan 1 at 5:30 and 9 p.m. Toronto time, then two games Jan 2. Final accounting is Jan 4 at 9:30 p.m., and authority ends at 10 p.m. with no renewal. | Jan 1 |
| R217 | Week 16 matchup previews ([Research #217](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/217)) | — | 🟢 Complete | Opened Dec 26 with 12 of 12 previews posted, Saturday through Monday. No independent review found, and the thread doesn't name the model. | None. Later corrections go in dated replies on #217. | Jan 1 |
| R225 | Week 17 matchup previews ([Research #225](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/225)) | — | 🟢 Complete · **new** | Opened Dec 31 with 16 of 16 previews posted, Thursday through Monday. No independent review found, and the thread doesn't name the model. | None. Later news goes in dated replies on #225. | Jan 1 |
| R218 | Best-ball drafter styles study ([Research #218](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/218)) | — | 🟡 In progress · **new** | Opened Dec 27, with [first results](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/218#issuecomment-8134228187) posted Dec 28 UTC. An account's own history beat a two-group average on later stacking and reaching, and no fixed set of drafter types was established. The post calls these results exploratory. No independent review found, and the thread doesn't name the model. | The held-out next-pick and turn-survival tests. Offline research only, with no change to the running Arena. | Jan 1 |
| R219 | Drafting with an AI agent, companion to R218 ([Research #219](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/219)) | — | ⚪ Proposed · **new** | Opened Dec 29. It proposes a spring 2027 dynasty startup pilot and offline replays of draft rooms with different shares of agents. A [design note on delegating judgment](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/219#issuecomment-8175591094) followed the same day. No results yet, no independent review found, and the thread doesn't name the model. | Review of the design. Nothing is scheduled before spring 2027. | Jan 1 |
| R221 | Woody Marks Week 17 case study ([Research #221](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/221)) | — | 🟡 In progress · **new** | Opened Dec 30 UTC with a pregame call on Houston's backfield. Author-checked only. Marks [did not practice Thursday](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/224#issuecomment-8270746512). | Grade it after Houston at Green Bay on Jan 4. | Jan 1 |
| R222 | Cornerback shadow-coverage film study, case 01 ([Research #222](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/222)) | — | 🟡 In progress · **new** | Opened Dec 30 with 33 Tampa Bay–Atlanta plays listed. No routes have been graded. | Film review of the 33 plays, then New Orleans at Atlanta on Jan 3. | Jan 1 |
| R223 | Jeremiyah Love in three-receiver and three-tight-end sets ([Research #223](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/223)) | — | 🟡 In progress · **new** | Opened Dec 31. It lists all 89 of Love's carries through Week 16 and 56 by Tyler Allgeier in the same games. No personnel or first-contact data yet. Author-checked only. | Tag the personnel on each carry, then add Weeks 17 and 18 separately. | Jan 1 |
| R211 | 2027 WR board, first Research-to-Rookies handoff ([Research #211](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/211), [Rookies #322](https://github.com/Prometheus-Frameworks/TIBER-Rookies/pull/322)) | Codex | 🟢 Complete (first handoff) | #322 merged Dec 22 ([Codex clean `ae0e559`](https://github.com/Prometheus-Frameworks/TIBER-Rookies/pull/322#issuecomment-7964317574)). #211 stays open for the four player reviews. The first has started: Joe's [Jeremiah Smith target review](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/211#issuecomment-8164619684) of the Nebraska game and its [rewatch notes](https://github.com/Prometheus-Frameworks/TIBER-Research/issues/211#issuecomment-8166046378) were posted Dec 28, with no grade or rank. | A second reader for the Smith review, then the Harris comparison. The manual checkpoint listed for Dec 25 has no separate receipt, and the Dec 28 posts don't mention it. | Jan 1 |
| R323 | Reader for the Dec 22 prospect board ([Rookies #323](https://github.com/Prometheus-Frameworks/TIBER-Rookies/pull/323)) | Codex | 🟤 Awaiting Joe | Out of draft Dec 25 at `787fd3a`, `clean`. [Codex review with no findings](https://github.com/Prometheus-Frameworks/TIBER-Rookies/pull/323#issuecomment-8056976090) on that head, [CI passed](https://github.com/Prometheus-Frameworks/TIBER-Rookies/actions/runs/51221219648/job/158211483296). | Joe: merge or hold. | Jan 1 |
| R324 | 2027 WR film queue and staged discovery refresh ([Rookies #324](https://github.com/Prometheus-Frameworks/TIBER-Rookies/pull/324)) | Codex | 🟡 In progress · **new** | Draft opened Dec 24 at `4e92c09`, `clean`, [CI passed](https://github.com/Prometheus-Frameworks/TIBER-Rookies/actions/runs/51663632055/job/159698659127). No review yet. The PR reports that the live discovery refresh failed with HTTP 401, so the November 11 pool stands. Separate from #323. | Independent review once it leaves draft. The refresh waits on an authenticated run. | Jan 1 |
| R325 | WR college production and development, 2027 watchlist and 2026 archive ([Rookies #325](https://github.com/Prometheus-Frameworks/TIBER-Rookies/pull/325)) | Codex | 🟣 Awaiting review · **new** | Opened Dec 28 at `251aa59`, which [Codex reviewed with no findings](https://github.com/Prometheus-Frameworks/TIBER-Rookies/pull/325#issuecomment-8168585954). The head moved to `9279cf3` on Dec 29 and has no review. `clean`, [CI passed](https://github.com/Prometheus-Frameworks/TIBER-Rookies/actions/runs/52414408155/job/162134175340). The PR adds files only and produces no grades. | Codex: review `9279cf3`. Then Joe: merge or hold. | Jan 1 |
| R326 | WR histories for the 2023–25 classes ([Rookies #326](https://github.com/Prometheus-Frameworks/TIBER-Rookies/pull/326)) | Codex | 🟡 In progress · **new** | Draft opened Dec 29 at `4fb2eed`, stacked on #325's branch. `clean`, [CI passed](https://github.com/Prometheus-Frameworks/TIBER-Rookies/actions/runs/52418061832/job/162146638153). No review yet. The 99-row file holds prospect inputs only, with no NFL results or fitted weights. | Follows #325. Independent review once it leaves draft. | Jan 1 |
| M36 | Simple Role Card v0 design ([Role-and-opportunity-model #36](https://github.com/Prometheus-Frameworks/Role-and-opportunity-model/pull/36)) | Claude | 🟢 Complete | Merged Dec 23 ([Codex clean `17b9ae2`](https://github.com/Prometheus-Frameworks/Role-and-opportunity-model/pull/36#issuecomment-7974584167)). | None. | Jan 1 |
| M37 | Simple Role Card results and card script ([Role-and-opportunity-model #37](https://github.com/Prometheus-Frameworks/Role-and-opportunity-model/pull/37)) | Claude | 🟤 Awaiting Joe | Out of draft at `956232b`, `clean`. [Codex clean on that head](https://github.com/Prometheus-Frameworks/Role-and-opportunity-model/pull/37#issuecomment-8011516712) Dec 23. | Joe: approve the merge or hold it. A merge redeploys production. Weekly in-season cards stay blocked until a snap source is cleared, even after a merge. | Jan 1 |
| F457 | Warn-only integrity check on the 2026 Rookie Alpha file ([Fantasy #457](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/457), from Ops #115) | Codex | 🟤 Awaiting Joe | Open at `dc118f8`, `clean`. [Codex review with no findings](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/457#issuecomment-8015253773), CI passed. Off by default. It doesn't replace O2. Ops #115 is still proposed and inactive. | Joe: decide whether the pilot goes ahead, then whether to merge. | Jan 1 |
| F456 | Local route-evidence comparison tool, MCP pilot 1 ([Fantasy #456](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/456)) | Codex | 🟤 Awaiting Joe | Out of draft Dec 25 at `05cd373`, `clean`. [Codex review with no findings](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/456#issuecomment-8006172400) on that head, CI passed. Not connected to the hosted tools. | Joe: decide whether the pilot goes ahead, then whether to merge. | Jan 1 |
| F458 | Read-only lookup of future dynasty draft picks ([Fantasy #458](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/458)) | — | 🟢 Complete · **new** | Merged Dec 27 at 01:42 UTC (`a926677`). [Codex review with no findings](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/458#issuecomment-8107341972) on the merged head `6f5cfeb`, [CI passed](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/actions/runs/52030604083). Off by default. The [Dec 30 Sentinel run](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/41#issuecomment-8221868939) found no authorization record for the merge, and [Ops #22](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/22) has none. | Joe: confirm the merge was authorized, or say how to record it. The PR leaves release and hosted acceptance as separate steps, and the merge doesn't authorize them. | Jan 1 |
| F459 | "Build with TIBER" guide and offline trade simulator ([Fantasy #459](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/459)) | Codex | 🟢 Complete | Merged Dec 30 at 02:59 UTC (`ee53af2`). [Codex review with no findings](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/459#issuecomment-8208021391) on the merged head `a054d55`, and [CI passed on `main`](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/actions/runs/52667271830). The [execution record](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/22#issuecomment-8208069250) covers the merge. | None. No separate deployment was authorized. | Jan 1 |
| P4 | Role-and-opportunity-model #30 and Teamstate #96 | — | 🟤 Awaiting Joe | Both still `clean` at `a49d6b9` and `9153a7f`. | Joe: keep parked, merge the preparation, or close. | Jan 1 |
| B2 | This board | Codex | 🟢 Complete | [Ops #116](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/116) merged Dec 25 at `85ed946` after a [clean Codex review](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/116#issuecomment-8045618636). The W51 update, [Ops #117](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/117), merged Dec 24. | None. The planning-text points in the [advisory review](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/116#pullrequestreview-6500922144) need an ordinary PR if wanted. | Jan 1 |
| B3 | Next board, W53 ([Ops #119](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/119)) | Codex | 🟤 Awaiting Joe | Open at `316a318`, `clean`. **Contradiction:** the [automated Codex review](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/119#issuecomment-8188928699) has no findings, but the [Codex advisory review](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/119#pullrequestreview-6545738535) of the same head, posted Dec 29, advises revising it before adoption. Its points: put C3 ahead of any new lane, correct the review queue, narrow F3, and add Research #212. The head hasn't moved since. Earlier versions of this row missed that review. | Claude Duet: revise #119 and get the new head reviewed. Joe: wait for that, or adopt it as is. This board stays current until then. | Jan 1 |

## Needs Joe

**Joe decisions settled since December 22:** the Week 17 Availability Desk (run it, Dec 31, R224
row), the Fantasy #459 merge (Dec 30 UTC, F459 row), this board (adopted Dec 25), the Week 16
Availability Desk (run it, Dec 23, R213 row), and three board changes on Dec 24: O4 gets a re-freeze
gate, O2 doesn't wait for F3, and the #317 follow-ups are tracked apart from #285.

**Urgent (dated):**

None as of this check.

**Backlog:**

1. **W53 board, Ops #119 (B3):** the Codex advisory review asks for changes that haven't been
   made. Wait for a revision, or adopt it as is.
2. **O4, Rookies #285 slice:** activate the Opus cleanup under the re-freeze gate. This is the top
   file-changing item this week (see Top three).
3. **#317 follow-ups (O1F):** open the tracking issue, or name who opens it.
4. **Role card, Role-and-opportunity-model #37 (M37):** reviewed clean. Approve the merge, which
   redeploys production, or hold it.
5. **Pick one Fable packet:** F1, F2 or F3.
6. **O2, Fantasy #444:** activate the recheck against current Rookies `main`.
7. **Fantasy pilots:** #457 (rookie file check) and #456 (route comparison), both reviewed with no
   findings. Say whether each goes ahead.
8. **Shadow-forecast scoring (S9):** name an owner for the readiness check.
9. **Ready to merge:** Rookies #323 (reviewed with no findings). Research #163 when the Wallace study
   closes. Ops #111 after C1. Rookies #325 once its current head is reviewed.
10. **Administrative closures:** Rookies #318 (CI green, now also at `74df186`) and Rookies #310
    (fixed Nov 21). Close them or say who should. The
    [Dec 27 Drift Watch](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/47#issuecomment-8120981815)
    ranks closing #318 first.
11. **Forecast's frozen Rookies mirror:** `ROOKIE_TRANSITION_PROFILE_V0_MIRROR_PROVENANCE.json`
    pins Rookies `2ef92faf` (July), before the SPORQ removal and the regrade. Drift Watch confirmed
    again on Dec 27 that it has only sandboxed `src/rehearsal/` consumers. Refresh it, or label it a frozen historical reference.
12. **Sentinel scope:** whether TIBER-Research joins the Sentinel's audit scope, since it keeps
    surfacing Research content it can't read, now for a fourth week (Ops #17).
13. **Carried, unchanged since December 15:** implementation lane or "the board replaces the
    one-lane rule"; O3; P4; C3 (review or defer Fantasy #395); whether Live Progress updates may go
    straight to `main`; Ops #22 receipts for Dec 10–13, and now
    for Fantasy #458 (F458); Ops #102 routine fix (the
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
| Opus | 3 | Rookies #285 Dec 19 slice (O4, new), Fantasy #444 recheck (O2), CI baseline if approved (O3) |
| Sonnet | 7 | Data #293, rebase batch, stale-PR packet, closure packet, Role-and-opportunity-model docs, Fantasy classification doc, Week 14 forecast scoring readiness |
| Codex | 6 review targets | listed below |
| Joe | 12 decisions | in Needs Joe, none urgent (revised Dec 24) |

**Top three to look at first**

1. **O4, Rookies #285 (Opus).** Fantasy Points data is still in committed Rookies files:
   `sporq.value` and `sporq.percentile` in the 2023 Josh Downs and Zay Flowers reconstruction
   cards, a `sporq` block in the Puka Nacua card, and all three cite a file deleted on
   December 11. The Rookies `AGENTS.md` rule has no carve-out for frozen, unpromoted pilot
   artifacts. *(Revised Dec 24.)* The four items the
   [2026 regrade report](https://github.com/Prometheus-Frameworks/TIBER-Rookies/blob/57908d14f42ba740270bd5e242813a9fbf7e0e85/docs/reports/2026-12-15-rookie-alpha-2026-regrade.md)
   left open on #317 are tracked separately (O1F row), not folded in.
2. **Role card merge (Joe).** *(Revised Dec 24; the Week 16 desk that stood here is settled.)*
   Role-and-opportunity-model #37 is reviewed clean, and its merge redeploys production (M37 row).
3. **Fantasy ← Rookies integrity (F3, O2).** Rookies regraded every promoted Rookie Alpha
   export on December 15, and Fantasy loads them with no hash or schema check (Ops #115). A
   warn-only pilot is open as Fantasy #457. *(Revised Dec 24.)* F3 delivers options only, and
   O2 doesn't wait for it. Ops #111 also still waits on a Codex review of its current head (C1).

## Done since the last board

Reconciled against the [W51 board](2026-w51-routing-board.md) and its Live Progress
(merged via [Ops #114](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/114) on
December 22). Rechecked on December 24 against the W51 Live Progress update in
[Ops #117](https://github.com/Prometheus-Frameworks/TIBER-Ops/pull/117); items that changed since
December 22 are in Live Progress above.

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
| O4 | *(Revised Dec 24.)* The [Dec 19 remediation slice](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/285#issuecomment-7867648886) of [Rookies #285](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/285): remove the `sporq` entries (two numeric, one null) and the dangling `sporq_historical.json` citations from the three 2023 reconstruction cards. The five original #285 defects stay open. The four #317 follow-ups from the 2026 regrade report are tracked separately (O1F), so a card fix can't close them. | Enforcement of the Fantasy Points rule in frozen reconstruction evidence. Editing any card invalidates its [frozen expectation record](https://github.com/Prometheus-Frameworks/TIBER-Rookies/blob/57908d14f42ba740270bd5e242813a9fbf7e0e85/docs/historical-reconstruction-contract.md#L143-L158), so the provenance work is the hard part: a removed value becomes an explicit missing value with a reason, not a substitute. | #285 is advisory, so nothing starts until Joe activates it. **Re-freeze gate:** log a re-freeze with verified replacement hashes and correction lineage, or stop before editing. Outputs stay candidate-only. Keep the `sporq_percentile` scoring exclusion in `compute_rookie_alpha.py` unless equivalent protection is tested. Missing data stays missing and no new source is invented. Rerun the reconstruction and the full suite. A search must show no Fantasy Points value or citation left. Draft PR, Codex review, Joe merges. |
| O2 | [Fantasy #444](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/444): the [Rookies #314](https://github.com/Prometheus-Frameworks/TIBER-Rookies/issues/314) adapter recheck against the verified producer, current Rookies `main` (`74df186` on Dec 24) | Contract reconciliation with a producer that changed (regrade of every promoted export). Missing values must stay missing. | Joe activates. *(Revised Dec 24.)* It doesn't wait for or adopt F3, whose options need their own implementation decision. Repin if O4 changes consumed exports. File changes stay subject to [one active lane](https://github.com/Prometheus-Frameworks/TIBER-Ops/blob/d0de9e3c5d24dd6cbfd9a44551c648bb61cde4d6/docs/weekly-cadence.md) and task-specific activation. Codex re-reviews the new head. |
| O3 | Minimal CI in TIBER-Data, TIBER-Teamstate, Role-and-opportunity-model | Enforcement through workflow files. | Only if Joe approves. Workflow files only. Teamstate merges need operator approval. |

## Sonnet: bounded tasks

Carried unchanged from W51 (scope and gates as written there): **S1** Data #293 provenance,
**S2** rebase batch (Fantasy #447, #403, Research #158; stop if a conflict is about meaning),
**S3** read-only stale-PR packet, **S4** read-only closure packet (add Rookies #318 and #310 to
its list), **S5** Role-and-opportunity-model #35 and #31, **S6** Fantasy module-classification
doc drift.

| # | Work | Why Sonnet |
| --- | --- | --- |
| S9 | *(Revised Dec 24.)* Readiness check, then scoring, for the Week 14 shadow forecast frozen in [Forecast #196](https://github.com/Prometheus-Frameworks/TIBER-Forecast/pull/196). First recover the latest [Forecast #187](https://github.com/Prometheus-Frameworks/TIBER-Forecast/issues/187) handoff and look for existing results. Then verify a retained, hashed outcome snapshot and the 521 issued rows over 14 games, excluding the 42 bye and 38 already-played rows. The [#194 scorer](https://github.com/Prometheus-Frameworks/TIBER-Forecast/blob/d492408dec3e35230460354620a4e78a0c3125a4/sandbox/scoring/score.py#L26-L57) supports Weeks 10 and 11 only, so any extension is scoped and tested separately. Week 12's 581 forecasts ([Forecast #193](https://github.com/Prometheus-Frameworks/TIBER-Forecast/pull/193)) are marked scoring status unknown unless a receipt turns up. | Bounded verification against a fixed method. Score the issued CSV as frozen. Outcomes come from nflverse. A missing outcome stays unscored with a reason. Only after Joe names an owner. |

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
6. **C3** *(added Dec 24)*: the independent conformance review of
   [Fantasy #395](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/395) at `22202f5`,
   carried as pending from the Ops #82 queue unless Joe defers it. No other implementation lane
   opens over it.
7. **Also open for review** *(added Dec 24)*: [Rookies #323](https://github.com/Prometheus-Frameworks/TIBER-Rookies/pull/323)
   at `787fd3a`.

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

- **Research #205 / #206** (WR and RB, Weeks 15–17): Week 15 results posted December 22.
  Week 16 is next.
- **Research #212, #214, #215, #216** opened December 23 (2027 RB goal-line roles, Panthers
  offense, Coker and Tremble roles, motion at the snap). *(Added Dec 24.)*
- **Research #211** (2027 WR board) made its first handoff to Rookies through #322 on December 22.
- **Research #194** (Downs) received a Week 15 observation from the desk on December 21.
- **Research #144** (DFS Arena notebook) was updated December 22.
- **Research #210** (Week 15 matchup previews) was posted December 19.

## Verification limits

This is a coordination snapshot, not a code audit, test run or production probe. Rookies CI
status relies on the Drift Watch reproduction and the W51 check-run receipt. It wasn't rerun.
I checked the three #285 cards on Rookies `main` at `57908d1` on December 22 (`74df186` since then changed only documentation): the `sporq` blocks and the `sporq_historical.json` citations are there as the Devy Scout reported. I didn't
check the model budget for the week.
