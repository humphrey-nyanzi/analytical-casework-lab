# C02 - Cricket Match-State Strategy

## Status

**Live assessment.** The evaluator released the frozen data package and stated START at **17:00 EAT on Tuesday 1 December 2026**. The submission deadline is **05:00 EAT on Thursday 3 December 2026**. Implementation is open-resource; the defence after submission is closed-book.

This README records the setup state only. Sections marked **Pending** are not yet evidence: no ingestion, reconciliation, comparison or recommendation has been produced.

---

## Released question

Does a batter's risk of dismissal and scoring rate change over the first balls of an innings at the crease versus settled batting, once innings phase is considered?

Recommend **one bowling-side intervention** and defend it from the available evidence.

The innings phase is the required stratifier. Every state variable must be built from information available before the delivery being described.

---

## Scope

- All 109 Major League Cricket men's T20 matches in the frozen package, 2023-2026.
- No other data source.
- Unit of analysis: the delivery, with pre-delivery match state.
- The opposition batter's experience at the crease (balls faced) is the exposure of interest; innings phase is the stratifier.
- Data exceptions exist in the frozen package and must be found, reported and treated explicitly. No list of exceptions is supplied.

---

## Data provenance

Source: [Cricsheet MLC JSON download](https://cricsheet.org/downloads/mlc_json.zip)

Frozen package: `mlc_json.zip`, supplied in Drive `10 - Assessment Cases / C02 / 00 - Release`.

- SHA-256: `0e54cad247f1f26e7ee803f6e69ce6100166e66022f3ac5818e227855502db0b`
- Size: 467,530 bytes
- Contents: 109 match JSON files, README, LICENSE
- Licence: ODC-By. Cricsheet must be credited in this README and in any public output.
- Evaluator retrieval and freeze: 30 November 2026.
- Local download: 2 December 2026, verified against the SHA-256 above.

Local layout (gitignored):

```text
data/mlc/
├── mlc_json.zip
└── raw/
    ├── README.txt
    ├── LICENSE.txt
    └── <match_id>.json
```

Raw data is not committed. The provenance record and hash are committed so the source package can be checked.

---

## Deliverables

Per the Assessment Brief:

- [ ] Reproducible Python notebook and scripts
- [ ] Relational schema and SQL used in the analysis, including aggregation and at least one CTE or window function
- [ ] Schema diagram or data-model explanation
- [ ] Three to five decision-relevant charts
- [ ] Strategy memo, no more than two pages
- [ ] Decision deck, approximately five slides
- [ ] README covering setup, provenance, assumptions and reproduction
- [ ] `AI_USE.md` recording material AI assistance and independent checks

Repository paths:

- `analysis.ipynb` - reproducible analytical workflow
- `sql/` - created when the first query is retained
- `outputs/` - created when the first figure or table is generated

---

## Operational definitions

**Pending.** The following must be fixed and implemented before any comparison:

- what counts as a new batter and as settled batting (balls faced at the crease);
- the dismissal-risk numerator and its exposure denominator;
- the scoring-rate numerator and its exposure denominator;
- the innings-phase cut points and why they are appropriate for T20;
- the comparison basis across phases and batter experience;
- exclusions and treatment of data exceptions.

Definitions are not settled by being written here. They become evidence only when implemented, reconciled against the source and shown to use pre-delivery information only.

---

## Planned workflow

1. Parse the nested match JSON into match -> innings -> over -> delivery tables with documented keys.
2. Reconcile innings totals, wickets and legal-ball counts against the source.
3. Build pre-delivery state, including batter balls faced and innings phase.
4. Compare dismissal risk and scoring rate by batter experience and phase.
5. Quantify uncertainty and test sensitivity to definition choices.
6. Recommend and defend one bowling-side intervention.

---

## Findings

**Pending.** No analytical result exists yet.

---

## Limitations and non-claims

**Pending**, to be completed alongside the analysis. At minimum:

- this is observational data; it cannot establish that a tactical choice causes an outcome;
- sparse phase-by-experience cells may limit precision;
- pre-delivery state construction must be checked for leakage;
- the recommendation must state where it may not apply;
- no claim about real-world optimal strategy follows from association alone.

---

## Reproducing the analysis

**Pending.** This section will state the Python environment, package versions, data layout and exact commands once the ingestion layer exists.

---

## AI use

Material AI assistance and the independent checks applied to it are recorded in [`AI_USE.md`](AI_USE.md).
