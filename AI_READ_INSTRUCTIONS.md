# AI Read Instructions

## Mandatory recovery order
1. Read this file and README.md.
2. Read PROJECT_CONTEXT.md, PROJECT_STATE.json, DECISION_LOG.md.
3. Read planning/ARCHITECTURE_REVIEW_PACK.md and planning/EXHIBITION_ROOM_MANIFEST.json.
4. Read planning/SPATIAL_MOVEMENT_PLAN.json, CAMERA_CONCEPT.json, CAMERA_REQUIREMENTS.json.
5. Read planning/SHOT_MANIFEST.json, TRANSITION_PLAN.json, WHITEBOX_SCOPE.json and other current planning files.
6. Verify branch and commit; compare state with repository.
7. Preserve CONFIRMED / PROPOSED / ASSUMED / UNKNOWN / BLOCKED distinctions.

## Non-negotiable rules
- Follow 3D Forge Director Skill v0.4.0.
- Exactly three exhibition rooms are an owner-confirmed constraint. Entrance and central lobby are public spaces, not exhibition rooms.
- Current room assignment is a proposal: Room A 人物與生命 (4 artworks); Room B 風景與海岸 (5); Room C 海洋生態與浪潮 (6).
- One integrated museum scene. The central lobby branches to each room.
- Camera route baseline STB-v0.3: Entrance → Lobby → Room A → Lobby → Room B → Lobby → Room C → Lobby closing.
- Room-to-room movement must show physical exit through the room threshold, return to the lobby, reorient and enter the next room. No unexplained teleport cut.
- Artwork shots: full image first; near-front-facing push-in and source-image pan/tilt for details; wall-parallel lateral tracking; never orbit around flat artwork planes or pass through the canvas.
- Gate P is mandatory; no whitebox until explicit approval of the exact architecture review package.
- Do not invent dimensions, coordinates, timecodes or solver capabilities.
- Camera-driven partial geometry only after Gate P approval.
- Do not overwrite approved baselines or push main without explicit authorization.
- External code is untrusted; review source, license, versions and dependencies before isolated tests.
- Keep artwork originals immutable; preserve SHA-256 records.
- Update state/context/decision log on meaningful changes.

## Current state
Architecture and spatial movement baseline STB-v0.3 is REVIEW_READY but not approved. Gate P is PENDING_OWNER_REVIEW. No whitebox exists. Original image bytes are not committed; artwork manifest and hashes are stored. Active review branch: feature/three-gallery-architecture-v0.2. Resume here; do not restart Phase 0.
