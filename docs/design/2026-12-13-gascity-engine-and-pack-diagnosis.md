# Gas City engine and pack diagnosis (2026-12-13)

Session: opencode@flext, executing the city plan `gc-6ypns` (env-first rig stores).
Every claim below carries the command or log that produced it; defects are filed
as beads in their owning rig instead of being patched ad hoc here.

## Method

- Observed one real workflow end to end: `gc sling gct/gc.run-operator gct-fdulc
  --on implement --var push=true --var open_pr=true`.
- Read the engine source in `~/gascity` (`internal/config`, `cmd/gc`, docs), the
  pack sources in this repository, and the supervisor journal
  (`journalctl --user -u gascity-supervisor`).
- `shellcheck -S warning` and `ast-grep` over the pack scripts.

## How the pieces fit (measured)

1. `gc sling` cooks a graph.v2 workflow from the `implement` formula, attaches it
   to the input bead and routes it to a session config (`gc.run-operator`).
2. The rig's `core.control-dispatcher` wakes `gc.run-operator`, which validates
   the input convoy and creates drain work.
3. The drain step runs the `do-work` formula with `member_access = "exclusive"`,
   so convoy members are processed one at a time, each in its own
   `gc.implementation-worker` session with its own worktree
   (`<rig>/worktrees/<bead>`).
4. The worker implements, commits through the project hook, pushes and opens the
   PR. A drain unit convoy per member tracks the input bead.
5. The engine appends a `workflow-finalize` control step; the workflow root
   blocks on it.
6. Orders come from the imported packs (for example `dolt-remotes-patrol` from
   the core pack's `examples/bd/dolt/orders/`) or from the city's own
   `~/gc/orders/`; the city may override scheduling fields in `city.toml`
   (`[orders]`, `[[orders.overrides]]`).

## Measured defects (each has a bead)

| Defect | Evidence | Bead |
| --- | --- | --- |
| Root closed before `summarize`/`publish`; step bead left open | `gct-gdnli` stayed OPEN after `gct-ualiq` closed; closed by hand with the summary in notes | gascity-packs |
| `gc convoy status` shows a closed member as OPEN | `gct-fdulc` closed; convoy `gct-cczsm` still `0/1 closed` for minutes | gct |
| `gc session logs <agent>` fails without a `session_key` | `session "gc-wisp-sbbtn8" has no session_key and workdir fallback is ambiguous` | gct-2pzm0 |
| Supervisor cannot address a LegacyMinimal store | `gc supervisor: convergence reconcile (rig gct): listing beads: native Dolt store: bead store closed` every ~13 s | gc-6ypns.5 |
| ACP worker prompts fail on the same store | `acp: prompt error for "...": Internal error: Failed to execute statement` | gc-6ypns.5 |
| Managed Dolt log is unbounded | `internal/doctor/checks_dolt_log_size.go`: opened O_APPEND, never rotated; 60 MB truncated by hand | city TODO T12 |
| Preservation checkpoints run project hooks | `ai-hub wip sweep` spent 19+ min in `make test-fast-parallel` inside a checkpoint commit | aihub-symq4 |
| `dolt-remotes-patrol` killed by the shared order cap | tracking bead labeled `exec-failed`; `sync: 1/55 database(s) failed: cosmos (push failed (exit 1))` | gc-6ypns.6 (city override 35m) |

## Script quality

- `ast-grep`: no `find /`, no `curl | sh`; every `rm -rf` cleans a quoted temp path.
- `shellcheck -S warning` over `gascity/` and `gastown/`: only idioms remain -
  `SC1007` on the intentional `CDPATH= cd`, `SC1010` on an array containing the
  word `done`, `SC1083` on git's `HEAD^{commit}` - plus test hygiene
  (`SC2034` unused vars, `SC1090` non-constant `source`). No broken syntax.
- Six scripts omit `set -e`; all are interactive helpers (tmux menu, status line),
  not gate scripts.

## What the process needs to work

- A store the supervisor can address natively (env-first rig stores): removes the
  `bead store closed` and ACP prompt failures at their cause.
- A workflow finalize that cannot close while a declared step is pending, and a
  convoy view that reconciles on `bead.closed`.
- A `gc session logs` that works for every session the dispatcher creates.
- Checkpoint commits that never run project suites.
