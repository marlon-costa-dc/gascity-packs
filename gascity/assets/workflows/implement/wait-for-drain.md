
Wait only on the core drain control bead and its `gc.drain_manifest.v1` rows.
Success requires the drain control to be closed with `gc.drain_state=succeeded`
and `gc.outcome=pass`, and every manifest row to be complete. A row is complete
when its manifest row is `status=succeeded` with `outcome_kind=pass` AND its
source anchor is either `status=in_progress` with `gc.outcome=implemented`, or
(legacy) `status=closed` with `gc.outcome=pass`. Any other row (not succeeded,
or source anchor neither implemented nor legacy-pass) makes implement fail
closed with that row id and write the aggregate summary.

Do not wait for or inspect downstream steps that depend on this bead, including
summarize, workflow-finalize, or root workflow closure; those cannot progress
until this bead closes. Do not close the input convoy head or the root workflow.
On success, close only this wait step with `gc.outcome=pass`. Summary path
override is {{summary_path}}.
