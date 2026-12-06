# Evaluation

This skill ships with 10 evaluation cases: 6 normal, 2 edge, 2 adversarial.

- `cases.yaml` — each case has an input, expected behaviour, pass criteria, and a critical flag.
- `results/summary.md` — the latest result. Published only after the gate passes.

Run each case against the skill with your agent. A case passes when the output meets every
`pass_criteria` entry. Critical cases must pass.

Status: needs review — 8/10 cases, mean score 80.1.
