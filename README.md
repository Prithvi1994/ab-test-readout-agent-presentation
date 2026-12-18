# AB-Test Readout Agent — Project Presentation

An interview-ready presentation package for a governed, agentic A/B-test readout system built
for e-commerce experimentation (pricing, checkout, onboarding, personalization domains).

This repo documents the architecture, the design decisions, and the Q&A prep for presenting
the project in a technical/mixed-audience interview round — written for a **Principal Forward
Deployed Engineer** loop, but the material generalizes to any project-deep-dive round that
scores ownership, trade-off calibration, and judgment under constraint.

## What the system does

Analysts run dozens of A/B tests a week across domains. This agent turns a raw experiment
registry into a trustworthy readout — sample-ratio-mismatch (SRM) detection, lift with
confidence intervals, and a go/no-go verdict — **without ever letting an LLM touch a number**.
On top of the deterministic readout core, a chat interface lets analysts compose UI blocks on
demand ("show me lift by platform for the last 7 days") instead of filing a dashboard-change
ticket.

## Why it's governed, not just automated

The agent **never writes SQL**. It calls from a fixed, predefined toolset (e.g.
`drilldown(dim, value)`, `trend(window)`, `compare(...)`) — the LLM's only job is picking the
right tool and filling in arguments, which are validated against a cached, periodically-
refreshed list of the view's real distinct values before any call executes. Every remaining
layer in the pipeline exists because of a specific failure mode an LLM can produce confidently
and wrong — never because of a generic "add guardrails" instinct. See
[`docs/architecture.md`](docs/architecture.md) for the full gate-by-gate pipeline.

```
Analyst question (NL)
      │
      ▼
 [Postgres metadata lookup]   — domain → BigQuery view(s), grain, metric cols, assignment table
      ▼
 [LLM] picks a tool + arguments from a FIXED, predefined toolset — never generates SQL
      ▼
 [Argument grounding gate]   — each arg checked against cached distinct values of the view
      ▼
 [Tool call]   — fixed, pre-written parameterized query per tool
      ▼
 [Execution] → rows
      ▼
 [Python stats layer]   — SRM check, lift + CI, go/no-go verdict (LLM never touches a number)
      ▼
 [Structured output: operations]   — panel type (enum) + source API (enum) + input params
      ▼
 [UI]   — dumb executor: reads the operation, calls the named API, renders the named panel
```

## Contents

- [`docs/project-deep-dive.html`](docs/project-deep-dive.html) — **the main deck** (open in a
  browser, arrow-key/click navigable, dark theme): the whole project end to end — outcome,
  constraint, architecture (6-stage diagram + per-gate detail), evals/tracing (one section
  among several, not the whole deck), ownership/trade-offs, scaling limit, close.
- [`docs/evals-and-tracing.html`](docs/evals-and-tracing.html) — deep-dive on evals/tracing only,
  useful if that round specifically probes methodology. Grounded in Anthropic's agent-eval
  framework, Ragas faithfulness, and OpenTelemetry GenAI semantic conventions.
- [`docs/architecture.md`](docs/architecture.md) — full pipeline, each gate and the specific
  failure mode it closes (domain routing, fixed toolset + argument grounding,
  structured-output UI contract).
- [`docs/presentation-script.md`](docs/presentation-script.md) — three pre-built lengths
  (30s / 2min / 5min), scaled for the room.
- [`docs/qa-prep.md`](docs/qa-prep.md) — anticipated follow-ups with answers, plus the honest
  "say what you'd check" gaps left open intentionally rather than guessed.
- [`docs/scoring-rubric.md`](docs/scoring-rubric.md) — the project-deep-dive scoring framework
  this material is built against (ownership depth, trade-off calibration, judgment under
  constraint, communication range), sourced from public FDE/project-round interview reports.

## Evaluation discipline

The readout core is tested against known-fixture ground truth with a *planted* effect size and
a deliberately planted SRM trap that must force a `HOLD` verdict regardless of how good the lift
looks — effect-recovery testing, not just "the code runs." Current state: 26/26 verify checks,
22/22 truth/trap/refusal battery checks passing.

## Scope note

This is presentation material, not the production system — the underlying agent lives in a
private/separate codebase. Code excerpts referenced here (`policy.py`, `answer.py`, `skill.py`)
describe real design decisions; this repo does not vendor the implementation.
