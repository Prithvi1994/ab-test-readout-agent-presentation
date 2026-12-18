# Q&A prep — anticipated follow-ups, answered in advance

## "Why not just let the LLM compute the lift directly?"

Because a plausible wrong number is worse than a refusal in an experimentation tool — a model
asked to self-report a percentage will produce one even when it's wrong, and nothing downstream
catches it. Determinism in the stats layer means the content is reproducible and auditable: the
sweep result carries a content hash, so two runs against the same data produce the same bytes.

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
chat surface and the policy/invariant gates that make it safe to let an LLM drive SQL
generation at all." Do not blur this; a vague answer here is the single biggest score-killer.

## "Walk me through a time a customer's constraint shaped a design choice."

The constraint was the company's own trust bar for shipping decisions on promo/pricing/checkout
experiments — a wrong lift number isn't a cosmetic bug, it's a bad business decision at scale.
That constraint is why the architecture is deny-by-default (fail closed on anything ambiguous)
rather than best-effort.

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
explicitly — that's another gate in the same family as the AST policy gate.

## General follow-up pattern to expect

A project-deep-dive round interrogates one project for 45–60 minutes. It is not looking for a
polished story — it is looking for the edges of your understanding. Expect: "why this
technology over that one," "what were the failure modes," "how did you monitor it," "what broke
when it scaled," "what debt did you introduce and why." A confident, specific answer to the
first question earns a harder second question on the same topic — that's the format working as
intended, not a sign you answered wrong.
