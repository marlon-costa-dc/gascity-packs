# 04-packs-slack

Épico dono: a criar (label `plano`).

## Objetivo e critério de pronto
Família Slack em três tiers (`slack-mini` T1, `slack-channel` T2, `slack-full` T3) com adapters Go aninhados, CLI, manifests, schemas e scripts Python. Pronto quando a conformidade de manifest e o adapter de cada tier forem provados pelos testes do repo.

## Fila (P0/P1)
- (nenhuma bead própria)

## Backlog (P2/P3)
- (vazio)

## Dependências externas e decisões
- Evidência: slack-{mini,channel,full}/pack.toml, slack-full/README.md, docs/design/slack-pack-tiering.md, tests/test_slack_manifest_conformance.py, tests/test_slack_tier_adapter_run_sh.py, PR_DRAFT.md (rascunho histórico).
- `PR_DRAFT.md` não é doc vivo; o registro do PR vive no GitHub.

## Histórico
| data | mudança |
| --- | --- |
| 2026-12-13 | criação a partir do mapa de componentes do repo |
