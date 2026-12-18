# Presentation script — three lengths, scaled to the room

Build in layers, not as two separate talks. Every section opens with a sentence a
non-technical stakeholder can repeat, then goes one layer down for an engineer. The trap: pitch
the whole talk at one depth and either the business person gets nothing to evaluate, or the
engineer loses interest after the second sentence.

## 30 seconds — the "what do you do" opener

> Analysts at an e-commerce company run dozens of A/B tests a week — pricing, personalization,
> checkout changes — across domains like onboarding and p13n. I built an agent that turns a raw
> experiment registry into a trustworthy readout: it checks sample-ratio mismatch, computes lift
> with confidence intervals, and enforces a go/no-go verdict — and it never lets an LLM touch a
> number. On top of that I added a chat interface where analysts compose the UI blocks they need
> on demand, instead of waiting on a dashboard request.

## 2 minutes — add the constraint and the key decision

> The real constraint was trust, not scale. If a model can write SQL, it can also write *wrong*
> SQL that looks plausible — a `COUNT(*)` over a daily-grain table silently counts user-days
> instead of users, which inflates your denominator and makes an experiment look more powerful
> than it is. That's a bug class I actually hit. So the architecture splits the agent into two
> halves: the LLM generates SQL against a semantic layer — it never sees physical tables, only
> named models and metric definitions — and then a policy gate parses the resulting SQL as an
> AST and rejects it if it touches a table outside the model, runs a raw `COUNT(*)` over the
> wrong grain, or tries to export row-level user data. Every number that reaches the analyst
> comes from a Python stats layer, never from the model. The content is gated by what I call a
> faithfulness check: the LLM's narration text is checked word-by-word against the actual
> readout dict, and if it states a number that isn't in that dict, the report generation fails
> rather than ships a hallucinated number.

## 5 minutes — add the agentic chat/UI feature, what broke, and the outcome

> On top of the deterministic readout, I built the part I actually want to show you: a chat
> surface where an analyst can ask something like "show me the lift broken out by platform for
> the last 7 days" and the agent composes the UI block live — picks the right chart, the right
> slice, pulls from the same gated dict — instead of filing a ticket for a dashboard change. The
> governance travels with it: the agent won't broaden past a cell-size floor automatically,
> won't answer across two experiments at once because lift across different randomizations is
> meaningless, and refuses outright if someone asks it to list users by name. Those are three
> real refusal cases in my eval suite, not hypotheticals.
>
> What broke, concretely: early on, the model's SQL used an unqualified `user_id` in a per-user
> query and my column-matching code assumed a fixed order — when the model reordered columns in
> its own SELECT, the stats layer silently mapped the wrong column to the metric, which produces
> a *wrong but plausible-looking* number, the worst kind of bug in an experimentation tool. I
> fixed it by normalizing on column *names*, not position, before the lift calculation ever
> runs, and added an eval case that would have caught it. That's the lesson I'd bring to a
> customer: in regulated or trust-critical domains, assume the model will produce a plausible
> wrong answer before it produces an obviously wrong one, and build the gate for that.
>
> Today: 26 of 26 effect-recovery checks pass against known-fixture ground truth, 22 of 22 pass
> on the sweep's truth/trap/refusal battery — re-run live, not stale numbers. The system fails
> closed on an unknown experiment, an unknown metric, or a cross-experiment lift request, by
> design, not by accident.

## One-sentence switch for a non-technical stakeholder mid-conversation

> Think of it as a fact-checker standing between the AI and the business decision — the AI
> drafts the question, but a separate, dumb, completely predictable layer checks the math before
> anyone acts on it.
