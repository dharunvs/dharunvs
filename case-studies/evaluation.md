# Reproducible evaluation methodology

This is a proposed measurement protocol, not a report of completed experiments.

## Noxyn

1. Build a versioned synthetic fixture set containing at least 20 documented mismatches and 20 clean controls.
2. Freeze the expected outcomes before running either variant. Keep the evaluator independent of model input.
3. Compare deterministic-only and AI-assisted analysis on identical fixtures.
4. Match findings to ground truth using a fixed rule; record duplicates, false positives and missed issues.
5. Publish precision, recall, F1, p50/p95 elapsed time, model usage and cost assumptions. Repeat runs where model output is variable.
6. Record failures, excluded runs with reasons, and configuration, fixture and commit versions.

## Journey

1. Choose 10–20 versioned tasks on disposable public or synthetic repositories. Each task needs a testable outcome and explicit architecture constraints.
2. Compare a baseline coding agent with the same agent supplied with curated decision context. Reset the workspace each run; hold model version, tool access, budget and time limits constant.
3. Grade with hidden tests and a fixed architecture rubric. Record completed tasks, violated constraints, relevant context recall, token usage, cost and elapsed time.
4. Repeat each condition at least three times where feasible, report paired results and variability, and retain failed runs.
5. Do not generalize from a small fixture set to all coding tasks.

## Results template

| Project | Commit / fixture version | Baseline | Variant | Metric | Repeats | Result |
| --- | --- | --- | --- | --- | --- | --- |
| Noxyn | Pending | Deterministic | AI-assisted | Precision / recall | Pending | Not measured |
| Journey | Pending | No curated context | Curated context | Task success / violations | Pending | Not measured |

Never use private client code, secret credentials or unapproved customer data in public benchmark artifacts. Publish only reviewed fixtures, configuration, anonymized measurements and known limitations.
