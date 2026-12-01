# Analytical Casework Lab — agent instructions

Scope: this repository. `~/.config/opencode/AGENTS.md` still governs environment,
shell mechanics, git safety and model roles. This file governs project work only.

## What this repository is

The public, learner-safe reproducibility layer for one bounded applied-learning
project (Notion `PRJ-24`): learner-authored notebooks, SQL, scripts, approved
figures and AI-use disclosures. It is not a project-management system, not a
publication surface, and not part of UPL Lens.

| Question | Canonical owner |
|---|---|
| Status, blocker, next action, project decisions | Notion — Analytical Casework Lab (`PRJ-24`) |
| Longitudinal learning and assessment state | Notion — Analytical Learning & Assessment Ledger |
| Briefs, releases, feedback, governance, evaluator material | Google Drive — Analytical Casework Lab folder |
| Code, notebooks, SQL, figures, reproducible history | This repository |
| Publication surface for released work | Digital Products Studio (never this repo) |

**Before substantial work:** read Drive `START HERE — Analytical Casework Lab`,
then work through the *Operating Standard* agent startup procedure (§18) in its
prescribed order — Notion record, Ledger, Operating Standard, assessment state,
Drive folder, repository evidence, evaluator material only when acting as
evaluator — and close with the handoff format (§19). Do not restate, reorder or
improvise a parallel routine. State plainly what is verified, stale, missing or
inferred.

## Evidence claims

Never claim that a run, check, test, reconciliation or verification was performed
unless it was actually executed and its result inspected. Distinguish four states
and name the one that applies:

- **planned** — described, not done;
- **inspected** — read or reviewed, but not run;
- **executed** — run, with its output observed;
- **verified** — executed and its output checked against an expectation.

A Notion status of *Reviewed* records that work was assessed; it is not evidence
that an artifact exists, runs, or has been independently reproduced.

## Hard boundaries

- Never commit evaluator guides, rubric keys, expected answers, defence prompts,
  hidden checks, unreleased briefs or private data.
- Do not open Drive `99 — EVALUATOR ONLY — DO NOT OPEN` unless acting as
  evaluator and doing so cannot compromise a live attempt.
- C01 is closed at 68/100. The assessed submission is frozen at commit
  `0e41ad0dbaeaad14666b41a438fb7e1b7ff90a34`: do not rewrite, squash, rebase or
  force-push history containing it, and never relabel later work as that
  submission.
- C02 is live. The evaluator released the frozen dataset and stated START at
  17:00 EAT on 1 December 2026; the submission deadline is 05:00 EAT on
  3 December 2026. Work proceeds only in `cases/C02-cricket-match-state/`. After
  submission, freeze the assessed Git commit SHA and do not rewrite that history.
  C03 and later cases remain unreleased.
- Do not merge this repository with UPL Lens, copy UPL governance here, or move
  casework into the UPL repository. UPL may supply data; it never supplies this
  project's process, statuses or scoring.
- `data/`, `**/data/`, `cache/`, `checkpoints/` are gitignored. Raw or private
  data stays local.
- Maintenance work does not start new cases, silently extend a closed one, or
  convert a backlog idea into active work.

## Analytical standards

- Define before coding: stakeholder concept → plain-language definition →
  measurable operational rule → implementation. Labels such as "regain",
  "dangerous" or "opportunity" are never self-defining.
- Fix grain, unit of analysis, numerator, denominator/exposure and comparison
  basis before making any comparison.
- Build reconciliation checks as each layer is created, never as one validation
  pass at the end. Reproduce important results by an independent route (SQL
  versus pandas, match-level versus season-level aggregation) where feasible.
- Separate statistical uncertainty (intervals, resampling) from definition
  sensitivity (alternative operational rules). Report both; neither substitutes
  for the other.
- Descriptive is not distinctive. Being highest or lowest is not a finding until
  magnitude, uncertainty and context are addressed.
- A null or cautious conclusion is a valid deliverable. Never manufacture an
  effect, and never change a definition or question to produce one.
- Use the sports skills for depth instead of ad-hoc heuristics: `sports-analysis-scoper`
  (scope), `sports-data-quality-auditor` (data trust), `sports-metric-interpreter`
  (metric meaning), `sports-study-and-statistics-reviewer` (inference),
  `sports-report-builder` (deliverables).

## Data provenance

Each case README records the source and rights/licence, retrieval date, exact
version (commit, tag, file hash or API query), transformations and why, exclusions
and their justification, and where derived data lives. Only public, synthetic or
otherwise publication-safe data may be committed. Employer, federation and
athlete-identifiable data are never committed.

## Reproducibility

- A notebook must run top to bottom in a fresh environment from documented
  inputs, with the execution environment (local versus Colab) and pinned versions
  stated.
- Use deterministic seeds for resampling, bootstrap or simulation.
- Analytical work, checks and sensitivity stay in the notebook. Every committed
  figure or table must be regenerable by committed code.
- Prefer explicit data-preparation steps over hidden notebook state; no manual
  cell-ordering dependencies.

## Statistical interpretation

- Observational data do not license causal language (effect, impact, caused,
  drove) without a design that supports it.
- Report estimates with uncertainty and n. Never report a p-value without the
  quantity it refers to.
- Synthetic or illustrative data support claims about how a method behaves under
  stated assumptions — never about real-world prevalence, performance or effect.
- Apply the public-claim ceiling recorded in Notion before writing any
  externally facing claim, and label synthetic work as synthetic.

## Visualisation

- One figure, one message. The title states the finding, not the chart type.
- Label axes with units, show the denominator or n, and make groups and colour
  meanings explicit.
- No chartjunk, 3-D effects, dual axes or truncated bars used for emphasis. Use
  an accessible palette and check legibility at document size.
- Captions carry source, period, definition and denominator. Use
  `analytics-visualization-standard` when creating new figures.

## Documentation and deliverables

- Every case or practice folder has a README covering question, scope, data,
  method, findings, limitations and explicit non-claims.
- Material AI assistance is disclosed in `AI_USE.md`: what was generated, and how
  it was independently validated.
- Keep the technical audit trail (notebook) separate from stakeholder
  communication (memo, deck, brief). Revise final documentation rather than
  appending contradictory caveats.
- Update documentation in the same change as the analysis it describes.

## Repository conventions

Documented layout convention — one top-level path per item type, mirroring the
ID families in Operating Standard §11:

```text
practice/      <LP-ID>-<slug>/  micro-labs
microcases/    <MC-ID>-<slug>/  microcases
orientations/  <OR-ID>-<slug>/  orientations
cases/         <C-ID>-<slug>/   assessments
shared/        reusable learner-safe material only
```

`outputs/` and `sql/` live inside a case. `orientations/` holds orientation
material — framing, source discovery and the question a case will eventually ask.
It is not a place for analysis. `shared/` holds material genuinely reused across
items, never anything specific to one case.

**Divergence from Operating Standard §14 — open and unresolved.** §14 places the
microcase under `practice/` (`practice/MC-C02-01-cricket-match-state/`) and does
not include `orientations/` or `shared/`. The convention above follows item type
instead, because §11 defines separate ID families and this repository has always
kept microcases under `microcases/`. The delivered state is therefore:

- `microcases/MC_C02_01_Cricket_Match_State/` stays exactly as it is. Its name
  predates this convention, and the Notion Ledger cites that path as the
  MC-C02-01 evidence location; renaming it would break a live record.
- No `orientations/` or `shared/` directory exists yet. Neither is created until
  work is actually selected there.
- §14 requires a future governance amendment. Do not edit the Operating Standard
  from this repository, and do not move or rename paths to force agreement with
  it. Where the two conflict, §14 governs until it is amended.

Other rules:

- Add a path only when work actually exists there; do not pre-create empty
  scaffolding.
- No caches, checkpoints, `.ipynb_checkpoints` or generated local state.
- No `opencode.json` or repo-local OpenCode instruction config exists.
- Commits are small, single-concern and imperative in the subject, with a body
  explaining the analytical or documentary change. Never rewrite published
  history.

## No build or test tooling

There is no test runner, linter, type checker, or CI in this repository: no
`pyproject.toml`, `requirements*.txt`, `package.json`, `ruff` config, or
`.github` workflows. Verification is manual:

- Run the notebook or script end to end in a fresh environment from documented
  inputs and inspect the output.
- `git status -sb` must show only the intended change before claiming completion.
- Paths and links in edited documentation must resolve.

Do not invent `pytest`, `ruff`, or `npm test` commands — none exist here.

## Large notebooks

`cases/C01-football-event-intelligence/analysis.ipynb` is 220 cells. It is the
only committed case notebook; the cricket microcase also has one committed
notebook (`microcases/MC_C02_01_Cricket_Match_State/`). Read selectively —
`grep`, cell indices, or `jupyter nbconvert --to script` — and never claim a
result you have not actually read.

## Verification before claiming completion

- `git status -sb` shows only the intended change.
- The notebook or script runs, or you state exactly what could not be run and why.
- Paths and links in edited documentation resolve.
- The report states what changed, how it was verified, and what remains open.

## Collaboration and roles

This project has four parties with distinct responsibilities. OpenCode itself has no role system, no `opencode.json`, and no persistent agent roles — subagents and skills are task tools, not project roles.

| Party | Responsibility | Where it lives |
|-------|--------------|----------------|
| **Learner / author (you)** | Defines the analytical question, chooses operational definitions, makes final decisions, closes LPs, assesses readiness | Notion `PRJ-24` and Analytical Learning & Assessment Ledger |
| **Evaluator** | Grades/assesses work; owns rubrics, expected answers, defence prompts | Drive `99 — EVALUATOR ONLY` — never in this repo |
| **Implementation agent (me)** | Writes code, runs notebooks, edits documentation, runs verification checks | This repo only |
| **Independent critic (DeepSeek)** | Reviews code and analysis, independent of implementation | Global AGENTS.md |

**Rules for the split:**
- Status, blockers, next actions, and project decisions are recorded in Notion, not in the repo or in OpenCode.
- Evaluator material (guides, keys, expected answers, hidden checks) is never committed here and `99 — EVALUATOR ONLY` is never opened unless acting as evaluator.
- OpenCode subagents run one unit of work and go idle; they do not "become" the evaluator or hold authority across sessions.
- Skills are task instructions (how to audit data, how to review code), not organizational roles with authority.

This repo is not a project-management system (AGENTS.md line 10). Do not create `agents/`, `roles/`, or `evaluator/` directories; add a path only when work actually exists there.

## Tools

- **Skills:** the five `sports-*` skills, `pdf`, `docs-steward`,
  `analytics-visualization-standard`, `verification-before-completion`,
  `systematic-debugging`, and `planning-with-files` for multi-step work.
- **Notion MCP:** read the project record and Ledger before substantial work.
  Write only on explicit instruction.
- **Google Workspace MCP:** read briefs, feedback and handoffs. Never write into
  `99 — EVALUATOR ONLY`; treat any Drive write as an external change needing
  approval.
- **GitHub:** the `gh` read-only commands are allow-listed. Pushing, merging and
  history changes require approval.
- **NotebookLM:** optional research support only, never a source of record.
- **Context7:** current pandas/Jupyter/library API documentation when needed.
