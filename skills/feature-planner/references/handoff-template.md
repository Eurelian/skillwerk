# Handoff Template

Write `handoff.md` with exactly these sections. The consumer is `feature-implementer` running in a fresh session with zero chat context — every "as discussed" or "see above" is a defect.

```markdown
# Handoff: <TICKET-KEY> — <title>

## Pinned context
- Ticket: <key + one-line summary>
- Base branch: <branch>
- Base SHA: <full sha at planning time>
- Branch name to create: <per team convention from config>
- Plan approved: <date>, plan version <N>
- Artifacts dir: <path> (discovery.md, discrepancies.md, plan-v<N>.md live here)

## Goal
<2-4 sentences: what this feature does for the user and why. From business requirements, not paraphrased ticket title.>

## Acceptance criteria
<Verbatim list. Each gets an ID (AC-1, AC-2...) referenced by the change map and test plan.>

## Change map
<File-by-file. For each: path, create|modify, what changes, which AC it serves, and the pattern to follow (reference file:line of an analogous existing implementation).>

## Contracts
<API endpoints, types/interfaces, schemas, events — exact shapes. Mark each EXISTS (with file:line) or TO-CREATE.>

## Design references
<Figma frame links + the extracted specs that matter (components, tokens, states). Include error/empty/loading state decisions.>

## Test plan
<Per AC: test type, test file location (mirroring repo convention), and what proves it. Plus the commands to run the suite and lint.>

## NFR decisions
<Feature flag (name, default), i18n keys, a11y requirements, analytics events, permissions. "N/A — <reason>" is valid; blank is not.>

## Out of scope
<Explicit list. The implementer treats anything here as a hard boundary.>

## External dependencies & sequencing
<Other-repo work, in-flight MRs on the same files, and the required ordering.>

## Decision log
<Each significant choice: what was decided, alternatives rejected, why. This stops the implementer from re-litigating settled questions.>

## Open questions
<Should be empty at Gate 2 approval. If the user approved with known unknowns, list them with the agreed fallback behavior.>
```

## Rules

- Pin the SHA the moment Gate 2 is approved; update state.json to phase `handoff`
- Every claim about existing code carries file:line; the implementer will verify these during its staleness check
- Keep it under ~400 lines — if it's longer, the plan is under-decided and you're exporting ambiguity to the implementer
- **Tier XS (compact handoff)**: keep every section heading, one-liners allowed, target under ~60 lines. Include the triage tier and score in Pinned context so the implementer knows the review depth this plan received. Sections may say "N/A — <reason>" but never be absent: the implementer treats a missing section as a defective handoff.
