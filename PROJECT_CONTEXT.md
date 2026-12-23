# Project Context — Beyond the Canvas

- Project ID: beyond-the-canvas-gallery-20261223
- Skill: 3D Forge Director v0.4.0
- Updated: 2026-12-23
- Phase/stage: CLOUD_WHITEBOX_PREVIEW / PHASE_6_APPROVED_CLOUD_720P_WHITEBOX_RENDER
- Working mode: EXECUTE_PREVIEW
- Gate P: APPROVED_FOR_PREVIEW_ONLY
- Camera/transition baseline: STB-v0.5 / APPROVED_FOR_PREVIEW_ONLY
- Active branch: feature/three-gallery-architecture-v0.2

## Goal
Create a cinematic modern museum video for all 15 supplied oil paintings, using camera movement and editorial matching to reveal each painting's main subject and selected details.

## Confirmed
- 15 supplied images were readable and SHA-256 hashed; details are in assets/ARTWORK_MANIFEST.json.
- Exactly three exhibition rooms are required.
- Owner selected transition style B: cinematic occlusion hidden cuts, specifically to reduce unnecessary modeling.
- Owner requested picture-frame edge and column transitions to be included in the overall plan.
- User requires strict adherence to Skill v0.4.0 and Gate P.

## Proposed museum structure
One integrated scene: entrance → central lobby → three themed rooms.
- Room A — 人物與生命: ART_01, ART_04, ART_05, ART_08 (4 works).
- Room B — 風景與海岸: ART_02, ART_06, ART_07, ART_13, ART_15 (5 works).
- Room C — 海洋生態與浪潮: ART_03, ART_09, ART_10, ART_11, ART_12, ART_14 (6 works).
The central lobby is the visual hub. Two simple rectangular columns are proposed there only: COL_LOBBY_01 as the reusable transition column, COL_LOBBY_02 as a secondary composition balance. No columns are proposed inside the three rooms. Artwork grouping and exact column placement remain proposals.

## STB-v0.5 camera and transition baseline
14 transitions are planned:
- T01 continuous entrance-to-lobby reveal.
- T02 column wipe into Room A.
- T03 picture-frame side-edge wipe ART_01 → ART_04.
- T04 subject match ART_04 → ART_08.
- T05 local wall-parallel tracking to ART_05.
- T06 A exit doorframe/wall occlusion, resume behind lobby column, reveal B.
- T07 picture-frame side-edge wipe ART_02 → ART_15.
- T08 color/composition match ART_15 → ART_07 / ART_13.
- T09 Room B display-wall corner occlusion to ART_06.
- T10 B exit wall-edge occlusion, resume behind lobby column, reveal C.
- T11 coral-to-jellyfish shape match.
- T12 jellyfish-to-whale shape match.
- T13 whale-to-wave brushstroke/motion match.
- T14 C exit occlusion, resume behind lobby column and reveal closing lobby.
Seven strict physical hidden cuts require 100% frame coverage: T02/T03/T06/T07/T09/T10/T14.

## Artwork frame system
A uniform ultra-thin, low-reflection external 3D display-side frame is proposed for all 15 works. Original image files remain unchanged and full image content must not be cropped or covered. Only ART_01/ART_04 and ART_02/ART_15 frame side-returns are used for T03/T07. If a frame edge cannot achieve 100% coverage, that transition becomes a visible wall-parallel move.

## Whitebox strategy
One integrated whitebox, nine logical geometry groups: entry visible, lobby visible, Room A/B/C visible, occluders, artwork planes, artwork frame edges, and lobby columns. Geometry remains camera-driven and partial. Two columns are proposed in the lobby only. No full unseen return corridors, hidden backsides or unvisited rooms. Exact sizes and coordinates remain UNKNOWN.

## Gate P authorization
- Owner explicitly approved the complete STB-v0.5 package for a disposable integrated whitebox and a public experimental 720p MP4 preview.
- All 15 artworks are owner-confirmed AI-generated and authorized for this project's preview MP4.
- No general reuse license is inferred. Original source files remain immutable.
- Gate A remains NOT_STARTED; dimensions and coordinates stay PROTOTYPE_ONLY; no merge to main.

## Unknown / pending
Runtime, aspect ratio, resolution, FPS, codec, narration/music/title cards, official artwork titles/artists, usage rights, permission to crop/enlarge, final architectural dimensions, frame profiles, column positions, Blender and solver availability.

## Stop conditions
Gate P is APPROVED for the disposable whitebox and 720p preview only. Gate A remains NOT_STARTED. No final spatial baseline or production scene is authorized. Do not push to main; this revision is on the feature branch pending review.

## Recovery
Read AI_READ_INSTRUCTIONS.md, README.md, this file, PROJECT_STATE.json, DECISION_LOG.md, then the room/shot/transition-library/transition/whitebox and spatial manifests. Resume at architecture review; do not restart Phase 0.
