This is the `implementation-base` methodology contract source-anchor handoff
step.

Concrete methodology packs override this step only when they need additional
artifact checks. Verify the implementation result and, if `{{summary_path}}` is
set, write or verify the per-item implementation summary there.

Never close the source anchor. It closes only after its PR is merged and an
independent review verdict APPROVED is recorded, by the closure owner outside
this formula.

Retry rules: if the source anchor already shows `gc.outcome=implemented` with
the same verified commit, verify the evidence and close this step. If it is
already `status=closed` with `gc.outcome=pass` (a legacy run that closed it), do
not close it again: verify the evidence and close this step without reopening
it. A source anchor closed with any other outcome is not accepted: fail this
step.

On success, hand off the source anchor to `status=in_progress` with one `gc bd update
<source-anchor-id> --status in_progress --set-metadata k=v ...` that keeps its
existing assignee when it has one (never clear it
and never invent one; an anchor without an assignee is handed off as is)
and sets metadata `gc.outcome=implemented`, `gc.implementation.commit=<verified
sha>`, `gc.implementation.branch=<branch checked out in work_dir, never empty; fail
this step when work_dir is detached>`,
`gc.implementation.summary_path=<path>` and
`gc.closure_owner=ai-hub-wip-close-bead`. Read the source anchor back with
`gc bd show <source-anchor-id> --json` and verify those values and that
`status` is not `closed`; if any check fails, fix the source anchor before
closing this step. Then close only this step with pass.
