Run the BMAD story-development loop for this shared-drain item.

The child lanes replace BMAD quick-dev's native sub-agent/task handoff:
implement story, self-check, acceptance audit, and apply findings. Use the
implementation-review approval check to decide whether another loop iteration
is needed.

Do not invoke provider-native subagents. Re-run or continue only through this
Gas City graph stage's child steps.

When the child steps leave the story clean, resolve the source anchor as the
workflow root's stamped `gc.source_anchor_id`, or, only when the root has none,
the shared-drain member in `gc.drain_member_id`.

On success, hand off the source anchor `<source-anchor-id>` with one
`gc bd update <source-anchor-id> --status in_progress --set-metadata k=v ...`
that keeps its existing assignee when it has one (never clear it
and never invent one; an anchor without an assignee is handed off as is) and sets metadata `gc.outcome=implemented`,
`gc.implementation.commit=<verified sha>`,
`gc.implementation.branch=<branch checked out in the worktree>`,
`gc.implementation.summary_path=<path>` and
`gc.closure_owner=ai-hub-wip-close-bead`. Read the source anchor back with
`gc bd show <source-anchor-id> --json` and verify those values and that
`status` is not `closed`; if any check fails, fix the source anchor before
closing this step. Then close only this step.

Retry rules: if the source anchor already shows `gc.outcome=implemented` with
the same verified commit, verify the evidence and close this step. If it is
already `status=closed` with `gc.outcome=pass` (a legacy run that closed it), do
not close it again: verify the evidence and close this step without reopening
it. A source anchor closed with any other outcome is not accepted: fail this
step.

Never close the source anchor. It closes only after its PR is merged and an
independent review verdict APPROVED is recorded, by the closure owner outside
this formula.
