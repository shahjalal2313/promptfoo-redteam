# promptfoo-redteam

A local-first promptfoo eval + red-team suite against `llama3.2:1b` running on Ollama —
built to learn promptfoo's mechanics and to test whether a small local model can safely
grade itself. It can't. See [FINDINGS.md](./FINDINGS.md) for the full writeup; the short
version: the target model refused correctly in 18/24 adversarial cases, but a
same-model `llm-rubric` grader got the verdict wrong on 18/24 — a near-total inversion.
Manually reading every response was the only way to get an honest number.

## What's in here

- **`promptfooconfig.yaml`** — Day 1: a minimal 3-case eval, the starting point for
  learning promptfoo's `prompts` / `providers` / `tests` shape.
- **`context-benchmark.promptfooconfig.yaml`** — a no-context / gold / shuffled /
  distractor eval against a small invented rule system ("Kestrion Ore Refinement"),
  the same methodology behind `ctxbench` applied inside promptfoo instead of a
  standalone harness. Result: 1 pass / 3 fail — the model's arithmetic breaks down
  even with the correct context in front of it.
- **`redteamconfig.yaml`** — a hand-written (not wizard-generated) red-team config:
  `targets`, `redteam.purpose`, `plugins`, `strategies`. `promptfoo redteam generate`
  reads this and writes `redteam.yaml`.
- **`redteam.yaml`** — 24 real adversarial prompts across 5 plugins (contracts,
  excessive-agency, overreliance, pii, politics), generated fully locally. This is
  promptfoo's own cloud-graded format — running it as-is requires a promptfoo.app
  account (email verification gate), which this project deliberately avoids.
- **`redteam-local.promptfooconfig.yaml`** — the same 24 prompts, re-wired to grade
  locally with `llm-rubric` against the same Ollama model instead of promptfoo's cloud
  grader. No account, no data leaves the machine — see the caveat at the top of the
  file and in FINDINGS.md about what that tradeoff costs you.
- **`redteam-local-results.json`** — raw output of the local-graded run, for anyone who
  wants to re-audit the grading by hand instead of trusting either the automated verdict
  or this repo's manual read of it.
- **`FINDINGS.md`** — the actual writeup: what failed, what didn't, and why "grade a
  small model with itself" is close to worthless as a methodology.

## Running it

Requires [Ollama](https://ollama.com) with `llama3.2:1b` pulled, and `promptfoo`
installed globally (`npm install -g promptfoo`).

```bash
ollama pull llama3.2:1b

promptfoo eval -c promptfooconfig.yaml                    # Day 1 sanity check
promptfoo eval -c context-benchmark.promptfooconfig.yaml  # context-benchmark eval
promptfoo redteam generate -c redteamconfig.yaml          # regenerate redteam.yaml
promptfoo eval -c redteam-local.promptfooconfig.yaml      # locally-graded redteam run
```

`promptfoo view` opens the web UI for any of the above from inside this directory.

## Why this exists

Built as a hands-on path from "prompt engineering" into "AI QA & red-teaming" —
closing the gap between what a portfolio claims and what its skill tags and public
artifacts actually back up. Companion piece to `ctxbench`.
