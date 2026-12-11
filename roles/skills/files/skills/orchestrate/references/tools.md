# Tool mapping

## T3 Code

| Role | Tool | Notes |
|---|---|---|
| Discover models | `orchestrator_capabilities` | Once per thread, before the first delegation. Use `providerInstanceId` and the model `id` from its output. |
| Start a child | `delegate_task` | Set `isolation: "worktree"`, `target: {providerInstanceId, model}`, `role`, and `title`. Keep the returned `childThreadId`. |
| Steer or follow up | `t3_thread_send` | `mode: "steer"` for a mid-turn change. `mode: "auto"` otherwise. A send to a finished child starts a fresh task in its context. |
| Answer a child's question | `t3_pending_request` | |
| Read a child | `t3_thread_read` | Small `limit` and `maxCharsPerItem`. Read only to answer a user question you cannot answer from GitHub. |
| Cancel a child | `task_cancel` | |
| Watch a PR | `watch_pull_request` | Once per PR. Events arrive as new turns. |
| Link a PR | `link_pull_request` | Once per PR a child opens or you take over, with the full URL. |
| Stop watching | `unwatch_pull_request` | On merge, and for every PR before handing back. |

Links: the first mention of a child thread in a reply uses the `link` field verbatim.

Children run in background. Their completion wakes the orchestrator, so end the turn instead of waiting.

## Plain Claude Code

- **Start a child**: the `Agent` tool with `isolation: "worktree"`, or a fork for work that needs the conversation.
- **Follow up**: `SendMessage` to the agent's ID.
- **Watch PRs**: there is no watcher. Check PR state at the start of each user turn instead.
- **Model choice**: the `model` parameter of `Agent`.
