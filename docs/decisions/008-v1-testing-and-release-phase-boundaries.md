# Decision 008: V1 Testing and Release Phase Boundaries

## Context

The TermRunway Android V1 product scope has been completed and accepted. The remaining V1 work is operational: validate the existing product, then prepare and distribute standardized Android release packages.

The earlier Phase 14 and Phase 15 descriptions overlapped around release readiness and finalization. The Phase 14 branch that existed was not a valid implementation baseline because its history included unrelated repository-audit commits.

## Decision

Keep the two remaining V1 phases separate by responsibility:

- **V1 Phase 14 — Testing and Validation:** test the existing V1 product, including functional workflows, financial calculations, edge cases, regression behavior, backup/restore, notifications, and physical-device behavior. Do not expand product scope in this phase without a separate accepted product decision.
- **V1 Phase 15 — Release Packaging and Distribution:** standardize Android app-package preparation, versioning, release records, and distribution-related work. Define the detailed release checklist when Phase 15 begins.

Use these canonical branch names when the phases begin:

- Phase 14: `v1/phase/14-testing-and-validation`
- Phase 15: `v1/phase/15-release-packaging-and-distribution`

Create phase branches from the appropriate current accepted baseline when each phase begins. Do not reuse the previous `v1/phase/14-testing-and-release-readiness` branch; remove it and create a clean Phase 14 branch because the old branch contains unrelated repository-audit commits.

## Why

Testing and release packaging are different kinds of work with different evidence and outputs. Separating them keeps validation focused on product behavior and gives release artifacts, versioning, and distribution their own controlled phase.

## Consequences

- V1 product scope remains closed unless the developer explicitly accepts a new product decision.
- Phase 14 produces test evidence and validated fixes.
- Phase 15 produces standardized release packages and release/distribution records.
- Phase 14 and Phase 15 remain pending until their work is completed and explicitly accepted.
- The detailed Phase 15 release workflow is intentionally left open for discovery during that phase.

## Status

Accepted

## Related

- [Phase 14 — Testing and Validation](../phases/14-testing-and-release-readiness.md)
- [Phase 15 — Release Packaging and Distribution](../phases/15-v1-finalization.md)
- [Current State](../CURRENT_STATE.md)
