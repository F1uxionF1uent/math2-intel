# Graphify Report — `tamnd/math2` (AST + Deep Semantic Pass)

Generated from `tamnd/math2` commit `35d5da104` (non-sharded layer). The deterministic tree-sitter AST extraction (`_origin: ast`, `EXTRACTED`) is preserved intact and merged with a direct agent deep semantic pass (`_origin: semantic`, `EXTRACTED` + `INFERRED`) because no LLM API key (`GEMINI_API_KEY` / `OPENAI_API_KEY` / `ANTHROPIC_API_KEY`) was configured in the CLI environment.

## Before vs. After Metrics

| Metric | Before (AST only) | Added (Deep Semantic) | After (Merged) |
|---|---:|---:|---:|
| Nodes | 3,043 | +88 | 3,131 |
| Edges | 3,141 | +185 | 3,326 |
| Labeled communities | 0 (387 generic) | +10 semantic (+387 renamed) | 397 |
| `EXTRACTED` edges | 3,138 | +160 | 3,298 |
| `INFERRED` edges | 3 | +25 | 28 |
| Direct doc↔AST cross-links | 0 | +22 | 22 |
| MSC2020 skeleton links | 0 | +60 | 60 |

## Excluded Sharded Data Layer (Documented, Not Bloated Into Graph)

Total excluded sharded files: **222,627**
- `records/`: 144,535 files
- `registers/`: 41,143 files
- `nodes/`: 29,391 files
- `prov/`: 7,558 files

## Semantic Documents & Configs Covered

- `README.md`
- `CONTRIBUTING.md`
- `CURATION.md`
- `ATTRIBUTION.md`
- `REUSE.toml`
- `projects/README.md`
- `reviews/README.md`
- `reviews/PRACTICE.md`
- `schema/edges.md`
- `schema/cards.v1.yaml`
- `schema/outcomes.v1.yaml`
- `reports/research-layer.md`
- `reports/adopt/wikipedia.md`
- `reports/adopt/arxiv.md`
- `reports/confirm/arxiv.md`
- `reports/coverage/next.md`
- `reports/inventory-arxiv.md`
- `reports/inventory-wikipedia.md`
- `topics/curricula/seed.yaml (14 courses, 2,416 items, 1,771 Mathlib decls)`
- `manifests/sources.yaml (36 sources, 28 ingest manifests)`
- `manifests/releases/next.yaml (m2 v0.6.33)`
- `lean/lean-toolchain & lean/lakefile.toml (Lean v4.35.0, Mathlib v4.35.0)`
- `.github/workflows/*.yml (10 CI/CD workflows cross-linked to docs)`

## 10 Semantic Communities

| Community | Label | Nodes |
|---|---|---:|
| C400 | Semantic: Core Architecture & Identity | 11 |
| C401 | Semantic: Evidence & Fidelity Trust Model | 5 |
| C402 | Semantic: Contribution & Governance Rules | 5 |
| C403 | Semantic: Alignment Curation & External Systems | 15 |
| C404 | Semantic: Fidelity Review & Fault Taxonomy | 16 |
| C405 | Semantic: Schema & 25-Edge Graph Ontology | 4 |
| C406 | Semantic: Curriculum (14 Seed Courses) | 16 |
| C407 | Semantic: Ingestion, Corpus & Research Layer | 7 |
| C408 | Semantic: Open Gaps, Bottlenecks & Unmeasured Debt | 6 |
| C409 | Semantic: Release, Licensing & Attribution | 3 |

## Top 15 Labeled AST Communities

| Community | Label | Nodes |
|---|---|---:|
| C0 | Coverage Expectations (expected.yaml) | 64 |
| C1 | MSC2020 Taxonomy (msc2020.yaml) | 57 |
| C2 | CI Workflow: mint | 49 |
| C3 | CI Workflow: bump | 48 |
| C4 | CI Workflow: import | 40 |
| C5 | CI Workflow: audit | 35 |
| C6 | CI Workflow: codeql | 35 |
| C7 | Python Check: test_check_nodes | 32 |
| C8 | Seed Curriculum Schema & Courses | 32 |
| C9 | External Sources Manifest (36 sources) | 31 |
| C10 | MSC2020 Skeleton 05-XX | 28 |
| C11 | MSC2020 Skeleton 11-XX | 28 |
| C12 | MSC2020 Skeleton 12-XX | 28 |
| C13 | MSC2020 Skeleton 13-XX | 28 |
| C14 | MSC2020 Skeleton 15-XX | 28 |

## Top Semantic Hubs (by Degree)

| Node | Degree | Community |
|---|---:|---|
| 60 Draft MSC2020 Skeletons (12,761 items, 2,324 Mathlib) | 65 | Semantic: Curriculum (14 Seed Courses) |
| Seed Curriculum: 14 Courses (2,416 items / 1,771 Mathlib decls) | 18 | Semantic: Curriculum (14 Seed Courses) |
| Math 2.0 Knowledge Graph (Milestone M1) | 17 | Semantic: Core Architecture & Identity |
| Fidelity Review Protocol (spec 10.6) | 17 | Semantic: Fidelity Review & Fault Taxonomy |
| Alignment Curation Protocol (spec 16.3) | 14 | Semantic: Alignment Curation & External Systems |
| Fidelity Practice Suite (P01-P20, pass 18/20) | 13 | Semantic: Fidelity Review & Fault Taxonomy |
| Contribution & Authoring Rules | 5 | Semantic: Contribution & Governance Rules |
| External Corpus Inventory (36 sources, 28 ingest manifests) | 5 | Semantic: Ingestion, Corpus & Research Layer |
| Provisional IDs (~8 hex chars) | 4 | Semantic: Core Architecture & Identity |
| Lean v4.35.0 & Mathlib v4.35.0 Pin | 4 | Semantic: Core Architecture & Identity |
| 25 Edge Types (8 Logical, 9 Conceptual, 8 Record) | 4 | Semantic: Schema & 25-Edge Graph Ontology |
| arXiv Layer (119,790 mentions, 119,940 rows, 683 open) | 4 | Semantic: Ingestion, Corpus & Research Layer |
| Wikipedia Layer (118,346 mentions, 114,211 rows, 112,320 open) | 4 | Semantic: Ingestion, Corpus & Research Layer |
| tamnd/math2-agent (m2 v0.6.33) | 3 | Semantic: Core Architecture & Identity |
| Lagrange Adapter (3C53TD -> Subgroup.card_subgroup_dvd_card) | 3 | Semantic: Core Architecture & Identity |
| Wiki Publishing (math2.tamnd.com & GH Pages) | 3 | Semantic: Core Architecture & Identity |
| Evidence Ladder (E5..E0, E⊥) | 3 | Semantic: Evidence & Fidelity Trust Model |
| Fidelity Ladder (F0..F3) | 3 | Semantic: Evidence & Fidelity Trust Model |

## Key Open Gaps & Bottlenecks Extracted

1. **Wikipedia proof adoption blocked:** 34 waiting proof items (32 lack a target statement node, 2 attached to non-statements); 0 adopted.
2. **Missing Tier T3 unfolded forms & dedup judge:** blocks 7,888 Wikipedia and 361 arXiv dedup name candidates plus cited-result pass `AX6.5`.
3. **Missing gold sets D (Wikipedia) & K (arXiv):** precision/recall of automatic dedup and alignment passes cannot yet be measured.
4. **Missing `build/writing.json` & `build/formal.json`:** writing levels (`W0`–`W3`) and formal outcomes (`K2.5`) are uncomputed in the current tree.
5. **Unclear cross-family confirmation (`5GX76EM5HS`):** `gpt-6-sol` flagged missing definition of "admissible pair" in Strichartz estimates Lemma 2.15.
6. **60 draft MSC2020 skeletons unreviewed:** 12,761 items (2,324 Mathlib decls) await domain-expert review; `C2` numbers remain provisional.

