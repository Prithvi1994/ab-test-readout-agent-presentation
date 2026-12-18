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

> The real constraint was trust, not scale. A model asked to write its own query can write a
> *wrong* one that looks plausible — a `COUNT(*)` over a daily-grain table silently counts
> user-days instead of users, which inflates your denominator and makes an experiment look more
> powerful than it is. That's a bug class I wanted to design out entirely, not catch after the
> fact. So the agent never writes SQL at all — it calls from a fixed, predefined toolset:
> drilldown by a dimension, trend over a window, compare experiments. Its only job is picking
> the right tool and filling in arguments, and every argument is checked against a cached,
> periodically-refreshed list of the view's real distinct values before the call runs — a
> hallucinated SBU name or dimension value gets rejected before it ever reaches BigQuery. Every
> number that reaches the analyst comes from a Python stats layer, never from the model. The
> content is gated by what I call a faithfulness check: the LLM's narration text is checked
> word-by-word against the actual readout dict, and if it states a number that isn't in that
> dict, the report generation fails rather than ships a hallucinated number.

## 5 minutes — add the agentic chat/UI feature and the outcome

> On top of the deterministic readout, I built the part I actually want to show you: a chat
> surface where an analyst can ask something like "show me the lift broken out by platform for
> the last 7 days" and the agent composes the UI block live — picks the right chart, the right
> slice, pulls from the same gated dict — instead of filing a ticket for a dashboard change. The
> governance travels with it: the agent won't broaden past a cell-size floor automatically,
> won't answer across two experiments at once because lift across different randomizations is
> meaningless, and refuses outright if someone asks it to list users by name. Those are three
> real refusal cases in my eval suite, not hypotheticals.
>
> The trade I made deliberately: a fixed toolset is less flexible than free-form query
> generation — a new kind of question the toolset doesn't cover needs a new tool shipped, not
> just a new prompt. I accepted that because in this domain a wrong number is a bad business
> decision, not a UX inconvenience. Capping flexibility at the boundary of what's provably safe
> to execute was the right trade.
>
> Today: 26 of 26 effect-recovery checks pass against known-fixture ground truth, 22 of 22 pass
> on the sweep's truth/trap/refusal battery — re-run live, not stale numbers. The system fails
> closed on an unknown experiment, an unknown metric, or a cross-experiment lift request, by
> design, not by accident.

## One-sentence switch for a non-technical stakeholder mid-conversation

> Think of it as a fact-checker standing between the AI and the business decision — the AI
> drafts the question, but a separate, dumb, completely predictable layer checks the math before
> anyone acts on it.
