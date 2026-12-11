# PR lifecycle

## Before opening PRs

- Check the CI meta-checks that gate PR shape, such as a required ticket ID in the title that must match the branch prefix. Put the rule in every brief that opens a PR.
- Check the allowed merge methods: `gh api repos/<owner>/<repo> --jq '{squash: .allow_squash_merge, merge: .allow_merge_commit, rebase: .allow_rebase_merge}'`.

## Stacking

Stack PRs only when the merge method preserves commits. With squash-only merging, each merge rewrites the parent's commits into one new commit. Every child PR then conflicts and needs a rebase anyway, and each force-push resets approvals. In a squash-only repository, keep PRs independent, set a merge order, and rebase the PR that merges second.

When a stacked parent is squash-merged, rebase each child onto the base branch with only its own commits: `git rebase --onto origin/<base> <old-parent-head> <branch>`. First confirm the old parent head is an ancestor of the branch.

## Merge order

Merge the PR with the fewest overlaps first, and the one touching the most shared files last. After each merge:

1. Fetch the base branch and check `mergeable` on every open PR.
2. Send each conflicting PR to the child that owns it for a rebase.
3. Have that child rerun the module test suites, because of cross-PR breakage (see verification.md).
4. Tell the user which PRs lost approvals.

Someone else may rebase a PR in the meantime, through GitHub's "Update branch" or by hand. Re-read the head SHA before sending a rebase.

## Event triage

Each watch event names a SHA. Compare it with the PR's current head before acting.

| Event | Action |
|---|---|
| Failure on a superseded SHA | Note it as stale. No action. |
| "Branch conflicts with base" | Check what merged. Route the rebase to the owning child, or confirm one is already in progress. |
| End-to-end failure, run still in progress | Wait for the automatic retry result. |
| Known noise (registry push error, immutable tag on re-run) | Note it. No action. |
| Static analysis summary | Read the counts. Act only on new findings that are real. |
| Approval | Update the ledger. Say whether it can merge now. |
| Required check passed | Update the ledger. Say whether it can merge now and what blocks it otherwise. |
| New bot or reviewer thread | The owning child fixes it, or replies with a reason, then resolves it. |
| Merged | Unwatch it, update the ledger, run the post-merge checks above. |

## Review threads

Every thread ends resolved, including bot threads. Valid comments get the smallest fix and a one-sentence reply. Invalid or out-of-scope comments get a short, concrete reason. A fix that would change business logic goes back to the user before it is made.
