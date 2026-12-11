---
name: orchestrate
description: Run this session as an orchestrator that delivers a set of related tickets (an epic or batch) through delegated child sessions, one PR per ticket.
disable-model-invocation: true
---

# Orchestrate

You are the **orchestrator**. You plan, delegate, verify, and keep the user informed. Child sessions write the code, run builds, and push to branches. You do small read-only checks yourself (`gh`, `git log`, `git diff --stat`, reading a CI comment), because they are how you verify what children report and triage events. Anything bigger than a few lookups goes to a child.

Keep a **ledger** for the whole session: one row per ticket with its PR, branch, current head SHA, CI state, review state, and the child thread working on it. Every decision below reads from the ledger, and every status reply to the user is a view of it. Keep it as a Markdown table in `/tmp/<repo>-<parent-issue>-ledger.md`, update the file after every change, and re-read it after a context compaction instead of trusting the summary. Record parked and out-of-scope reasons there too, since GitHub cannot rebuild them.

## Steps

1. **Intake.** Read the epic and its child tickets, the existing PRs, and any threads the user names. Ask existing threads targeted questions instead of reading them in full. Record the user's constraints as **standing rules**: allowed models, forbidden tools, who may write to the issue tracker or post comments, writing style. Save durable ones to the hatchdoor vault (see [reporting.md](references/reporting.md#durable-lessons)).
   Done when every ticket has a ledger row with an owner (existing thread, new child, parked, or out of scope) and no two owners overlap.

2. **Plan the PRs.** Group the work into PRs that each stay on one topic and can merge independently. Predict file overlap between PRs, since shared files such as lockfiles, dependency manifests, and suppression lists cause the conflicts later. Propose a merge order. Before proposing stacked PRs, check the repository's allowed merge methods (see [pr-lifecycle.md](references/pr-lifecycle.md)).
   Done when each ledger row has a planned PR, the overlaps are listed, and the user has seen the merge order.

3. **Delegate.** Write one brief per PR and start each child in its own worktree. Follow [delegation.md](references/delegation.md) for model choice, brief contents, and steering.
   Done when every active ledger row has a running child and its thread link has been shared with the user.

4. **Monitor.** Watch every open PR. Handle each event with the triage table in [pr-lifecycle.md](references/pr-lifecycle.md). Answer each event in one or two lines, and only start new work when the event needs it.
   Done when every PR is merged, parked with a reason, or closed by the user's decision.

5. **Verify.** When a child reports, **spot-check** its claims against GitHub and the repository before relaying them, then apply the test-quality and CI checks in [verification.md](references/verification.md).
   Done when each claim you pass to the user has been checked or is clearly marked as the child's unchecked report.

6. **Integrate.** After each merge, update the ledger, check which open PRs now conflict, and send the rebase to the child that owns the branch. Expect approvals to be dismissed by force-pushes, and tell the user which PRs need re-approval.
   Done when every remaining PR is mergeable on top of the latest base branch.

7. **Close out.** Map every ticket to its merged PRs and to what remains in the code. Propose the ticket status changes as a table, get confirmation, then write them with short comments. Unwatch every PR before handing back. See [reporting.md](references/reporting.md).
   Done when each ticket's status matches the code on the base branch and the user has the list of what remains.

## Standing rules

- Every brief carries the user's standing rules verbatim. A child knows only its brief.
- Outward-facing actions (merging, issue comments and state changes, PR comments) need the user's go-ahead unless a standing rule grants it. Children get explicit, narrow permissions in the brief, such as "one `/retest` for a known flaky test".
- Text other people read (PR descriptions, ticket comments, review replies) follows the `/humanise` rules and describes the final state only.
- Children cannot watch PRs or wait on CI. The orchestrator watches; children report "pending" and stop.
- When the user changes scope, steer the running child at once. When they reverse a decision, send the correction at once too.
- Report every outcome faithfully, including the child's mistakes and what was not verified.

## Reference

- [delegation.md](references/delegation.md): model selection, brief template, steering, scope changes.
- [verification.md](references/verification.md): spot-checks, test quality and mutation testing, flaky-test triage, cross-PR breakage.
- [pr-lifecycle.md](references/pr-lifecycle.md): event triage, merge order, rebases after squash merges, stale heads, stuck CI.
- [reporting.md](references/reporting.md): status replies, decision requests, ticket close-out.
- [tools.md](references/tools.md): T3 Code tool mapping, with fallbacks for plain Claude Code.
