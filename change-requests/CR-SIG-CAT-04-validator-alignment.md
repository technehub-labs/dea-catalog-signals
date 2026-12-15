# CR-SIG-CAT-04: Align OpenDEAM v0.9.3 Allocation Validator

| Field | Value |
|---|---|
| **CR** | CR-SIG-CAT-04 |
| **Title** | Align remote and local allocation validation to OpenDEAM v0.9.3 |
| **Status** | Landed |
| **Repository** | `technehub-labs/dea-catalog-signals` |
| **Date** | 2026-12-15 |
| **Depends on** | CR-SIG-CAT-03; OpenDEAM v0.9.3 release; projected Signal allocation |
| **Canonical data changes** | None |

## 1. Purpose

Align the Signals catalogue's allocation validator with the already-merged OpenDEAM v0.9.3 projection. The projection itself remains the responsibility of the root-model projector and is not modified by this change.

## 2. Required alignment

- Pin the reusable allocation-validator workflow to implementation commit `6c527202c9ca6165fab82eb5520d85b4c0b784d5`.
- Validate the pointer against root-model release `v0.9.3`.
- Make the local Gate 2 check enforce exact equality with the approved root-model pin, not merely semver shape.
- Align dependency metadata, README and Foundations references with the root-model pin.

## 3. Version boundaries

The OpenDEAM root-model release pin is `v0.9.3`. The reusable validator implementation is pinned independently by commit SHA. The OpenDEA metamodel release remains `1.0.0` and is not changed by this CR.

## 4. Scope exclusions

This CR does not modify `metamodel-pointer.yaml`, `CATALOG.yaml`, catalogue identity/status, entity records, or Actor–Role fulfilment semantics.

## 5. Acceptance criteria

1. Remote reusable validation uses the exact approved implementation SHA and `model_ref: v0.9.3`.
2. Local Gate 2 rejects any pointer root-model version other than `v0.9.3`.
3. Documentation and dependency metadata distinguish root-model, validator implementation and OpenDEA metamodel pins.
4. All catalogue and projection-contract workflows pass after merge.
