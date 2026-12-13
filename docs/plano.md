# gcp: plano único do gascity-packs

> Índice do plano único dos packs (`~/gascity-packs`, rig gcp, lane dc-use). Fila e backlog vivem nos componentes; cada item cita sua bead dona. Rodada de coordenação: `gcp-705`. Precedente: `~/gc/docs/plano.md`, `~/gascity-wip-gct-zlo0q/docs/plano.md`, `~/beads-wip-bd-f7i/docs/plano.md`.
> Premissa (2026-12-13): cada repo da frota tem seu plano único no próprio tracker; este é o do gascity-packs.

## Decisões vigentes do operador
- 2026-12-13: rodadas correlacionadas ao gc: gct (`~/gascity`), bd (`~/beads`), gcp (`~/gascity-packs`), uma por repo.
- 2026-12-13: comunicação com outras sessões por `gc mail human`.
- 2026-12-13: Notion, Google Drive, Jira e Gmail indisponíveis nesta rodada; revisitar depois.
- Aceite: protocolo FLEXT SOP done (`~/flext/docs/standards/engineering-sop.md`); nunca presumir que erro/warning se resolve sozinho.

## Regra de prioridade e tipo (das beads)
- P0 bloqueia o marco crítico atual; P1 fila do plano; P2 dependência externa ou decisão pendente; P3 backlog.
- `bug` = bugfix; label `hotfix` = correção emergencial na tip; `feature` = funcionalidade nova; `task` = etapa.
- Um épico por arquivo de plano (label `plano`); filha com ponto fica sob o pai; tipos nativos preservados.

## Componentes
| arquivo | escopo |
| --- | --- |
| 01-packs-gascity-core.md | pack base gascity: build-base/basic/from-*, implement/review/gap-analysis, adaptadores GitHub, gc.mayor e roles |
| 02-packs-gastown.md | pack gastown: papéis de cidade e rig, fórmulas de patrulha, shutdown-dance, estratégias de merge e PR->bead |
| 03-packs-metodologias.md | bmad, compound-engineering, superpowers, gstack (estendem build-base importando gascity) |
| 04-packs-slack.md | família Slack em 3 tiers (mini/channel/full) com adapters Go, CLI, manifests e schemas |
| 05-packs-integracoes-e-fluxos.md | discord, github, cass, oversight-rig, pr-pipeline, pr-review, contributing-to-gascity, profiler |
| 06-runtimes.md | runtime-cloudflare (Go aninhado) e runtime-herdr-core (Python, doctor, soak) |
| 07-registry-release-e-embeddings.md | registry.toml, validate_registry.py, release content-addressed, gates de compat/inferência, embed Go |
| 08-testes-ci-e-docs-vivos.md | suíte Python de conformidade, workflows GitHub e documentação viva (README, FORK, docs/design, docs/plans) |

## Dependências externas
- Notion, GDrive, Jira, Gmail: indisponíveis nesta rodada.
- Tracker gcp: `gcp-705` (esta rodada) e `gcp-301` (sync upstream da dc-use, P2, in_progress).
- Mapa bead gcp-id -> id do dono: aguardando retorno dos donos por mail.

## Histórico
| data | revisão | mudança |
| --- | --- | --- |
| 2026-12-13 | 1 | criação: premissa, decisões, regra de prioridade e 8 componentes mapeados do repo |
