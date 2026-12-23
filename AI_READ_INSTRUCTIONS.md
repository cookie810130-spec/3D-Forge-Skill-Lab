# AI Read Instructions

## Mandatory recovery order
1. Read this file and README.md.
2. Read PROJECT_CONTEXT.md, PROJECT_STATE.json, DECISION_LOG.md.
3. Read planning/ARCHITECTURE_REVIEW_PACK.md and planning/EXHIBITION_ROOM_MANIFEST.json.
4. Read planning/SHOT_MANIFEST.json, planning/TRANSITION_PLAN.json, planning/WHITEBOX_SCOPE.json and other current planning files.
5. Verify branch and commit; compare state with repository.
6. Preserve CONFIRMED / PROPOSED / ASSUMED / UNKNOWN / BLOCKED distinctions.

## Rules
- Follow 3D Forge Director Skill v0.4.0.
- Exactly three exhibition rooms are an owner-confirmed constraint. Entrance and central lobby are public spaces, not exhibition rooms.
- Current room assignment is a proposal: Room A 人物與生命 (4 artworks); Room B 風景與海岸 (5); Room C 海洋生態與浪潮 (6).
- The museum is one integrated spatial scene. The central lobby branches to each room; the camera returns to the lobby between room chapters.
- Gate P is mandatory; no whitebox until explicit approval of the exact architecture review package.
- Do not invent dimensions, coordinates, timecodes or solver capabilities.
- Camera-driven partial geometry only after approval.
- Do not overwrite approved baselines or push main without explicit authorization.
- External code is untrusted; review source, license, versions and dependencies before isolated tests.
- Keep artwork originals immutable; preserve SHA-256 records.
- Update state/context/decision log on meaningful changes.

## Current state
Architecture review baseline STB-v0.2 is REVIEW_READY but not approved. Gate P is PENDING_OWNER_REVIEW. No whitebox exists. Original image bytes are not committed; artwork manifest and hashes are stored. Active review branch: feature/three-gallery-architecture-v0.2. Resume here; do not restart Phase 0.
