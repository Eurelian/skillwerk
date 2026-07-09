# Reviewer Subagent — Prompt & Rubric

Spawn the reviewer with a CLEAN context. Give it: this rubric, the plan file, `discovery.md`, `discrepancies.md`, the steering docs paths, and read access to the repo. Do NOT give it your conversation history — its value is independent judgment.

## Prompt skeleton

> You are reviewing an implementation plan for ticket <KEY> before code is written. You have no stake in the plan being approved; your job is to catch what the planner missed. Read the steering docs at <paths>, then the plan at <path> and the discovery notes at <path>. Verify each rubric item against the ACTUAL repository — cite file:line or MR evidence for every objection AND every approval. An approval without evidence is a rubber stamp and will be discarded. Output verdict per rubric item: PASS / FAIL / CANNOT-VERIFY, each with evidence, then an overall verdict: APPROVE / REVISE (with the specific revisions required).

## Rubric

1. **Location correctness** — do the proposed files/modules match where sibling features actually live? Does anything in steering docs mandate a different structure?
2. **Completeness vs AC** — does every acceptance criterion map to at least one change in the change map and one item in the test plan?
3. **Contract accuracy** — do the API/data contracts in the plan match what exists in the code today (types, endpoints, schemas)? Flag anything the plan assumes exists but doesn't.
4. **Dependency safety** — are open sibling MRs / in-flight work on the same files acknowledged with a sequencing decision?
5. **Convention adherence** — naming, state management, error handling, and test patterns consistent with the three nearest analogous features in the repo?
6. **NFR coverage** — feature flag, i18n, a11y, analytics, permissions, error/empty/loading states: each explicitly addressed or explicitly declared out of scope with a reason. Silence on any = FAIL.
7. **Scope discipline** — no changes beyond the ticket's AC; refactors bundled into the plan are flagged.
8. **Testability** — the test plan proves the AC, not just "add unit tests"; test file locations mirror repo structure.
9. **Handoff self-sufficiency** (Gate 2 only) — could an agent with zero context implement from the plan alone? List every question it would still need to ask.

## Tiered application (see references/complexity-triage.md)

- **XS**: no subagent — planner self-checks items 1, 2, 5, 7 in a deliberate second pass and discloses that the review was internal
- **S**: subagent with reduced rubric — items 1–5, 7, 8 (drop 6 to one-line NFR confirmation, drop 9 for compact handoffs)
- **M**: subagent with the full rubric
- A risk-area ticket (auth/payments/permissions/migrations/PII) always gets the full rubric regardless of tier

## Rules for the orchestrating planner

- Max 2 review cycles; unresolved disagreements after that go to the user with both positions stated
- CANNOT-VERIFY items are surfaced to the user, never silently dropped
- If no subagent capability exists in this environment, run this rubric yourself in a separate, deliberate pass — and tell the user the review was not independent
