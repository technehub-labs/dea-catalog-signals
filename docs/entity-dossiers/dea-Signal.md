# Entity dossier — dea:Signal

## Definition (from the metamodel)

An observable event or measurement emitted by a system, process or environment that carries business or operational meaning. (Metamodel signal.json schema.)

## Use (consumption contract)

- Schema: `dea-metamodel/schemas/entities/signal.json` (metamodel projection vendored in `schemas/`).
- Consumers read the published index, never scan the tree (catalog-repository-pattern §9 consumer contract).
- Population is evidence-gated: records admit via CR with `evidence.sources`
  (published-document / system-of-record / repository-path) and the four-stage
  ladder passage (candidate -> corroborated -> reviewed -> canonical).

## Material resources

- Metamodel schema: `dea-metamodel/schemas/entities/signal.json`.
- Storage layout: `dea-metaframework/docs/entity-storage-layout.md` (shard rule + path integrity).
- Foundation CR: `change-requests/` (kit bring-up; docs/FOUNDATIONS.md §7 population gate).
- Evidence-corpus backlog: named in the canonicalisation programme register (2026-12-06);
  candidate corpora must satisfy the cross-industry-first rule with industry extensions
  and the sub-classification denoted.

## Grounding (what evidence will admit records)

Records admit on published-document evidence with cross-industry recurrence
(>=3 implementations across >=2 corpora, the programme cadence) or a normative
industry-architecture artifact for sector extensions. Until a corpus lands,
this catalogue stays honestly at zero canonical records — no placeholder or
fabricated population.
