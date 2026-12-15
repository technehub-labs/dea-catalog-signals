# CR-SIG-CAT-03: OpenDEAM Allocation Projection Receiver

| Field | Value |
|---|---|
| **CR** | CR-SIG-CAT-03 |
| **Title** | Install validated OpenDEAM allocation projection receiver |
| **Status** | Proposed (this PR) |
| **Repository** | `technehub-labs/dea-catalog-signals` |
| **Date** | 2026-12-15 |
| **Depends on** | OpenDEAM v0.9.3; canonical projector in `dea-architecture-framework`; fan-out contract tracked by `dea-architecture-framework#38` |
| **Canonical data changes** | None proposed |

## 1. Purpose

Install the repository-generic receiver for root-model allocation projection. OpenDEAM remains the sole authority for the Signal allocation and lifecycle; this catalogue remains authoritative for its identity, descriptive content, records, status and generated inventory.

## 2. Receiver contract

The receiver accepts only the `opendeam-allocation-projection` repository-dispatch event and validates:

- target repository identity, including owner;
- root-model version and matching version tag;
- exact checked-out root-model commit SHA;
- entity IDs against the complete Signal allocation registered in that root-model revision;
- deterministic SHA-256 event identity.

It checks out the exact root-model commit and invokes the canonical `scripts/project_catalogue_allocation.py` projector from that checkout. It does not fork or duplicate projection logic.

## 3. Change scope and preservation

The automation may open a pull request changing only `metamodel-pointer.yaml`. It must preserve catalogue-owned identity, description, links, `metamodel_version`, and non-allocation metadata.

The receiver must not modify `CATALOG.yaml`, Signal records, evidence, relationships, catalogue status, or the independent OpenDEA metamodel release pin.

## 4. Validation and rollout

A dedicated projection-contract workflow runs tests for valid, stale, misdirected, incomplete, foreign and tampered events. After this receiver is merged, replay the registered OpenDEAM v0.9.3 event. Review and merge the generated pointer-only projection separately; then align the consumer validator and local consistency gate to v0.9.3 in a separate change.

No release fan-out is considered complete until the receiver outcome and resulting catalogue projection are verified.
