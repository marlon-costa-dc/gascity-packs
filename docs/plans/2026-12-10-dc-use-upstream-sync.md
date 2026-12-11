# dc-use upstream sync plan (2026-12-10)

Bead: gcp-301. Owner lane: `dc-use` in `marlon-costa-dc/gascity-packs`. Upstream: `gastownhall/gascity-packs`.

## Measured state

| Fact | Evidence |
|---|---|
| `dc-use` is **0 commits behind** upstream | `ai-hub wip status` (family line, 2026-12-10) |
| `dc-use` tip = `36f5289a81119129bdc5f2ffc5584c4170b2859e` | `.git/refs/heads/dc-use` |
| The city pins exactly this tip | `~/gc` `city.toml`, `pack.toml`, `packs.lock` (`sha:36f5289a…`) |
| 2 of our fixes are open upstream, CI red, BLOCKED | gastownhall/gascity-packs#678 `fix/formula-requires-20261201`, #679 `fix/gate-python-interpreter` |
| This repo is a city rig since 2026-12-10 (prefix `gcp`, suspended) | `~/gc` bead gc-foaabf |

Conclusion: there is nothing to merge from upstream today. The work is to keep `dc-use` at
upstream as upstream moves, and to land our two fixes upstream so `dc-use` stops carrying them.

## Ordering

1. **Upstream PRs first.** Read #678 and #679 CI failures, fix them at their cause on their
   branches, push, and get them reviewed upstream. When they merge, `dc-use`'s own copies
   become upstream history.
2. **Sync on every upstream move.** When `wip status` reports `behind upstream > 0`, open a bead
   in this rig (`gcp-*`) with `ai-hub wip open`, cut its lane with `ai-hub wip start`, and bring
   `upstream/main` in through the `ai-hub wip` verb that merges upstream as a `--no-ff` merge
   (never rebase; no direct git: if wip has no upstream-merge verb, report it to the ai-hub
   owner and wait). Resolve conflicts keeping our carried fixes until upstream has them, then `ai-hub wip save`,
   independent review, `ai-hub wip land` on `dc-use`.
3. **Re-pin the city.** After each land, move the city pins in `~/gc` (`city.toml`, `pack.toml`,
   `packs.lock`) to the new `dc-use` tip in a `gc-*` bead lane.

## Conflicts and risks

- The packs the city consumes are `gastown/` and `gascity/roles/`. Every rig imports both, so a
  bad pack breaks every rig's sessions. A re-pin is never part of the same lane as the sync.
- Formulas v2: only `gc formula cook` / `gc sling --on` honor `graph.v2` and
  `[requires] formula_compiler`; `bd mol pour` ignores them silently. Validate with `gc`.
- A new gc release can drop city-side features the packs rely on (seen with 1.4.2 and
  `rig = "*"` patches). Compose-check the city before upgrading gc.
- `.beads/` is local rig state. Only `.beads/identity.toml` is tracked (see `.gitignore`).

## Validation (each sync and each re-pin)

1. `gc formula cook <formula>` for each formula the sync touched, from this repo.
2. `gc config show` from `~/gc` with the new pin: the city resolves.
3. Measure `uptime` first; with load at or below the core count, run `gc doctor` from `~/gc`
   with its default timeout (~4 min). Record the
   command, exit code, and passed/warn/fail counts on the bead.
