---
name: spec
description: Turn a feature or change into a risk-scaled spec and acceptance entries for human approval. Use before building anything larger than a one-line fix.
---

# spec

1. Size it. Full spec when the change touches the data model, authentication, authorisation, money or personal data; quick spec otherwise; no spec for a one-line fix.
2. Ask the human only what changes the work: why (link an assumption or issue), the behaviour, what is out of scope.
3. For a full spec or a hard-to-reverse choice, ask the human how they would approach it, or what worries them, before you propose anything. Then give two or three options with what speaks for and against each, explain your reasoning, and let the human decide.
4. Write `docs/specs/<ID>-<slug>.md` from `docs/specs/_template.md`. Keep implementation detail out of the spec; it decays.
5. Propose entries for `acceptance/features.json`: concrete steps a test can run, including at least one negative step (another user, bad input, missing permission).
6. If a hard-to-reverse choice is needed, draft an ADR in `docs/adr/` with status `proposed`. Fill Context and Options; leave Decision and Decided by for the human to write in their own words.
7. Stop. The human approves the spec, the acceptance entries and any ADR. Building starts in a fresh session with `build-slice`.
