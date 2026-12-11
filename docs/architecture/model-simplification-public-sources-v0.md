# TIBER Model Simplification v0

**Public sources, fewer inputs, and models a person can follow**

**Status:** Proposed decision record. Documentation only.
**Decision owner:** Joe.
**Prepared:** 2026-12-11 by Claude, from Joe's live instructions in voice messages that day.

This record explains a direction Joe set for TIBER's models and the reasoning behind it. It changes no code, data, model output or authorization. Each model repository makes its own changes in its own PRs, under its own review and merge rules.

## 1. The decision

TIBER's four models are TIBER-Forecast, TIBER-Teamstate, Role-and-opportunity-model and TIBER-Rookies. They will be built from public sources only, and they will be simplified until each input has a plain football meaning and each output can be traced back to inputs a reader can check.

This is a rethink of what the models are for, not a rebuild from scratch. The work happens model by model, in later PRs.

## 2. Why now: what Fantasy Points allows

On December 5, 2026, Fantasy Points Support confirmed three uses of the Data Suite for TIBER research. The [Fantasy Points runbook](../../runbooks/fantasy-points-data-suite.md) records the exact conditions:

- occasional public citations in TIBER-Research GitHub discussions, a few attributed data points per post, written or reviewed by Joe;
- private research notes;
- AI-assisted interpretation of observations that Joe downloads by hand and chooses to share.

Training, fine-tuning and automated projections are outside those uses. Putting the data into models or tooling needs a separate commercial license, and Fantasy Points asked TIBER to get in touch if it wants one.

Joe's reading of the manual-download condition is strict on purpose. Downloading every chart by hand and handing the whole set to an agent would amount to scraping, so TIBER will not do it.

Fantasy Points holds charting data that would improve TIBER's models. Until a commercial license exists, none of it goes into TIBER-Forecast, TIBER-Teamstate, Role-and-opportunity-model or TIBER-Rookies, as training data, as features or through fixtures and mirrors. Each of those repositories will say so in its own agent instructions, with the reason.

## 3. Why simpler, not only a different source

Swapping one data source for another would keep the models legal. Joe's reasoning goes further than that.

**Most of what matters is public.** Snap counts, targets, receptions, air yards, play-by-play and NFL combine measurements are published through nflverse and similar public sources. TIBER does not need a paid charting suite to see how many snaps a player played. Some measures, such as true route participation, are not public. Where a model uses a stand-in for one of them, it keeps the stand-in labelled as a proxy, as Role-and-opportunity-model already does.

**A model nobody understands becomes an oracle.** More metrics can sharpen a model's parameters. If the result is a forecast so complex that its user can only accept or reject the number, the model has stopped helping a person think about football. In Joe's words, a person can learn football without a model. A model should make that learning easier, not replace it.

**That is why TIBER cares about human agency.** TIBER prepares the decision and explains the evidence, and the lineup, trade or waiver choice stays with the person. A model that outputs verdicts without legible reasons works against that, however accurate it is.

**Trust comes from transparency, not complexity.** A system's outputs still have to be trustworthy, and that takes work. TIBER earns trust by showing where each input came from, what it means and how it moved the output. A short list of public inputs makes that work possible. A long list of proprietary features makes it impossible to show in public.

**This is also how TIBER applies AI.** Building an elaborate model on someone else's data, which no reader can follow, is a poor use of the agents TIBER works with. Using those agents to keep simple models explained, checked and current is a good one.

## 4. What "simple" means here

These are working guides for the per-model PRs, not acceptance tests:

1. **Public and reproducible.** Every input comes from a source anyone can download, with its licence and retrieval date recorded.
2. **Few inputs, each with a football meaning.** An input earns its place by changing a conclusion a person would care about, and it can be described in one sentence.
3. **Traceable outputs.** A reader can see which inputs produced an output and roughly how much each one mattered.
4. **Missing stays missing.** An unavailable value is shown as unavailable, never filled with zero or an average.
5. **Proprietary charting stays with people.** Fantasy Points observations can inform Joe's own film study and permitted research discussions. They do not become model features, fixtures or defaults.

## 5. Where each model stands today

This is a summary from each repository's README and files on `main` as of 2026-12-11. Each model's own PR should check it again before changing anything.

| Model | What it does today | Notes for the rethink |
| --- | --- | --- |
| [TIBER-Forecast](https://github.com/Prometheus-Frameworks/TIBER-Forecast) | Scoring kernel (expected fantasy points, replacement level, VORP, ranges) and a seasonal and weekly shadow forecast lane. Run 2 plans to take team features from Teamstate. | Its rookie fixtures mirror TIBER-Rookies' transition profile, which carries the Rookie Alpha athletic score built partly from SPORQ (`data/fixtures/tiberRookies/rookie_transition_profile_v0_2026.mirror.*`). That copy needs the same treatment as the Rookies source. |
| [TIBER-Teamstate](https://github.com/Prometheus-Frameworks/TIBER-Teamstate) | Deterministic team-environment layer: pace, pass tendency, red-zone tendency, stability. Consumes governed TIBER-Data inputs. | No Fantasy Points data found. The `fantasyPoints*` fields in its fixtures are fantasy points allowed, not Fantasy Points data. |
| [Role-and-opportunity-model](https://github.com/Prometheus-Frameworks/Role-and-opportunity-model) | WR and TE role evaluation from usage (target share, route participation proxy, depth of target), exported in the TIBER-Data role-opportunity contract. | No Fantasy Points data found. Snaps, targets and air yards are public through nflverse, so this model is the clearest candidate for a small, public-input version. |
| [TIBER-Rookies](https://github.com/Prometheus-Frameworks/TIBER-Rookies) | Rookie Alpha producer: pre-draft model and promoted artifacts for TIBER-Fantasy. Its athletic score blends RAS and SPORQ. | SPORQ, which Joe identified as Fantasy Points material, enters through `scripts/build_sporq_historical.py` and the `sporq_raw_*.tsv` files. It is being removed (section 6). The repository needs a larger rebuild, planned in its own PR. |

## 6. Work in progress

These changes are being made in separate PRs. This record refers to them and does not repeat them:

- **No Fantasy Points data rules.** Before December 11, none of the four model repositories explicitly barred Fantasy Points data. A separate set of PRs adds that rule, with its reason, to each repository's agent instructions.
- **SPORQ removal from TIBER-Rookies.** SPORQ data is being removed from TIBER-Rookies. How it got there is not fully recorded. Joe's best guess is that an earlier agent session found it listed on a website and suggested it, without checking its terms. Joe has decided it goes, whatever its terms turn out to be.
- **TIBER-Rookies rebuild plan.** TIBER-Rookies gets its own PR describing what the repository needs. It only gets attention around four months a year, and much of it was merged quickly without the review the rest of TIBER now uses. The repository stays and will be rebuilt, but not right away. The rebuild PR sets out what needs to happen first.

## 7. How decisions like this get made

TIBER is one person and a handful of AI agents. Joe is the operator and decision owner, and he works mostly through about four agents. Joe sets direction, usually by voice or chat. The agents research, write and review, and Joe decides what merges.

Agents write nearly all of TIBER's GitHub text, including this record. Joe chose that deliberately. His own phrasing is casual, and an agent reading a casually worded instruction could take it differently than he meant. Having an agent write the record keeps the wording precise, while the decision and the reasoning stay his. Section 3 is his reasoning, restated.

Anyone reading TIBER's repositories sees many open issues and PRs, each saying where it came from. That shows what TIBER is doing, but not always why. Records like this one fill that gap for decisions that change how TIBER builds models.

TIBER does not keep a daily architecture log, because most days are not days when the system gets redesigned. On many days Joe is at school, and Codex or Claude do a few small pieces of work that he approves. On others he uses TIBER to play fantasy football and do football research. Those days follow decisions already made and need no new record. When a decision changes what a model is for or what it is allowed to use, it gets a short record here.

## 8. If a commercial license arrives

If TIBER later gets a commercial license from Fantasy Points, its written terms decide what may change. This record does not commit TIBER to adding that data back, and it does not assume that more data would make a model better for its readers. Any use would follow the license, be recorded in a new architecture record and still be held to section 4.

## 9. What this record does not do

- It does not change any model, dataset, contract, fixture or promoted output.
- It does not authorize a rebuild, a deletion, a merge or a deployment in any repository.
- It does not widen the [Fantasy Points runbook](../../runbooks/fantasy-points-data-suite.md). The Harrison Wallace III study remains the only authorized study.
- It does not adopt the [operating charter](tiber-operating-charter-v0.md) or change [Ops #66](https://github.com/Prometheus-Frameworks/TIBER-Ops/issues/66) authority rules.
