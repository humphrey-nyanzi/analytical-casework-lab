# Analytical Casework Lab

A public repository for reproducible, learner-authored analytical casework.

The Lab is a bounded applied-learning system. It develops analytical capability through progressively more demanding work rather than treating every case as an isolated portfolio exercise.

## Current state

- **C01 - Football Event Intelligence** is graded and closed at 68/100 (Developing). Its assessed submission is frozen at commit [`0e41ad0dbaeaad14666b41a438fb7e1b7ff90a34`](https://github.com/humphrey-nyanzi/analytical-casework-lab/commit/0e41ad0dbaeaad14666b41a438fb7e1b7ff90a34). Later governance or portfolio work must not overwrite that historical state.
- **Practice work — read this carefully.** Three different things are easy to
  conflate: a *written learning record* (a Google Drive document explaining what
  was learned and how), a *reproducible artifact* (a notebook, SQL file or script
  here that somebody else can re-run), and *inspected evidence* (an artifact that
  was actually opened and checked). They are not interchangeable. A Notion status
  of *Reviewed* records that the work was assessed; it is not a claim that an
  artifact exists, runs, or is independently owned.

  | Item | Written learning record (Drive) | Committed artifact here |
  |---|---|---|
  | MC-C02-01 — Simple Cricket Match-State Microcase | Yes | Yes — notebook and README |
  | LP-001 — Operational Definitions & Edge Cases | Yes | No — README only |
  | LP-002 — Choosing the Right Denominator | Yes | **No** |
  | LP-003 — Python vs SQL Reconciliation | Yes | **No** |
  | OR-C02 — Cricket Analytics Orientation | **No document** — study-notes image only | **No** |

  LP-002 and LP-003 are written records of worked examples: their Drive documents
  contain the reasoning and the arithmetic, but neither has a notebook, SQL file
  or dataset here, so **no independently reproducible implementation exists for
  either**. OR-C02's Notion record carries no evidence URL, and its only Drive
  file is a study-notes image that has not been inspected; treat it as recorded,
  not demonstrated.
- **C02 - Cricket Match-State Strategy** is live. The evaluator released the frozen 109-match Major League Cricket dataset and started the 36-hour clock at 17:00 EAT on 1 December 2026; the submission deadline is 05:00 EAT on 3 December 2026. Work in progress is in [`cases/C02-cricket-match-state/`](cases/C02-cricket-match-state/README.md); the assessed submission will be frozen by Git commit SHA at submission.

Instructions for agents and contributors working in this repository are in [AGENTS.md](AGENTS.md).

## How the Lab progresses

`Orientation -> Micro-lab -> Microcase -> Bridge Case when needed -> Assessment -> optional Portfolio Revision`

Practice develops and demonstrates individual capabilities. Formal assessments test whether those capabilities can be integrated and defended under a bounded brief. A later portfolio revision is separate from, and never changes, an assessed submission.

## Repository layout

```text
analytical-casework-lab/
├── README.md
├── AGENTS.md
├── practice/                      micro-labs     <LP-ID>-<slug>/
│   └── LP-001-operational-definitions/
├── microcases/                    microcases     <MC-ID>-<slug>/
│   └── MC_C02_01_Cricket_Match_State/
├── cases/                         assessments    <C-ID>-<slug>/
│   ├── C01-football-event-intelligence/
│   │   ├── outputs/
│   │   └── sql/
│   └── C02-cricket-match-state/
├── orientations/                  orientations   (not yet created)
└── shared/                        shared         (not yet created)
```

`orientations/` holds framing, source discovery and the question a case will eventually ask — not analysis. `shared/` holds material genuinely reused across items.

New practice, orientation, microcase, assessment, or shared-material paths are added only when that work has actually been selected or released. No C02 repository path existed before its formal release; `cases/C02-cricket-match-state/` was added only after the 30 November 2026 release.

`microcases/MC_C02_01_Cricket_Match_State/` keeps its original name. It predates the current convention, and the Notion ledger cites that exact path as the MC-C02-01 evidence location, so renaming it would break a live record.

Operating Standard §14 currently places the microcase under `practice/` and omits `orientations/` and `shared/`; the layout above follows item type instead. The two disagree, and **§14 requires a future governance amendment**. Until then §14 governs, and nothing is moved to force agreement. See [AGENTS.md](AGENTS.md#repository-conventions).

## What belongs here

This repository is the learner-safe reproducibility and history layer. It may contain:

- learner-authored notebooks, scripts, and SQL;
- provenance notes and reproduction instructions;
- safe analytical outputs and figures;
- AI-use disclosures and visible validation evidence; and
- assessed submission commits and later, clearly labelled revisions.

Notion owns project status, progression, mastery, and readiness. Google Drive owns governance, learner releases, feedback, and durable non-code records. Git history owns the reproducible code state.

Do not commit raw private data, evaluator-only material, hidden checks, expected answers, defence prompts, unreleased briefs, caches, or local checkpoints. Material AI assistance must be disclosed in the relevant artifact.

## Cases

- [C01 - Football Event Intelligence](cases/C01-football-event-intelligence/README.md) evaluates whether Chelsea FCW's high regains and post-regain attacking outcomes were genuinely distinctive relative to Manchester City WFC and Arsenal WFC in the 2023/24 FA Women's Super League.
- [C02 - Cricket Match-State Strategy](cases/C02-cricket-match-state/README.md) asks whether a batter's dismissal risk and scoring rate change over the first balls of an innings, once innings phase is considered, and which bowling-side intervention follows from the evidence.

## Practice

- [MC-C02-01 — Simple Cricket Match-State Microcase](microcases/MC_C02_01_Cricket_Match_State/README.md) asks how chase success differed by the gap between required and current run rate at the end of over 10, using synthetic data. This is the only practice item with a committed notebook in this repository.
- [LP-001 — Operational Definitions & Edge Cases](practice/LP-001-operational-definitions/README.md) records the micro-lab for turning an ambiguous sports concept into a plain-language definition, a measurable rule and a tested implementation. The folder holds the lab definition, not an implementation.

LP-002, LP-003 and OR-C02 have no folder here. Their evidence is a written learning record in Google Drive — and, for OR-C02, a study-notes image only — so there is nothing in this repository to read, run or link for them.
