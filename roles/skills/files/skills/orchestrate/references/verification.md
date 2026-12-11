# Verification

## Spot-check child reports

Before relaying a child's report, confirm the claims that are cheap to check:

- Head SHA, base branch and mergeable state: `gh pr view N --json headRefOid,baseRefName,mergeable`.
- Review threads: list unresolved threads with the GraphQL `reviewThreads` query and count them.
- PR description: check its length and that existing sections survived an edit. A failed export once blanked a description, so a sudden drop in length is the signal.
- Branch contents: `git log --oneline origin/<base>..origin/<branch>` and `git merge-base --is-ancestor`.

Mark anything you did not check as the child's report.

## Do the tests test something

A new test earns its place only if it fails when the behaviour it claims to protect breaks. For each new test class in a PR, ask a reasoning-model child to run mutation testing:

- **Scope**: the production code the test exercises and the behaviour the PR changes. External libraries are out of scope. Only the way the code uses them is in scope.
- **Code**: a mutation tool (PIT for Java, Stryker for JS/TS, mutmut for Python) targeted at that test class only, run from the command line without committing build changes.
- **Configuration and wiring**: tools cannot mutate XML, properties, annotations or dependency versions. Make targeted manual mutations instead. Break the setting, run the test, confirm it fails, revert.
- **Compatibility tests**: downgrade the dependency to the old version and confirm the test notices.
- **Report**: score per class, every surviving mutant classified as equivalent, out of scope, or a gap that matters, plus the smallest assertion that would close each gap that matters.

Judge gaps by the user's yardstick: does the test catch a break in what it is supposed to protect? A surviving mutant in older code the PR does not change is out of scope. Present the gaps that matter with a recommendation, and let the user decide whether to fix them now (which resets approvals) or later. After a fix, re-apply the mutation and confirm the test now fails.

Also review what children add. A helper test, script or guard that CI never runs, or that duplicates an existing check, is a candidate for deletion. Raise it with the user.

## CI failures

Triage before acting:

1. **Stale head**: the failure is on a SHA that is no longer the head. Ignore it.
2. **Unfamiliar failing test**: a child investigates. It pulls the logs, identifies what the assertion saw, searches unrelated PRs for the same failure, and checks whether the PR's diff can reach that code path. The same failure on two unrelated diffs means a flaky test. Offer the user a ticket for the flaky test, and never fix it inside the epic's PRs.
3. **Real failure**: a child fixes it on the PR's branch with a new commit.

## Cross-PR breakage

Two PRs can each pass alone and fail together. Example: one PR adds a test that stubs an API, and the other PR changes the code to call a different overload, so the stub never fires. After every rebase onto a base branch that gained sibling PRs, the child runs the full test suite of the touched modules, not just the PR's own tests. Treat a failure that appears only after a rebase as an interaction first.

## Logs behind single sign-on

When CI logs sit behind SSO the agent cannot pass, give the user the build link and ask for the log file. Never open a browser or start a sign-in flow.
