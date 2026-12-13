This is the `implementation-item-base` methodology contract shared-drain item
step.

Concrete methodology packs override this step to perform one single-lane item
of implementation work with optional context from `{{context_path}}`. Do not
create parallel work inside this shared-drain contract.

Default fallback behavior must still enforce the worktree contract: resolve the
source anchor from workflow metadata, read the authoritative worktree from the
source anchor, and `cd "$WORKTREE"` before source reads, edits, tests, hashes,
or commits. `gc.work_dir` is the launcher rig root, not the implementation
worktree. When reading beads with `gc bd show --json`, handle both an object and a
one-element list before reading metadata.

Write the per-item implementation summary as a `gc.build.implementation-summary.v1`
artifact and record its absolute path on the workflow root bead as
`gc.implementation.summary_path` before closing.

The summary body must contain these exact schema-required `##` headings in this
order:

- `## Summary`
- `## Intended Behavior`
- `## Changed Files`
- `## Verification`
- `## Remaining Risks`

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

Artifact validation: this step is gated by the pack-owned `build-artifact-valid.sh` check, which validates the summary recorded at `gc.implementation.summary_path` (fallbacks `gc.build.implementation_summary_path`, then `gc.var.summary_path`) against schema `gc.build.implementation-summary.v1`. Before closing this step, read the launcher rig root from the workflow root bead's `gc.work_dir`, then run the same validator locally from that rig root. The validator is the script recorded as `gc.check_path` on the validation loop control bead (the dependent of this step bead whose `gc.kind` is `ralph`); Gas City resolves it to this pack's own `build-artifact-valid.sh` asset, so nothing has to be copied into the rig. Run `GC_BEAD_ID=<claimed-step-id> GC_RIG_ROOT=<launcher-rig-root> "<gc.check_path>"`; fix every reported validation error before setting `gc.outcome=pass`. On repair attempts (`gc.attempt` greater than 1), read the validator errors from `gc.attempt_log` on the validation loop control bead (the dependent of this step bead) and repair the summary in place instead of rewriting it. Two bounded repair attempts follow the first failure; exhausting them closes this stage with `gc.outcome=fail` and machine-readable validation errors that block downstream stages. Never ask questions in headless mode; record unresolved ambiguity inside the summary.
