# Main-first Git Collaboration Policy (draft v1)

**Goal:** Keep main current, tested and usable while multiple independent agents collaborate.

1. At start, fetch and inspect origin/main, branch HEAD, worktree status, open PRs, CI and current task ownership. Do not assume the checked-out branch is current.
2. Default to a short-lived task branch and dedicated git worktree. Name it for a concrete task, e.g. agent/fix-context-window. Assign one owner per branch; coordinate overlapping file ownership.
3. Rebase or merge updated main into the task branch only when safe; never rewrite shared history or discard someone else's work.
4. Commit and push small verified slices. Open a PR into main; merge promptly after required checks, review and conflict resolution. A failed gate blocks merge. Keep main protected; no uncontrolled direct writes.
5. After merge, confirm main contains the commits, update status/handoff, and remove obsolete branches only after verifying no other work depends on them.
6. Review branches and PRs older than 48 hours; identify owner, last commit, ahead/behind, conflicts, CI and blocker. A long-lived branch requires an explicit reason and review date, not automatic deletion or merging.
7. Never confuse push with merge. Record status explicitly: local-only / pushed / PR open / merged / blocked.
8. For multiple agents, isolate workspaces, coordinate dependencies and require a durable handoff before switching workers. The repository and remote main are the shared integration truth; task branches are provisional.
9. Exception: release, maintenance or experimental branches may be long-lived by explicit owner decision. Do not change their purpose automatically.
10. A request to 'continue' authorizes only already approved scope, not new security permissions or deployment.

Suggested handoff fields: task_id, agent_runtime, model, branch, base_sha, head_sha, worktree, files_changed, tests, CI, PR, blockers, next_step, main_integrated.
