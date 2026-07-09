# Complexity Triage

Run this immediately after reading the ticket (Phase 1, step 1). The point: spend planning effort proportional to implementation risk. A mis-sized "toggle + link" ticket that gets the full pipeline wastes an hour; a mis-sized "new flow" ticket that gets the fast path ships a broken plan. The escalation rule protects against the second, so triage can afford to be aggressive about the first.

## Scoring

Score each signal 0 or 1 based on the ticket text (and only the ticket — the epic hasn't been mined yet; that's the point):

| # | Signal | 1 point when |
|---|--------|--------------|
| 1 | Behavior breadth | More than 3 acceptance criteria, or AC imply multiple distinct behaviors |
| 2 | UI novelty | A new screen/flow/component — not a tweak to an existing one |
| 3 | Contract change | A new or modified API endpoint, type, schema, or event is implied |
| 4 | Dependency smell | Ticket references sibling stories, blocked-by links, or other teams |
| 5 | Design surface | Figma link present AND it shows new components (vs no link, or existing patterns) |
| 6 | Risk area | Touches auth, payments, permissions, data migrations, or PII |
| 7 | Blast radius | Plausibly more than 3 files touched |
| 8 | Ambiguity | Requirements unclear enough that you'd need the epic to know what "done" means |

**Tier**: 0–1 points → **XS** · 2–3 → **S** · 4+ → **M** (full pipeline).

**Overrides**: signal 6 (risk area) alone forces at least S with a full-rubric review, regardless of total. Signal 8 alone forces at least S — you can't fast-path what you don't understand. The user can always override in either direction; a user override to a lower tier is recorded in state.json as their call.

## Execution matrix

What each phase does per tier. Rows marked ⚓ are invariants — never skipped at any tier.

| Stage | XS | S | M |
|---|---|---|---|
| Epic mining | Skim: confirm no contradicting BR, grab Figma link if any | Targeted: BR section + sibling list | Full procedure |
| Figma | Directly linked node only, screenshot only | Linked nodes | Full procedure |
| Sibling → MR mapping | One search: nearest analogous change (for the pattern to copy) | Done + open siblings touching the same area | Full procedure |
| ⚓ AC extraction (verbatim) | Yes | Yes | Yes |
| ⚓ Location evidence (file:line) | Yes | Yes | Yes |
| ⚓ Discrepancy logging | Yes | Yes | Yes |
| Gates | One combined gate (location + mini-plan + tier) | Gate 1 + Gate 2; combine if plan ≤ 1 page | Two gates |
| Review | Self-check, rubric items 1, 2, 5, 7 | Subagent, reduced rubric (1–5, 7, 8) | Subagent, full rubric |
| Plan | Mini-plan: same headings, one-liners allowed, ≤ 1 page | Standard | Standard |
| ⚓ NFR checklist | Yes — one line per item ("i18n: reuses existing key" counts) | Yes | Yes |
| ⚓ Handoff with pinned SHA + decision log | Yes — compact | Yes | Yes |

The invariants stay because they're cheap and they're the correctness core: what to build (AC), where (evidence), what conflicts (discrepancies), what silently breaks (NFRs), and what the implementer needs (handoff). Everything else is breadth of search, and breadth is what you're allowed to trade for speed.

## Escalation (one-way ratchet)

Escalate the tier the moment any of these appears, log `{"at": "phase", "from": "XS", "to": "S", "reason": "..."}` to `state.json.escalations`, tell the user in one line, and continue at the new tier — re-running only the stages the higher tier adds, not everything:

- A contract change surfaces that the ticket didn't imply
- The change map exceeds ~2× the files the tier predicted
- Any discrepancy between ticket, design, and code
- A risk area (auth/payments/permissions/migrations/PII) turns out to be involved
- An open sibling MR touches the same files

Never downgrade mid-run on your own judgment — only the user can downgrade, and it's recorded as their decision.

## Examples

- "Add a 'Learn more' link next to the export toggle, visible when the flag is on" — AC=1, existing UI, no contract, no risk → **XS**. Epic skim, one analogous-change search, mini-plan, one gate. Minutes, not an hour.
- "Show a confirmation modal before bulk delete (design linked)" — new component from Figma, 2 AC, no contract → **S**.
- "Users can save payment methods for one-click checkout" — contract + risk area + new flow → **M**, full pipeline, no shortcuts.
