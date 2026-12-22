# TIBER-Ops

> **[TIBER Now — what works, what we’re building, and what’s still conceptual](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/blob/main/docs/TIBER_NOW.md)**

TIBER-Ops is the **coordination layer** for TIBER work across Fantasy, Data,
FORGE, Teamstate, Rookies, PPM, FLF/research docs, and future parked ideas.

It is **not** a product repo and **not** an automation repo. It is the
operating layer for coordinating TIBER's multi-repo work: deciding what is
active, what is parked, and how work moves between repos.

## Canonical architecture direction

Cross-system product and agent-interface decisions should start with
[`TIBER Product Boundary v1`](docs/architecture/tiber-product-boundary-v1.md).
It promotes the decisions recorded in TIBER-Ops #64: TIBER owns governed
football context and stable inspection/control; the operator may use their
chosen agent; and the intended Fantasy front door is Pulse + Use TIBER. The
document is architecture direction only and does not activate implementation
or remove existing surfaces.

## 2026 season operations — LIVE

Joseph's September 7 declaration moves TIBER's reporting and operator planning
into **Week 1 preparation and the in-season evidence cycle**. See
[`2026 season operations`](docs/season-2026-operations.md) for the dated calendar
boundary, evidence standards, and pickup checklist.

This is an operating-posture declaration, not a runtime flag, a claim that games
have begun, or authority to activate a model, data feed, consumer, or deployment.
Existing lane and action-specific gates remain unchanged.

## What TIBER-Ops does

- Holds the operating map: which lanes exist, what each one owns, and where
  the current anchors live.
- Indexes work across repos so nothing is "quietly implemented" outside the
  active lane.
- Defines the weekly cadence that picks **one** active implementation lane and
  parks everything else.
- Provides review and merge runbooks every contributing repo can point at.

## What TIBER-Ops does NOT own

TIBER-Ops does not own:

- Fantasy scoring
- Model logic
- Artifact production
- Product UI
- Source data

Those live in their respective repos. TIBER-Ops only coordinates.

## Repository contents

| Path | Purpose |
| --- | --- |
| [`docs/architecture/tiber-product-boundary-v1.md`](docs/architecture/tiber-product-boundary-v1.md) | Canonical product, agent, evidence, UI, and transport boundary. |
| [`docs/architecture/tiber-operating-charter-v0.md`](docs/architecture/tiber-operating-charter-v0.md) | Proposed responsibility-based agent charter; design-only, inactive, no new authority. |
| [`docs/architecture/model-simplification-public-sources-v0.md`](docs/architecture/model-simplification-public-sources-v0.md) | Proposed decision record: models move to public sources and simpler, traceable inputs, and why. |
| [`docs/operating-map.md`](docs/operating-map.md) | The lanes, what each owns, and the core operating rule. |
| [`docs/lane-index.md`](docs/lane-index.md) | Per-lane index of repos, anchors, and current state. |
| [`docs/parked-ideas.md`](docs/parked-ideas.md) | Incubation backlog — explicitly parked, not in progress. |
| [`docs/weekly-cadence.md`](docs/weekly-cadence.md) | How the weekly board picks one active lane. |
| [`docs/routing/`](docs/routing/README.md) | Weekly routing boards, with their Live Progress and Needs Joe sections and how they stay current. |
| [Fantasy Points Data Suite research use](runbooks/fantasy-points-data-suite.md) | Written permission for public discussion citations, private notes, and AI-assisted interpretation. |
| [`runbooks/pr-review.md`](runbooks/pr-review.md) | The questions every PR must answer. |
| [`runbooks/merge-checklist.md`](runbooks/merge-checklist.md) | Pre-merge checklist and guardrails. |

## Scope of this repository

This repo is **docs-only**. By design it contains:

- No code
- No GitHub Actions
- No automation
- No scripts
- No package files
- No agents
- No issue bots
- No external integrations
- No runtime behavior

If TIBER-Ops ever grows automation, that is a separate, explicitly promoted
lane — see [`docs/parked-ideas.md`](docs/parked-ideas.md). Until then this is
an operating map, nothing more.
