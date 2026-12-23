# AI Read Instructions

## Mandatory recovery order
1. Read this file and README.md.
2. Read PROJECT_CONTEXT.md, PROJECT_STATE.json, DECISION_LOG.md.
3. Read planning/ARCHITECTURE_REVIEW_PACK.md and planning/EXHIBITION_ROOM_MANIFEST.json.
4. Read planning/SPATIAL_MOVEMENT_PLAN.json, OCCLUSION_TRANSITION_SPEC.json, CAMERA_CONCEPT.json, CAMERA_REQUIREMENTS.json.
5. Read planning/TRANSITION_LIBRARY.json, SHOT_MANIFEST.json, TRANSITION_PLAN.json, WHITEBOX_SCOPE.json, GATE_P_REVIEW_CHECKLIST.md, ARCHITECTURE_CONSISTENCY_AUDIT.md and other current planning files.
6. Verify branch and commit; compare state with repository.
7. Preserve CONFIRMED / PROPOSED / ASSUMED / UNKNOWN / BLOCKED distinctions.

## Non-negotiable rules
- Follow 3D Forge Director Skill v0.4.0.
- Exactly three exhibition rooms are owner-confirmed. Entrance and central lobby are public spaces, not exhibition rooms.
- Current room assignment is a proposal: Room A 人物與生命 (4); Room B 風景與海岸 (5); Room C 海洋生態與浪潮 (6).
- One integrated museum scene: entrance, central lobby, three rooms and only camera-visible geometry.
- Owner selected transition style B: cinematic occlusion hidden cuts.
- Owner requested picture-frame edge and column transitions; STB-v0.5 proposes one consistent thin display-side frame profile for all works and two rectangular columns in the lobby only.
- Strict hidden cuts: T02/T03/T06/T07/T09/T10/T14. Each must reach exactly 100% physical frame occlusion before edit. Match screen direction, camera height, focal intent, motion speed, exposure and white balance.
- COL_LOBBY_01 is reused as a recurring spatial cue. COL_LOBBY_02 is a secondary lobby-wide composition element. Do not add columns inside the exhibition rooms without an approved shot/QA dependency.
- Artwork frame-side wipes use the frame side-return only, never the painting face or the source image. Do not cross the canvas plane. Original image assets remain immutable and uncropped.
- Cross-room hidden cuts show a motivated approach to an occluder, hide the edit at full occlusion, then reveal a coherent lobby cue or next room. Do not model unseen return corridors.
- Build only visible surfaces on both sides of edits, occluders, local room display walls/floor patches, lobby composition, 15 artwork planes, thin frame edges and two lobby columns.
- Artwork shots: full image first; near-front-facing push-in and controlled pan/tilt within source image for details; wall-parallel local tracking; never orbit around flat artwork planes or pass through the canvas.
- Editorial subject/color/shape/brushstroke matches are not physical hidden cuts and do not require transition geometry.
- Gate P is APPROVED for the exact STB-v0.5 disposable integrated whitebox and cloud 720p preview only. Gate A remains NOT_STARTED; no production baseline is approved.
- Do not invent dimensions, coordinates, timecodes or solver capabilities.
- Camera-driven partial geometry only after Gate P approval.
- Do not overwrite approved baselines or push main without explicit authorization.
- External code is untrusted; review source, license, versions and dependencies before isolated tests.
- Keep artwork originals immutable; preserve SHA-256 records.
- Update state/context/decision log on meaningful changes.

## Current state
STB-v0.5 Gate P is APPROVED for a disposable integrated whitebox and public experimental 720p preview MP4 only. All 15 paintings are owner-confirmed AI-generated and may appear in this project's preview. Gate A is NOT_STARTED; all spatial values remain PROTOTYPE_ONLY. Keep the work on feature/three-gallery-architecture-v0.2 and do not touch main.
