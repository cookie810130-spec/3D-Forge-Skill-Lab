# AI Read Instructions

## Mandatory recovery order
1. Read this file and README.md.
2. Read PROJECT_CONTEXT.md, PROJECT_STATE.json, DECISION_LOG.md.
3. Read planning/ARCHITECTURE_REVIEW_PACK.md and all current manifests.
4. Verify branch and commit; compare state with repository.
5. Preserve CONFIRMED / PROPOSED / ASSUMED / UNKNOWN / BLOCKED distinctions.

## Rules
- Follow 3D Forge Director Skill v0.4.0.
- Gate P is mandatory; no whitebox until explicit approval of this exact review package.
- Do not invent dimensions, coordinates, timecodes or solver capabilities.
- Camera-driven partial geometry only after approval.
- Do not overwrite approved baselines or push main without explicit authorization.
- External code is untrusted; review source, license, versions and dependencies before isolated tests.
- Keep artwork originals immutable; preserve SHA-256 records.
- Update state/context/decision log on meaningful changes.

Current stage: ARCHITECTURE_REVIEW. Gate P is PENDING_OWNER_REVIEW. Fifteen artwork images were inspected and hashed locally, but their original bytes are not yet committed. No whitebox exists. Resume here; do not restart Phase 0.