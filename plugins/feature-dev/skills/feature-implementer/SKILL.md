---
name: feature-implementer
description: Implement a Jira feature from a feature-planner handoff file. Consumes the self-contained handoff.md produced by the feature-planner skill (found under the artifacts dir, e.g. .feature-dev/TICKET-KEY/handoff.md), verifies the plan is still fresh against the pinned base SHA, implements the change map file by file, proves each acceptance criterion via the test plan, and prepares the merge request. Use this skill whenever the user says "implement ABC-123", "pick up the handoff", "build the planned feature", "execute the plan", or references a ticket that has an approved handoff — even if they just say "go" after planning finished. NOT for planning or requirements discovery (that is feature-planner) and not for ad-hoc code changes without a handoff.
---

# Feature Implementer

Execute an approved handoff. The planning already happened — with two human gates — so your job is faithful execution, not re-design. When reality contradicts the handoff, stop and surface it; do not improvise around it.

## Step 0 — Locate and validate the handoff

1. Find `<artifacts_dir>/<TICKET>/handoff.md` (artifacts dir from `<artifacts_dir>/config.json`, default `.feature-dev/`). If the user gave only a ticket key, that's enough to find it.
2. Check `state.json`: phase must be `handoff` and both gates approved. If not, refuse and point the user to feature-planner — implementing from an unapproved plan silently voids the whole gating model.
3. Read the handoff fully. If any section required by the template is missing or says "see above", treat the handoff as defective: list the gaps and send the user back to the planner rather than filling them with guesses.

## Step 1 — Staleness check

The handoff pins a base SHA. Code drifts between planning and implementation, and a plan written against last week's code can be confidently wrong.

- Fetch and compare: `git fetch && git log --oneline <pinned_sha>..origin/<base_branch> -- <paths from change map>`
- If commits touched the change-map paths since the pin: read those diffs. Cosmetic drift (formatting, unrelated code) → note it and proceed. Structural drift (moved files, changed contracts marked EXISTS, a sibling MR merged into the same area) → STOP and put the decision to the user — via AskUserQuestion if available (proceed with the listed adjustments / send back to feature-planner), otherwise in plain chat. Never treat silence as approval.
- Verify a sample of the handoff's file:line claims still hold before writing any code.

## Step 2 — Branch and implement

- Branch from the current tip of the base branch (not the pinned SHA — you want the drift you just reviewed, not a stale base) using the handoff's branch name.
- Work through the change map in dependency order (contracts/types → logic → UI → tests, or as the handoff sequences it). For each file, follow the referenced analogous pattern (file:line) — matching the codebase beats matching your habits.
- Respect the out-of-scope list as a hard boundary. If you find something broken that's out of scope, note it for the MR description; don't fix it here.
- Commit in reviewable slices per the handoff's MR strategy, ticket key in each message per team convention.
- **GPG signing fallback.** Repos with `commit.gpgsign=true` often fail to sign in an agent environment (no key, no agent, no pinentry — errors like "gpg failed to sign the data"). Attempt the first commit normally; if it fails on SIGNING (and only on signing — read the error, don't swallow real failures), retry that commit and make all remaining commits in this session with `git -c commit.gpgsign=false commit ...`. Use the per-command `-c` flag ONLY — never edit the repo's or the user's git config; the signing requirement is the team's choice and must survive this session. Disclose it once in chat, record it in `implementation-report.md`, and add a note to the MR description that commits are unsigned — if the project enforces verified commits server-side, the user can re-sign before merge with `git rebase --exec 'git commit --amend --no-edit -S' <base>`.
- If the handoff's contracts turn out to be wrong against reality (an endpoint shape differs, a type doesn't exist), stop and surface it — this is a planning defect, and patching silently produces code that matches neither plan nor need.

## Step 3 — Verify

- Run the test plan: every AC-ID must be proven by a passing test or an explicit, user-visible manual-check note. "Tests pass" without AC mapping is not done.
- Run the full existing suite and lint — you own regressions you introduce.
- Walk the NFR decisions: flag wired and default set, i18n keys present (no hardcoded strings if config says i18n), analytics events firing, error/empty/loading states implemented as designed.
- Write `implementation-report.md` next to the handoff: what was built, deviations from the handoff (each with reason), test results, and anything discovered for the MR description.

## Step 4 — Merge request

- Push the branch and prepare the MR: title per team convention (ticket key included), description containing: summary, AC checklist, test evidence, deviations from plan, out-of-scope findings, and the ticket link.
- Creating the MR via GitLab MCP is allowed but confirm with the user first the very first time (AskUserQuestion if available: create the MR / draft MR only / just push, I'll open it myself — then remember the answer in config for next time); some teams have MR templates or bot policies. Never merge — a human reviews.
- Do not transition the Jira ticket; Jira stays read-only.

## Deviations

Track every deviation from the handoff in the implementation report. One or two justified deviations are normal; if you're on your fifth, the plan is broken — stop and go back to the user. The failure mode this skill exists to prevent is an implementer that quietly rewrites the plan.
