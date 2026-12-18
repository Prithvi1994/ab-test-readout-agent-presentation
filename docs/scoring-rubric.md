# Scoring rubric this material is built against

Sourced from public project-deep-dive / FDE project-round interview reports (Cognition, Cohere,
OpenAI FDE rounds; the cross-company project-deep-dive pattern reported at Anthropic, Google,
Stripe, Databricks). Two frameworks, combined, because no single company publishes its literal
rubric.

## Narrative structure (the "build in layers" framework)

Outcome first (who, what it cost, what changed, a number) → the constraint that shaped
everything, in the customer's words → one diagram, one decision, the options weighed and why
the winner won, then signpost the layer change ("here's how it works underneath") → your part,
in one precise sentence → what broke, how you found it, what you changed → close on the outcome
again, and what's next.

In follow-up questions, answer at the asker's layer: business terms first for an executive,
then offer detail on request; mechanism and a drawable diagram for an engineer. When a question
probes your part specifically, be exact about what was decided versus inherited. When you don't
know something, say what you'd check — that is a stronger answer than a confident guess.

## Four scored dimensions (the cross-company project-deep-dive rubric)

1. **Depth of ownership.** Did you actually drive this system, or participate in it? Tested by
   questions only the owner would know the answer to ("why did you set X specifically"). A
   specific answer signals ownership; "I'd have to check the config" signals participation.

2. **Calibration on trade-offs.** Every architectural decision has a cost. Can you name what you
   gave up, specifically? "We chose eventual consistency to get better write throughput,
   accepting reads might be 200ms stale, which was acceptable because downstream consumers only
   refresh every 5 minutes anyway" is calibrated. "We chose X because it's fast" hides the
   trade-off and reads as uncalibrated regardless of whether the decision was actually correct.

3. **Engineering judgment under constraint.** Were decisions shaped by a real limit — data
   volume, latency, a customer's existing system, a regulatory boundary — or arbitrary? The
   strongest answers name the constraint before being asked for it.

4. **Communication range.** Same underlying fact, delivered at the altitude the asker needs,
   switched smoothly mid-conversation without re-explaining from scratch.

## The format's core property

A project-deep-dive round interrogates one project for 45–60 minutes rather than letting a
candidate present a complete, self-contained story (the STAR-format assumption). It is
deliberately designed to find the edges of a candidate's understanding of their own system — a
confident, specific answer to "why Postgres over MySQL" is followed immediately by "and at what
scale would that decision break down." Treat a harder follow-up on the same topic as the format
working as intended, not as a signal of a wrong answer.

## Why this project fits an enterprise-AI-assistant round specifically

A reported round shape (seen across more than one company's AI/FDE loop) asks a candidate to
design an AI-powered enterprise assistant that retrieves from multiple enterprise data sources,
reasons over the retrieved context, and generates reliable answers back to a non-technical
user. The system documented in this repo is architecturally that exact problem, already built,
pointed at a BigQuery experimentation registry instead of a different enterprise data source —
which is the strongest reason to lead with this project rather than translate a different one
into the interviewer's vocabulary.
