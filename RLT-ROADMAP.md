# RLT-EMLINT-BENCH-001 — Independent Emlint corpus, release and benchmark replay

**Status:** ROADMAP / NOT_RUN (December 15, 2026)  
**Fork:** https://github.com/thinkthoughts/emlint-bench  
**Pinned baseline:** `02a64fcf1618ef7cfb54a24cea755d7f01b693f0` (fork `main`)  
**Work branch (proposed):** `rlt-emlint-bench-001`  
**Research focus:** Pinned checks, fixture provenance, release comparisons and reproducible metrics

## Question and boundaries

Can we independently reproduce the specified behavior, prove selected mathematical relationships where feasible, and establish a faithful correspondence from upstream claims to pinned executable evidence?

**Scope caution:** A benchmark records tool behavior, not automatically mathematical correctness. Separate `expected outcome`, `actual finding`, `inconclusive`, and `could not run`. Do not alter historical result records. Emlint Bench describes 446 DEMs plus 446 Stim circuits from 223 qLDPC codes; independently verify the manifest count and hashes before using it.

## Upstream entry points

- [`README.md`](https://github.com/thinkthoughts/emlint-bench/tree/main/README.md)
- [`manifests/`](https://github.com/thinkthoughts/emlint-bench/tree/main/manifests/)
- [`schemas/`](https://github.com/thinkthoughts/emlint-bench/tree/main/schemas/)
- [`campaigns/`](https://github.com/thinkthoughts/emlint-bench/tree/main/campaigns/)
- [`results/`](https://github.com/thinkthoughts/emlint-bench/tree/main/results/)
- [`workloads/`](https://github.com/thinkthoughts/emlint-bench/tree/main/workloads/)

## Milestones

### RLT-EMLINT-BENCH-001-001A

Pin repo and Emlint v0.2.8 source/build, Stim and Python versions, hashes and corpus manifest; run the smoke campaign.

**Gate:** record exact commands, inputs, outputs and verdicts; proceed to the next phase only with its limitations explicitly documented.

### RLT-EMLINT-BENCH-001-001B

Audit the 223-code / 892-artifact manifest claim, SHA-256 checks, seed controls and deterministic regeneration; record absent external corpus assets as BLOCKED.

**Gate:** record exact commands, inputs, outputs and verdicts; proceed to the next phase only with its limitations explicitly documented.

### RLT-EMLINT-BENCH-001-001C

Replay bounded benchmark subsets with reported timings, peak memory, exit codes, per-check outputs, report layer and context.

**Gate:** record exact commands, inputs, outputs and verdicts; proceed to the next phase only with its limitations explicitly documented.

### RLT-EMLINT-BENCH-001-001D

Compare fixed inputs across releases, inspect seeded defects and newly introduced corner cases; independently adjudicate behavioral changes against specification.

**Gate:** record exact commands, inputs, outputs and verdicts; proceed to the next phase only with its limitations explicitly documented.

### RLT-EMLINT-BENCH-001-001E

Publish a reproducible report without rewriting upstream historical data; link every finding to an exact fixture, source commit and command.

**Gate:** record exact commands, inputs, outputs and verdicts; proceed to the next phase only with its limitations explicitly documented.

## RLT evidence and verdict contract

The four records are: **convention** (the language, model and assumptions), **written expression** (exact artifact under inspection), **proved relationship** (formal or independently established result and its scope), and **physical record** (execution logs, inputs, outputs, manifests and hashes). A successful runtime is not a proof of the mathematical claim. Every result records the input hash, source SHA, toolchain, command, expected outcome, observed outcome, kernel/validator and reviewer independence.

Use **PASS**, **FAIL**, **BLOCKED**, **INCONCLUSIVE**, **NOT_RUN**. Separately track upstream acceptance, independent reproducibility, and proof status. No completed RLT tests or proofs are asserted by this roadmap.

## Research artifact layout (planned)

```text
research/rlt-emlint-bench-001/
  README.md
  manifest.json
  input-hashes.txt
  oracle/
  lean/
  fixtures/
  logs/
  results.jsonl
  SHA256SUMS
  REPORT.md
```

At minimum REPORT.md will give the pinned source and versions, verdict rules, per-kernel/replay counts, and an unchanged list of disagreements. Publish failed or blocked checks as findings, not omissions.

## Attribution and upstream practice

Upstream research and software remain credited to their respective maintainers and contributors. Develop independent RLT artifacts in a dedicated branch; do not alter upstream-derived semantics while establishing the baseline. No upstream issue, PR, or public claim of a defect is warranted by this roadmap alone.


## First concrete task

Freeze and replay milestone 001A, then prepare a bounded sample for independent comparison. The roadmap is not evidence that these actions have already been executed.
