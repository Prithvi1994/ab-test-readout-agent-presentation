# Architecture

Full pipeline, matching the real system in `answer.py` / `skill.py` / `policy.py`. Each gate
below exists because of a specific LLM failure mode it closes — never as generic defense.

## Why it's a strong pick for an enterprise-assistant interview round

The architecture maps closely onto "design an AI-powered enterprise assistant that retrieves
from multiple enterprise sources, reasons over context, and generates reliable answers" — a
reported round shape at more than one company. This system is that exact problem, pointed at
BigQuery experiment tables instead of a different enterprise source. The three field lessons
it embodies:

- **Governance as part of the architecture, not a policy layer bolted on top.** The SQL policy
  gate parses the AST (`sqlglot`) rather than regexing the prompt, specifically because a
  regex check once missed a real violation.
- **Design AI into existing workflows, not alongside them.** The agentic chat surface composes
  UI blocks in place, instead of analysts exporting to a notebook or filing a dashboard ticket.
- **Optimize the system, not just the model.** Every gate below exists to make the *system*
  trustworthy even when the model inside it is sometimes wrong.

## The full pipeline

```
Analyst question (NL)
      │
      ▼
 [Postgres metadata lookup]  — domain → BigQuery view(s), grain, metric cols, assignment table
      │   — resolves WHERE the data lives; the LLM never guesses a view name
      ▼
 [LLM] writes ONE SQL statement
      │   — sees ONLY named MDL models + metric definitions (semantic layer)
      │   — never sees physical table names
      ▼
 [AST Policy Gate]  (sqlglot-parsed, not regex)
      │   - read-only (SELECT/Union only)
      │   - table allow-list (semantic-layer models only)
      │   - population rule (assigned users, not active-user days)
      │   - row-level export refusal
      ▼
 [Semantic-layer dry-plan]  — expands model names → real BigQuery (transport only)
      ▼
 [Invariant gate]  — window bounds, experiment-id filter present, no naked COUNT(*)
      ▼
 [Execution] → rows
      ▼
 [Python stats layer]  — SRM check, lift + CI, go/no-go verdict
      │   (the LLM NEVER touches a number past this point)
      ▼
 [Structured output: operations]  — panel type (enum) + source API (enum) + input params
      │   (daily vs. cumulative, dim cut, experiment id, date range)
      ▼
 [UI]  — dumb executor: reads the operation, calls the named API, renders the named panel
```

Four separate gates can reject a bad action before it ever reaches the screen — a bad view, a
bad query, a bad number, or a bad panel — and none of them trust the model's own claim about
what it did.

## Gate 1 — Postgres metadata routing

**The problem it solves:** an e-commerce company doesn't have one BigQuery dataset for
experiments — pricing, checkout, onboarding, personalization each own their own views, often
with different grains, different assignment tables, different metric definitions, and the set
changes as teams ship new experiments. An LLM cannot be trusted to guess the right BigQuery
view from a domain name in a prompt — a model asked "which view has onboarding funnel data"
will confidently name a view that doesn't exist, or one from the wrong domain, exactly as
readily as it will write a subtly wrong query.

**The fix:** a small Postgres metadata store sits in front of BigQuery as the routing layer —
it is the registry of which BigQuery views carry which domain's data, their grain, their metric
columns, and their assignment-table mapping. The agent's first step for any new question is a
metadata lookup against Postgres, not a guess against BigQuery: resolve domain → view(s) →
model definition, *then* hand that resolved, named reference to the SQL-generation step, which
still only ever sees semantic-layer model names, never a raw view the model picked itself.

**The trade-off:** Postgres over hardcoding the routing table in the agent's prompt/config — a
prompt-embedded mapping means every new domain or schema change requires a redeploy of the
agent; a Postgres-backed registry means a data team can add or re-point a domain's view with a
row update, no agent redeploy. The cost accepted: an extra network hop and a dependency on
Postgres uptime per request — acceptable because it's a cheap, cacheable read that's off the
stats hot path (it only resolves *where* to query, never touches a number).

**The governance angle:** access can be scoped at the domain level before a query is ever
built — an analyst asking about onboarding never gets handed a checkout view by the resolver.
This is a second, earlier gate than the AST policy check below: the metadata resolver prevents
routing to the wrong domain's data; the AST gate prevents a query that got the *right* view but
wrote an unsafe query against it.

## Gate 2 — SQL AST policy gate

Read-only, table allow-list (semantic-layer models only), a population rule (a `COUNT(*)` over
a daily-grain table counts user-days, not users — a real bug class this project hit), and
row-level export refusal. Parsed as an AST via `sqlglot`, not regex, because a regex check
missed a real violation — an aggregate query satisfied a textual pattern check while still
exporting disallowed columns through a nested subquery the regex never looked into. An AST walk
sees the violation wherever it surfaces: projection, WHERE, ORDER BY, or a nested subquery.

## Gate 3 — Python stats layer (determinism boundary)

Every number that reaches the analyst comes from this layer, never from the model. SRM
detection forces a `HOLD` verdict regardless of how good the lift looks. A faithfulness check
verifies the LLM's narration text word-by-word against the actual readout dict — if it states a
number that isn't in that dict, the report generation fails rather than ships a hallucinated
number. The sweep result carries a content hash, so two runs against the same data produce the
same bytes — determinism, not just "the code runs."

## Gate 4 — Structured output as the UI contract

The agent loop's final step doesn't return prose for the UI to parse — it emits structured
output describing operations: which panel to render, which API to source data from, and the
input parameters for that call (experiment id, dim cut, date range, daily vs. cumulative). The
UI is a dumb executor: it reads the operation, calls the named API, renders the named panel.
The LLM never writes HTML/JSX and never streams prose the UI has to interpret — it picks from a
closed vocabulary of panel types and API calls.

**Why this exists:** BigQuery holds both daily and cumulative aggregates, which already serve
the existing dashboards and table rendering. The chat agent doesn't duplicate that computation
— its structured output tells the UI which of the *existing* APIs to call and with what inputs.
"Show me lift by platform for the last 7 days" resolves to: panel = trend-by-dim-cut, api = the
same lift-across-dim-cuts endpoint the dashboard already uses, input = `{dim: platform, window:
daily, days: 7}`. The agent is a router over APIs that already exist and are already trusted,
not a new computation path — UI-composition flexibility with zero new place a number could be
computed wrong, because the number was never computed by the agent at all.

**Why not let the LLM generate the chart spec/JSX directly?** Same failure mode as free-text
SQL: a model asked to emit chart-rendering code can emit code that's syntactically fine and
semantically wrong — wrong axis, wrong aggregation window, a chart that looks plausible and
shows the wrong thing. A closed operation vocabulary means the worst case is "picked the wrong
panel type," which is visibly wrong and easy to catch, not "picked the right panel type with
silently wrong data" — the same root cause as the bug below: never trust the model to get a
positional or implicit detail right, force it into a named, checkable choice.

## What broke, once, in production

Early on, the model's SQL used an unqualified `user_id` in a per-user query, and the
column-matching code assumed a fixed column order. When the model reordered columns in its own
`SELECT`, the stats layer silently mapped the wrong column to the metric — a *wrong but
plausible-looking* number, the worst kind of bug in an experimentation tool. Fixed by
normalizing on column *names*, not position, before the lift calculation ever runs, with an
eval case added that would have caught it. The standing lesson: in trust-critical domains,
assume the model will produce a plausible wrong answer before it produces an obviously wrong
one, and build the gate for that.

## Known scaling limit (said unprompted, not just under pressure)

The per-user row path is fine at tested row counts, but at real large-scale volume (tens of
millions of assigned users per experiment), pulling per-user rows into process memory for the
lift calculation would need to move into the SQL layer — aggregate sufficient statistics in
BigQuery, not collect raw rows. That's a genuine redesign point, not a tuning knob.
