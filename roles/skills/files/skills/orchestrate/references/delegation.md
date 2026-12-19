# Delegation

## Choosing the child

Use only the models the user allows. When the user gives no rule, split by the kind of work:

| Work | Model class | Examples |
|---|---|---|
| Research, analysis, judgement | Strongest reasoning model | Ownership mapping, mutation testing, root-causing a CI failure, choosing compatible dependency versions |
| Execution with a clear recipe | Fast execution model | Rebases, renaming PR titles, applying a known fix, editing a description, adding a specified assertion |
| Finding a small fact in a lot of text | Cheapest model | Locating where a setting is defined across many files, finding the log line for a failure. The child returns exact references (`path:line`, URLs), and you read those yourself instead of trusting its summary |

Look up the exact provider and model identifiers before the first delegation (in T3 Code: `orchestrator_capabilities`). Identifiers differ from display names, and a wrong driver name fails the call.

Give each child that changes code its own worktree. Analysis-only children also get a worktree, so their builds do not collide with other children's `target/` or `node_modules/`.

## Reuse or new child

- **Same PR, follow-up work**: send it to the child that already owns the branch. It has the environment fixes and context. Examples: the rebase after a merge, a description fix after its own change.
- **Different PR or a different kind of work**: start a new child.
- **Child already finished**: a message to its thread starts a fresh task in the same context. That is fine for follow-ups on its own branch.

## Brief template

A child knows only its brief. Write it as a peer handoff:

1. **Target**: repository, PR number and URL, branch, current head SHA, base branch.
2. **Goal**: one or two sentences on what must be true when the child is done.
3. **Context it cannot discover**: why the work exists, decisions already made, what was ruled out, which other PRs touch the same files.
4. **Steps**: numbered, each with its own check. For a rebase, say which side wins each kind of conflict and when to stop and report instead of guessing.
5. **Verification**: exact commands, tests to run, and a temporary mutation that must make the new test fail.
6. **Push protocol**: plain fast-forward push when history is not rewritten. Otherwise `git push --force-with-lease=<branch>:<expected-sha> origin HEAD:<branch>` as a standalone command. Use a detached HEAD and a refspec push when the branch may be checked out in another worktree.
7. **PR text**: back up the body (`gh pr view N --json body -q .body > /tmp/prN-body.md`), check the file is non-empty, edit, then re-read and confirm the old content is intact. Describe the final diff only, with no history and no local paths.
8. **Permissions and limits**: the standing rules, plus exactly what this child may do (for example, "one `/retest` for these known flaky tests", "reply to and resolve review threads"). Everything else outward-facing stays off.
9. **Environment gotchas**: copy the ones earlier children hit, such as the required JDK or runtime version, build cache flags, or not running builds in parallel on one checkout.
   Codex children escalate git and network commands the sandbox blocks, as the global `AGENTS.md` tells them. Don't contradict that: never write "stop if anything is unexpected" or "don't work around the sandbox" without excepting sandbox escalation, or they stop instead of escalating. If one stops on a sandbox error anyway, point it back to that rule.
10. **Report format**: new head SHA, diff summary, conflicts and how each was resolved, test results with counts, CI state, anything not verified.

End analysis briefs with an output location (`/tmp/<repo>-<parent-issue>-<topic>/summary.md`, for example `/tmp/ansible-macos-init-42-dep-versions/summary.md`) so the report survives the child's context. `<parent-issue>` is the issue that groups the batch (a wayfinder map, a parent issue with sub-issues, or a milestone number); use a short batch slug when there is none.

## Steering

- **Scope change while a child runs**: send it as a steer, stating what changed and what stays the same.
- **Reversal**: send the correction immediately and name the earlier message it overrides.
- **New facts that change the analysis**: forward them, for example the same failure appearing on an unrelated PR.
- **Never wait or poll.** A completion notice wakes the orchestrator. Answer the user in the meantime.
- **Cancel** children whose work is no longer needed, instead of letting them finish.

## Handling child questions

Answer from the ledger and the standing rules when the answer is already decided. When it needs the user's judgement, ask the user, with the child's question restated so it stands alone.
