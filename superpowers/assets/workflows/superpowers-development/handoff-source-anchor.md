Hand off the Superpowers implementation source anchor.

Resolve `<source-anchor-id>` from the workflow ROOT, which is the SINGLE SOURCE
OF TRUTH for every step of this lane: read the claimed step bead's
`gc.root_bead_id`, then read that root's `gc.source_anchor_id` metadata. The
inherited `prepare-worktree` resolved the anchor deterministically and stamped
it there, so DO NOT re-derive it — hand off EXACTLY that id.

FALLBACK — only if the root has NO `gc.source_anchor_id` (the shared-drain
`superpowers-development-item` lane, which has no `prepare-worktree`; a
workflow started before the stamp existed; or a hand-run step): read the root's
`gc.input_convoy_id` (if it is missing too, fail this step without closing any
bead) and that convoy with `gc bd show <input-convoy-id> --json`, unwrapping a
one-element list. If the convoy has `gc.synthetic_kind=drain-unit-convoy` use
its `gc.drain_member_id`; else if it has `gc.synthetic=true` use its single
tracked member from `gc convoy status <input-convoy-id> --json` (hard-fail
unless `.children` has exactly one entry); otherwise use the input convoy id
itself. When such an unstamped single-item member has no `work_dir`, a
pre-stamp `prepare-worktree` persisted it on the `gc.synthetic=true` input
convoy: read `work_dir` from that convoy, but still hand off the member, never
the convoy. Never infer the anchor from dependency ids such as the
`prepare-worktree` or implementation step bead.

Before handing off anything, fail this step without closing any bead unless the
resolved source anchor lacks `gc.synthetic=true` and, when the root has
`gc.drain_member_id`, equals it.

Read `work_dir`, verify the task summary exists, verify the expected task commit
exists (the `task-review` verdict and the `record-item-result` evidence name
it), and confirm the source anchor still matches the current drained item. If
`work_dir` is missing, equals the launcher root, or points at a worktree
without the implementation commit, fail this step instead of handing off the
source anchor.

Never close the source anchor. It closes only after its PR is merged and an
independent review verdict APPROVED is recorded, by the closure owner outside
this formula.

Retry rules: if the source anchor already shows `gc.outcome=implemented` with
the same verified commit, verify the evidence and close this step. If the
source anchor is already `status=closed` with `gc.outcome=pass` (a legacy run
that closed it), do not close it again: verify the evidence and close this step
without reopening it. A source anchor closed with any other outcome is not
accepted: fail this step.

On success, hand off `<source-anchor-id>` with one `gc bd update
<source-anchor-id>` that sets `status=in_progress`, keeps its existing assignee when it has one (never clear it
and never invent one; an anchor without an assignee is handed off as is), and sets metadata `gc.outcome=implemented`,
`gc.implementation.commit=<verified sha>`,
`gc.implementation.branch=<branch checked out in work_dir, never empty; fail
this step when work_dir is detached>`, `gc.implementation.summary_path=<path>` and
`gc.closure_owner=ai-hub-wip-close-bead`. Read the source anchor back with
`gc bd show <source-anchor-id> --json` and verify those values and that
`status` is not `closed`; if any check fails, fix the source anchor before
closing this step. Then close only this step with pass. Do not close the
drain-unit convoy, parent convoy, workflow root, or post-implementation review
steps.

Do not invoke provider-native subagents or upstream plugin runtime commands.
