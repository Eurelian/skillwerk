# Discovery Procedure

The order matters: business intent first, then design, then code. Reading code first biases you toward what's easy to build instead of what's asked.

## 1. Ticket mining

Fetch the ticket. Extract into `discovery.md`, each item tagged with its source:

- Summary, description, acceptance criteria (verbatim — do not paraphrase AC, tests will be written against them)
- QA/testing notes, definition of done
- Linked issues ("blocks", "is blocked by", "relates to") — follow one hop
- Attachments and embedded links (Figma, docs, API specs)
- Comments: requirements often hide in comment threads; capture decisions, ignore noise

If the ticket has a sprint/fixVersion, note it — it tells the implementer the target branch context.

## 2. Epic mining

Resolve the parent epic (epic link field name varies by Jira setup; if the configured field is empty, check the "parent" field — team-managed projects use that instead). Extract:

- Business requirements / problem statement — the WHY that thin tickets omit
- Figma/prototype links (often only at epic level)
- The full child-story list with statuses. Classify each sibling: Done (source of patterns), In Progress (potential dependency/conflict), To Do (potential future constraint — don't paint them into a corner)

If neither ticket nor epic yields business requirements, write `questions.md` with numbered, specific questions (bad: "what should this do?"; good: "when the user has no saved addresses, should the form default to X or show the empty state from frame Y?"), set state to `blocked`, and stop. Where a question has enumerable answers, also put it to the user directly via AskUserQuestion (if available) — the user may resolve it on the spot; truly open-ended gaps stay in `questions.md` for the user to take to the PM. Guessing here is the most expensive mistake available to you.

## 3. Figma extraction

Context discipline is the whole game here. Figma files are enormous; the MCP will happily return node trees that eat your entire window.

- Parse node IDs out of the shared URLs (`node-id=` param) and fetch ONLY those nodes/frames
- Prefer rendered images/screenshots of frames over deep node-tree JSON; pull structured data (spacing, tokens, component names) only for the frames you'll actually spec
- Record: screens involved, components used (map to the repo's component library if one exists), interaction notes, and which design system tokens apply
- Explicitly hunt for non-happy-path states: error, empty, loading, validation. If they're not designed, list them as open questions — do not invent them
- If a link 404s or access is denied, record it and move on (degradation matrix) — never substitute your own imagined design

**Conflicts**: when Figma contradicts ticket text (a field in the design missing from AC, or vice versa), append to `discrepancies.md` with both sources quoted and a proposed resolution. Surface all discrepancies at Gate 1. Never silently pick a winner.

## 4. Sibling → MR → code mapping

This is how you find WHERE similar work landed, which is the strongest signal for where yours goes.

- For each Done/In-Progress sibling, search GitLab MRs for the ticket key (branch names and MR titles, per the convention in config)
- From matched MRs, collect: files touched, patterns used, review comments that reveal team preferences ("we don't put logic in controllers"), and test file locations
- Check OPEN MRs against the same paths you expect to touch — an unmerged sibling on the same files means a sequencing decision that must appear in the plan
- If GitLab MCP is unavailable, fall back to `git log --grep=<TICKET-PREFIX>` locally — weaker (no MR discussion), but the file mapping still works

## 5. Codebase localization

Now, and only now, find the implementation site:

- Start from sibling MR file paths and steering-doc structure rules
- Search for the domain nouns from the requirements (component names, entity names, route paths)
- Identify: entry points, the module(s) to extend vs create, integration points (routing, DI, state management, API layer), and the test structure to mirror
- For broad searches use an Explore/search subagent if available and keep only conclusions; raw file dumps go nowhere

Output evidence for every location claim: `file:line` or an MR reference. "It probably goes in src/features/" without evidence does not pass Gate 1.
