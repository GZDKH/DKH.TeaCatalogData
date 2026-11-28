# DKH.TeaCatalogData

<!-- CLAUDE-BASELINE-SHA256: 860e7f6b49baf5c7a24b1af614d6219629da1a3c5171958d8d8009ac39cb4579 -->

<!-- BEGIN REQUIRED-READING -->

Before GZDKH work, read `agents/DKH.AgentRules/AGENTS.md` and
`agents/DKH.AgentRules/rules/codex/triggers.md`. Use the GZDKH workspace
supplied for the task if it contains both files. Otherwise search the ancestors
of `git rev-parse --path-format=absolute --git-common-dir` for both files.
If neither location contains both files, ask for the GZDKH workspace path.
Open further rules only when triggered.

<!-- END REQUIRED-READING -->

Owns TheTea/ZZCTea ETL tooling, not canonical checked-in product data. Do not
recreate retired markdown/static product/category corpora.

For TheTea acquisition/import, read `scripts/thetea/README.md` and
`docs/thetea-import-mapping.md`. For ZZCTea acquisition, artifacts, translations
or Commerce observation publishing, read `scripts/catalog-sources/README.md`;
`README.md` documents the human translation handoff. TheTea snapshots
must include all advertised languages and field languages/details; partial or
skip-fields/markdown/similar snapshots are diagnostics only. Bind generated
artifacts to hashed source/reference manifests and a complete nested ProductCatalog
`products` DataExchange baseline, never the list endpoint. Preserve unrelated
replace-mode entries and catalog placements; target-only migration is separately
approved. Resync updates existing product codes only; creation is separate.

Validate workspace UUID, target catalog, complete category mapping, tier-price
catalog round-trip and baseline preservation before import. Apply definitions in
order; exact-product-slug article coverage needs the matching routed article/FAQ
step and storefront ID. Use AdminGateway DataExchange, never direct production
DB writes. Licensing approval and explicit apply authorization remain required.
Run a one-product canary and read-back before separately authorized mass apply.

ZZCTea live fetching requires source-access/legal clearance; do not infer it from
tooling availability. Its immutable content-addressed source artifact is zh-CN,
`applyAllowed: false`, and observations are not retail prices. Swap current only
after source/media/reconciliation/hash checks. Human translations preserve the
source-bound protected manifest and require a translated one-product canary plus
read-back. Commerce observation publishing has its own dry-run/apply boundary.

For setup or current verification commands, read `README.md` and the actual
project manifests/CI.
