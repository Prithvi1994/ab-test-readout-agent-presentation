# Q&A prep — anticipated follow-ups, answered in advance

## "Why not just let the LLM compute the lift directly?"

Because a plausible wrong number is worse than a refusal in an experimentation tool — a model
asked to self-report a percentage will produce one even when it's wrong, and nothing downstream
catches it. Determinism in the stats layer means the content is reproducible and auditable: the
sweep result carries a content hash, so two runs against the same data produce the same bytes.

## "Why not let the model write SQL — isn't a fixed toolset less flexible?"

Deliberate trade. The agent calls from a fixed, predefined toolset (`drilldown(dim, value)`,
`trend(window)`, `compare(...)`) rather than generating SQL, so an entire class of risk never
has to be defended against after the fact — injection, unsafe joins, wrong-grain aggregation,
disallowed column exports. The cost is real: a new kind of question the toolset doesn't cover
needs a new tool shipped, not just a new prompt. That's an accepted trade for a domain where a
wrong number is a bad business decision, not a UX inconvenience — flexibility is capped
deliberately at the boundary of what's provably safe to execute.

## "How do you stop the model from hallucinating an argument, like a wrong SBU name?"

Every tool argument is checked against a cached, periodically-refreshed list of the view's
actual distinct values before the call executes — a drilldown request for an SBU name that's
close-but-wrong or doesn't exist at all is rejected at this gate, not downstream as an empty or
silently-wrong result the analyst has to notice themselves. The list is cached and refreshed on
a schedule rather than queried live per call, because dimension vocabularies change far less
often than the underlying readout data — a deliberate latency/freshness trade, not an oversight.

## "What if the distinct-values cache goes stale — a new SBU just got added?"

**Intentionally left open — answer with the real refresh cadence and failure behavior**: how
often the cache refreshes, and whether a request for a genuinely-new-but-not-yet-cached value
fails closed (rejected until the next refresh) or triggers an on-demand refresh. State whichever
is actually true, consistently — this is exactly the kind of edge a project-deep-dive round
probes for.

## "What would break at 10x the scale?"

The per-user row path is fine at tested row counts, but at real large-scale volume (tens of
millions of assigned users per experiment), pulling per-user rows into process memory for the
lift calculation would need to move into the SQL layer — aggregate sufficient statistics in
BigQuery, not collect raw rows. That's a genuine redesign point, not a tuning knob, and worth
naming unprompted — it shows you know where your own design ends.

## "Which decisions were yours vs. inherited?"

Be precise here regardless of actual history — this is the single most heavily scored
dimension in a project-deep-dive round. If the stats engine or semantic-layer integration
pre-existed and the addition is the agentic chat/UI composition layer, say exactly that: "the
deterministic core — SRM, lift, CI — I inherited/extended; the part I own end-to-end is the
chat surface, the tool-calling layer, and the argument-grounding gate that makes it safe to let
an LLM drive a fixed toolset at all." Do not blur this; a vague answer here is the single
biggest score-killer.

## "Walk me through a time a customer's constraint shaped a design choice."

The constraint was the company's own trust bar for shipping decisions on promo/pricing/checkout
experiments — a wrong lift number isn't a cosmetic bug, it's a bad business decision at scale.
That constraint is why the architecture is deny-by-default (fail closed on anything ambiguous)
rather than best-effort, and why the agent calls fixed tools instead of generating queries.

## "How do you know it's actually working, not just passing your own tests?"

Known-fixture ground truth with a *planted* effect size (e.g., a fixture with a known +15%
purchase lift, +27.7% GMV-per-user, and a deliberately planted SRM trap at 62/38 that must force
a `HOLD` verdict regardless of how good the lift looks). That's effect-recovery testing, not
just "the code runs" — testing against a known answer planted deliberately, a stronger claim
than "the tests pass."

## "Why Postgres for the metadata registry instead of BigQuery's own INFORMATION_SCHEMA?"

**Intentionally left open — answer with the real reason, not a generic one**: existing infra,
lower latency for a small lookup table, org ownership boundaries, or the need to version which
view is *currently* authoritative for a domain in a way BigQuery's schema catalog doesn't give
for free. Decide which is actually true before the interview and say that one, consistently.

## "What's in the structured-output schema, concretely?"

**Intentionally left open — answer with the real schema, not a reconstruction**: at minimum it
should name panel type (enum), source API (enum, not a free string), and the input parameters
for that API (experiment id, dim cut, daily/cumulative flag, date range). If there's a
validation step that rejects an operation naming an API/panel pair that doesn't exist, say so
explicitly — that's another gate in the same family as the argument-grounding check.

## General follow-up pattern to expect

A project-deep-dive round interrogates one project for 45–60 minutes. It is not looking for a
polished story — it is looking for the edges of your understanding. Expect: "why this
technology over that one," "what were the failure modes," "how did you monitor it," "what broke
when it scaled," "what debt did you introduce and why." A confident, specific answer to the
first question earns a harder second question on the same topic — that's the format working as
intended, not a sign you answered wrong.
