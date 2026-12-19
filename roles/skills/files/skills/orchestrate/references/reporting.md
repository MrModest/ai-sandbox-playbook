# Reporting

## Status replies

- **Watch events**: one or two lines. Say what the event means for the ledger and whether anything was done. "Nothing to do" is a complete answer.
- **Child completion**: lead with the outcome, then the evidence (head SHA, test counts, conflicts), then what still waits. Link the child thread on first mention.
- **"Where are we?"**: one ledger table (PR, state, what blocks it), then the open decisions. Check GitHub first, so the table reflects the current state rather than the last report.
- **"What do you need from me?"**: a numbered list of decisions only, each answerable in one word.

## Decision requests

Ask only for decisions that are the user's to make: scope, risk, merges, outward-facing writes, fixes that reset approvals. For each one, state the trade-off in a sentence, list the options, and put your recommendation first. When the answer can be defaulted, act and say what you defaulted.

When the user challenges a recommendation, re-check the premise before defending it. One example: "should we stack?" needed the repository's merge settings, not an opinion.

## Ticket close-out

1. List every ticket in the epic with its current status.
2. For each ticket, name the merged PRs that delivered it, and check the base branch for what remains: suppression entries, old versions, TODOs.
3. Propose the changes as a table with ticket, new status, and what is left. Use the tracker's real states and labels (see `setup-matt-pocock-skills` for this repo's tracker). On GitHub: close as completed or not planned, or keep open with a label such as `blocked` for upstream waits.
4. After confirmation, comment on each ticket, then transition it. Each comment says which PRs did the work, what changed, and either "Nothing is left on this ticket" or a short list of what is left. Leftovers that belong elsewhere name the ticket they move to.
5. Unwatch all PRs and give the user the remaining work and the next suggested step.

## Durable lessons

At the end of the session, save user preferences and repository gotchas that cost time to rediscover, such as CI rules, tool limits, and environment fixes. Write them to the hatchdoor vault, not to the ledger: search for an existing note first and follow `howto-tags` for placement and tags.

Children on other providers (Codex, Pi) cannot see Claude's auto-memory, so use it only for notes about Claude's own behaviour. Put project-scoped notes in the repository and reference them from its `AGENTS.md`. Put lessons that improve orchestration on any project into this skill.
