# Project Context — Beyond the Canvas

- Project ID: beyond-the-canvas-gallery-20261223
- Skill: 3D Forge Director v0.4.0
- Updated: 2026-12-23
- Phase/stage: ARCHITECTURE_REVIEW / PHASE_5_OWNER_REVIEW_PACKAGE
- Working mode: PLAN
- Gate P: PENDING_OWNER_REVIEW
- Camera/transition baseline: STB-v0.3 / REVIEW_READY (proposed only)
- Active branch: feature/three-gallery-architecture-v0.2

## Goal
Create a cinematic modern museum video for all 15 supplied oil paintings, using camera movement to reveal each painting's main subject and selected details.

## Confirmed
- 15 supplied images were readable and SHA-256 hashed; details are in assets/ARTWORK_MANIFEST.json.
- User explicitly requested the museum layout to contain exactly three exhibition rooms.
- User requires strict adherence to Skill v0.4.0.

## Proposed museum structure
One integrated spatial scene: museum entrance → central lobby → three themed exhibition rooms → return to lobby for closing. The three rooms branch from the lobby; the camera returns through the lobby between room chapters rather than treating all rooms as one long corridor.
- Room A — 人物與生命: ART_01, ART_04, ART_05, ART_08 (4 works).
- Room B — 風景與海岸: ART_02, ART_06, ART_07, ART_13, ART_15 (5 works).
- Room C — 海洋生態與浪潮: ART_03, ART_09, ART_10, ART_11, ART_12, ART_14 (6 works).

See planning/EXHIBITION_ROOM_MANIFEST.json. Classification is a visual curation proposal, not official artwork metadata.

## Camera baseline
STB-v0.2 has 15 camera shots and 14 transitions, updated to route through Entrance, Lobby, Room A, Lobby, Room B, Lobby, Room C, Lobby. See SHOT_MANIFEST and TRANSITION_PLAN. Times and dimensions remain PENDING/UNKNOWN.

## Whitebox scope proposal
One integrated whitebox scene, not separate scenes per room. Logical spatial components: entrance, lobby, Room A, Room B, Room C, necessary circulation connectors and 15 artwork image planes. Exact sizes and coordinates remain UNKNOWN. See WHITEBOX_SCOPE.json.

## Unknown / pending
Runtime, aspect ratio, resolution, FPS, codec, narration/music/title cards, artwork titles/artists, usage rights, permission to crop/enlarge, final architectural dimensions, Blender and solver availability.

## Stop conditions
Gate P remains PENDING_OWNER_REVIEW. No whitebox, .blend scene, camera animation or external tool execution until explicit relevant authorization. Do not push to main; this revised package is on a feature branch pending review.

## Recovery
Read AI_READ_INSTRUCTIONS.md, README.md, this file, PROJECT_STATE.json, DECISION_LOG.md, then the room/shot/transition/whitebox manifests and architecture review pack. Resume at architecture review; do not restart Phase 0.

## Spatial circulation and camera movement
Hub-and-spoke route: Entrance → Central Lobby → Room A → Lobby → Room B → Lobby → Room C → Lobby closing. Camera physically crosses each room threshold and returns to the lobby between rooms. No unexplained teleport cuts. Artwork details use front-facing push-ins and wall-parallel lateral tracking; no orbit around flat artwork planes. See planning/SPATIAL_MOVEMENT_PLAN.json, CAMERA_CONCEPT.json and CAMERA_REQUIREMENTS.json.