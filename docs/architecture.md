# Architecture

Full pipeline, matching the real system in `answer.py` / `skill.py` / `policy.py`. Each gate
below exists because of a specific LLM failure mode it closes — never as generic defense.

**Core design choice: the agent never writes SQL, ever.** It calls from a fixed, predefined
toolset (e.g. `drilldown(dim, value)`, `trend(window)`, `compare(...)`). The LLM's only job is
picking the right tool and filling in arguments — not generating a query. Arguments are
validated against a cached, periodically-refreshed list of the view's actual distinct values
before the tool runs, so a hallucinated SBU name or dimension value is caught before any API
call executes, not after.

## Why it's a strong pick for an enterprise-assistant interview round

The architecture maps closely onto "design an AI-powered enterprise assistant that retrieves
from multiple enterprise sources, reasons over context, and generates reliable answers" — a
reported round shape at more than one company. This system is that exact problem, pointed at
BigQuery experiment tables instead of a different enterprise source. The three field lessons
it embodies:

- **Governance as part of the architecture, not a policy layer bolted on top.** No SQL
  generation step exists to police — the governance decision happened one layer earlier, in
  the choice to use a closed tool vocabulary with grounded arguments, not in catching a bad
  query after the fact.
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
 [LLM] selects a tool + arguments from a FIXED, predefined toolset
      │   — e.g. drilldown(dim=sbu, value=...), trend(window=...), compare(...)
      │   — never generates SQL, never sees physical table or column names
      ▼
 [Argument grounding gate]  — each argument checked against a cached, periodically-refreshed
      │   list of the view's actual distinct values (e.g. real SBU names)
      │   — a hallucinated or out-of-domain value is rejected before the tool call executes
      ▼
 [Tool call]  — fixed, pre-written parameterized query per tool; no per-request query generation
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

Five separate gates can reject a bad action before it ever reaches the screen — a bad view, a
bad tool argument, a bad number, or a bad panel — and none of them trust the model's own claim
about what it did.

## Gate 1 — Postgres metadata routing

**The problem it solves:** an e-commerce company doesn't have one BigQuery dataset for
experiments — pricing, checkout, onboarding, personalization each own their own views, often
with different grains, different assignment tables, different metric definitions, and the set
changes as teams ship new experiments. An LLM cannot be trusted to guess the right BigQuery
view from a domain name in a prompt — a model asked "which view has onboarding funnel data"
will confidently name a view that doesn't exist, or one from the wrong domain, exactly as
readily as it will pick a wrong tool argument.

**The fix:** a small Postgres metadata store sits in front of BigQuery as the routing layer —
it is the registry of which BigQuery views carry which domain's data, their grain, their metric
columns, and their assignment-table mapping. The agent's first step for any new question is a
metadata lookup against Postgres, not a guess against BigQuery: resolve domain → view(s) →
model definition, *then* hand that resolved, named reference to the tool-selection step, which
still only ever picks from a fixed, predefined toolset — never a raw view the model picked
itself.

**The trade-off:** Postgres over hardcoding the routing table in the agent's prompt/config — a
prompt-embedded mapping means every new domain or schema change requires a redeploy of the
agent; a Postgres-backed registry means a data team can add or re-point a domain's view with a
row update, no agent redeploy. The cost accepted: an extra network hop and a dependency on
Postgres uptime per request — acceptable because it's a cheap, cacheable read that's off the
stats hot path (it only resolves *where* to query, never touches a number).

**The governance angle:** access can be scoped at the domain level before a query is ever
built — an analyst asking about onboarding never gets handed a checkout view by the resolver.
This is a second, earlier gate than the argument-grounding check below: the metadata resolver
prevents routing to the wrong domain's data; the grounding gate prevents a tool call that got
the *right* view but was given an argument value that doesn't actually exist in it.

## Gate 2 — Fixed toolset + argument grounding (no SQL generation)

The agent never writes SQL. It picks from a fixed, predefined set of tools — `drilldown(dim,
value)`, `trend(window)`, `compare(...)`, and similar — each backed by a pre-written,
parameterized query that never changes shape per request. The LLM's only decision is which
tool to call and what arguments to fill in. This closes an entire class of risk SQL-generation
approaches have to defend against after the fact (injection, unsafe joins, naked `COUNT(*)`
over the wrong grain, disallowed column exports) by never creating the surface in the first
place.

**Argument grounding:** before a tool call executes, each argument is checked against a
cached, periodically-refreshed list of the view's actual distinct values (e.g. the real set of
SBU names). A drilldown request for `sbu="Consumer Electronic"` (close but wrong) or a
hallucinated SBU that doesn't exist gets rejected at this gate, before any API call — not
caught downstream as an empty or wrong result the analyst has to notice themselves.

**Why cached, not live-queried per call:** the distinct-value list is refreshed periodically
rather than queried live against BigQuery on every tool call — a deliberate latency/freshness
trade-off, since dimension vocabularies (SBU names, product lines) change rarely compared to
the readout data itself.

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

**Why not let the LLM generate the chart spec/JSX directly?** Same failure mode the fixed
toolset avoids one layer down: a model asked to emit chart-rendering code can emit code that's
syntactically fine and semantically wrong — wrong axis, wrong aggregation window, a chart that
looks plausible and shows the wrong thing. A closed operation vocabulary means the worst case is
"picked the wrong panel type," which is visibly wrong and easy to catch, not "picked the right
panel type with silently wrong data" — never trust the model to get a positional or implicit
detail right, force it into a named, checkable choice, at every layer of the pipeline.

## Known scaling limit (said unprompted, not just under pressure)

The per-user row path is fine at tested row counts, but at real large-scale volume (tens of
millions of assigned users per experiment), pulling per-user rows into process memory for the
lift calculation would need to move into the SQL layer — aggregate sufficient statistics in
BigQuery, not collect raw rows. That's a genuine redesign point, not a tuning knob.
