# 08-testes-ci-e-docs-vivos

Épico dono: a criar (label `plano`).

## Objetivo e critério de pronto
Suíte Python de conformidade dos packs (`tests/`), workflows GitHub (CI, CodeQL, inferência, compatibilidade de release, nightly, sync upstream) e documentação viva (`README.md`, `FORK.md`, `docs/design/`, `docs/plans/`). Pronto quando a CI cobrir os packs e a doc viver no repo.

## Fila (P0/P1)
- (nenhuma P0/P1; `gcp-705` é P2)

## Backlog (P2/P3)
- gcp-705 [P2] Reorganização de planos/docs do repo (`wip_paths: docs`)

## Dependências externas e decisões
- Evidência: tests/ (24 entradas), .github/workflows/{ci.yml,upstream-sync.yml,pack-release-compatibility.yml,gascity-pack-inference.yml,supported-pack-nightly.yml,codeql.yml}, FORK.md, docs/.
- `make setup` do checkout foi adicionado nesta lane (o repo não o tinha); o wip o executa ao iniciar a lane.

## Histórico
| data | mudança |
| --- | --- |
| 2026-12-13 | criação a partir do mapa de componentes do repo |
