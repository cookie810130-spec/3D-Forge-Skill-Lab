# Project Context — Beyond the Canvas

- Project ID: beyond-the-canvas-gallery-20261223
- Skill: 3D Forge Director v0.4.0
- Updated: 2026-12-23
- Phase/stage: ARCHITECTURE_REVIEW / PHASE_5_OCCLUSION_TRANSITION_REVIEW
- Working mode: PLAN
- Gate P: PENDING_OWNER_REVIEW
- Camera/transition baseline: STB-v0.4 / REVIEW_READY (proposed, not approved)
- Active branch: feature/three-gallery-architecture-v0.2

## Goal
Create a cinematic modern museum video for all 15 supplied oil paintings, using camera movement to reveal each painting's main subject and selected details.

## Confirmed
- 15 supplied images were readable and SHA-256 hashed; details are in assets/ARTWORK_MANIFEST.json.
- Exactly three exhibition rooms are required.
- Owner selected transition style B: cinematic occlusion hidden cuts, specifically to reduce unnecessary modeling.
- User requires strict adherence to Skill v0.4.0.

## Proposed museum structure
One integrated scene: entrance → central lobby → three themed rooms. The three rooms branch from the lobby.
- Room A — 人物與生命: ART_01, ART_04, ART_05, ART_08 (4 works).
- Room B — 風景與海岸: ART_02, ART_06, ART_07, ART_13, ART_15 (5 works).
- Room C — 海洋生態與浪潮: ART_03, ART_09, ART_10, ART_11, ART_12, ART_14 (6 works).
See planning/EXHIBITION_ROOM_MANIFEST.json. Artwork grouping remains a curatorial proposal.

## Camera and transition baseline
STB-v0.4 contains 15 shots and 14 transitions. Room-to-room transitions use motivated doorframe/wall-edge/column/foreground occlusion hidden cuts, with matched direction, speed, camera height, focal intent and exposure. The central lobby remains a visual orientation cue; the camera does not need to physically traverse every unshown connector. See planning/TRANSITION_PLAN.json and SPATIAL_MOVEMENT_PLAN.json.

## Whitebox strategy
One integrated whitebox scene using CAMERA_DRIVEN_PARTIAL_GEOMETRY. Build only camera-visible room surfaces, artwork display walls, local floor patches, portal/occlusion surfaces, the necessary visible lobby composition and 15 artwork planes. Do not build full unseen return corridors, unshown connectors or hidden backsides. Exact sizes and coordinates remain UNKNOWN. See planning/WHITEBOX_SCOPE.json.

## Unknown / pending
Runtime, aspect ratio, resolution, FPS, codec, narration/music/title cards, official artwork titles/artists, usage rights, permission to crop/enlarge, final architectural dimensions, Blender and solver availability.

## Stop conditions
Gate P remains PENDING_OWNER_REVIEW. No whitebox, .blend scene, camera animation or external tool execution until explicit relevant authorization. Do not push to main; this revision is on a feature branch pending review.

## Recovery
Read AI_READ_INSTRUCTIONS.md, README.md, this file, PROJECT_STATE.json, DECISION_LOG.md, then the room/shot/transition/whitebox and spatial movement manifests. Resume at architecture review; do not restart Phase 0.
