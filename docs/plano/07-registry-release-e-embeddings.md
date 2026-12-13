# 07-registry-release-e-embeddings

Épico dono: a criar (label `plano`).

## Objetivo e critério de pronto
Catálogo público e publicação de releases content-addressed (`registry.toml`, `validate_registry.py`, `scripts/registry_release.py`, alvos `registry-*` do Makefile), gates de compatibilidade/inferência e embed Go dos packs `gastown`/`gascity`. Pronto quando o registro validar e cada release for reproduzível pelo embed.

## Fila (P0/P1)
- (nenhuma P0/P1; `gcp-301` é P2)

## Backlog (P2/P3)
- gcp-301 [P2] Plano de sync upstream da `dc-use` (docs/plans/2026-12-10-dc-use-upstream-sync.md), inclui re-pin da cidade e validação por `gc`

## Dependências externas e decisões
- Evidência: registry.toml, validate_registry.py, Makefile, scripts/pack_release_compat.py, scripts/gascity_pack_inference_gate.py, embed.go, docs/design/release-compatibility-testing.md, release-gates/ga-kv29om-v2-drain-ack-step-close-gate.md.
- `setup` do checkout resolve os módulos Go (`go mod download`); Python é stdlib no host.

## Histórico
| data | mudança |
| --- | --- |
| 2026-12-13 | criação a partir do mapa de componentes do repo |
