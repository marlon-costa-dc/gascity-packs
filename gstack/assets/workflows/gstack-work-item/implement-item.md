Implement the assigned gstack shared-drain item.

Gas City owns the shared drain and source-anchor lifecycle. Read only the
assigned item scope, implement the smallest complete change, run focused proof,
and record intended behavior, first verification command, changed files, proof
command, and remaining risks.

Close this step with `gc.outcome=pass` only after verification and the
source-anchor handoff below.

Do not invoke provider-native subagents. You are the single item lane.

Resolve the source anchor as the workflow root's stamped `gc.source_anchor_id`,
or, only when the root has none, the shared-drain member in
`gc.drain_member_id`.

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

Artifact validation: this step is gated by `.gc/scripts/checks/build-artifact-valid.sh`, which validates the summary recorded at `gc.implementation.summary_path` (fallbacks `gc.build.implementation_summary_path`, then `gc.var.summary_path`) against schema `gc.build.implementation-summary.v1`. On repair attempts (`gc.attempt` greater than 1), read the validator errors from `gc.attempt_log` on the validation loop control bead (the dependent of this step bead) and repair the summary in place instead of rewriting it. Two bounded repair attempts follow the first failure; exhausting them closes this stage with `gc.outcome=fail` and machine-readable validation errors that block downstream stages. Never ask questions in headless mode; record unresolved ambiguity inside the summary.
