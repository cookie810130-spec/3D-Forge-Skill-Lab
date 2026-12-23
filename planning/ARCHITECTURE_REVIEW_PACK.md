# Architecture Review Pack — Beyond the Canvas

- Version: 0.2.0
- Date: 2026-12-23
- Status: DRAFT_FOR_OWNER_REVIEW
- Skill: 3D Forge Director v0.4.0
- Project ID: beyond-the-canvas-gallery-20261223
- Branch: feature/three-gallery-architecture-v0.2

## 1. Project goal
Create a cinematic video in a contemporary art museum, displaying all 15 customer-supplied oil paintings. Camera movement should show each work as a complete image before approaching selected subjects and painted details. The museum should feel like a coherent exhibition visit, not a sequence of disconnected backdrops.

## 2. Confirmed constraints and asset facts
- 15 raster artworks were supplied and locally inspected; 5 portrait JPEGs (1728×2304) and 10 landscape PNGs (1536×1024). Hashes and stable IDs are recorded in assets/ARTWORK_MANIFEST.json.
- Owner has specified exactly three exhibition rooms.
- Original images remain unmodified.
- Official titles, artists and display/publication rights are unknown.

## 3. Museum spatial program
The museum is one continuous environment and one eventual whitebox scene:
1. Museum entrance — arrival and architectural introduction.
2. Central lobby — main orientation space, visible room entrances, and return point between exhibition chapters.
3. Room A: 人物與生命 — ART_01, ART_04, ART_05, ART_08 (4 works).
4. Room B: 風景與海岸 — ART_02, ART_06, ART_07, ART_13, ART_15 (5 works).
5. Room C: 海洋生態與浪潮 — ART_03, ART_09, ART_10, ART_11, ART_12, ART_14 (6 works).

The three rooms branch from the central lobby. Proposed visitor/camera route: Entrance → Lobby → A → Lobby → B → Lobby → C → Lobby closing. This gives each room a clear identity and avoids forcing all rooms into one elongated corridor. This is a design proposal; plan dimensions, exact door locations and coordinates are UNKNOWN.

## 4. Art curation and display approach
Grouping is based on visible thumbnail content, not official labels. Portrait and landscape image ratios must be preserved. Each painting should have a full-image viewing beat. Close-ups should use source-image crops or controlled camera framing, not 3D reconstructions of painted objects. Enlargement must respect source pixel resolution. Do not crop important artwork content without review.

## 5. Shot and transition proposal
STB-v0.2 retains 15 named shots and 14 transitions. Shots are assigned to Entrance, Lobby and one of the three rooms. Room chapters are separated by returns to the central lobby. Room A presents people and animals; Room B presents landscapes and coasts; Room C presents marine life and waves. The shot and transition manifests include semantic anchors, movement intent, geometry dependencies and QA conditions. Durations/timecodes remain PENDING.

## 6. Minimal whitebox scope
One integrated scene, not multiple disconnected whiteboxes. Proposed spatial components: entrance, lobby, Room A, Room B, Room C, necessary connectors/door openings, and 15 image planes. Only camera-visible/path/transition-dependent surfaces are included. Full unvisited building areas, hidden backsides, unneeded floors, audience crowds, furniture decoration, painting-content reconstruction, final PBR and expensive effects are excluded at this stage. All dimensions are UNKNOWN until derived from approved camera and spatial requirements. See planning/WHITEBOX_SCOPE.json.

## 7. Tools and solver status
Blender native geometry/Python is a candidate for whitebox construction but local installation/version was not checked (NOT_TESTED). BlenderProc and CinemaTraj remain candidates only; neither is claimed installed or integrated. Verify official source, license, fixed version, dependencies and compatibility before any isolated test. No unverified solver is invented. If no validated solver is available, use semantic anchors and Blender-native camera paths with manual placement clearly labeled.

## 8. Technical data flow
15-image ZIP → read-only validation/hash → Artwork Manifest → visual curation into 3 rooms → Shot/Transition baseline → integrated architecture review → Gate P → minimal integrated whitebox → camera walkthrough and QA → Gate A → spatial baseline → artwork layout → final materials/lighting/camera → render and delivery QA.

## 9. Acceptance plan
- All 15 images are registered, readable and assigned to exactly one of the three rooms.
- Each painting appears as a complete image at least once; selected details remain legible and preserve the artist's composition.
- Camera route connects entrance, lobby and all three rooms without discontinuity or wall penetration.
- Return-to-lobby transitions between room chapters are physically supported where the camera travels.
- Whitebox includes only approved geometry tied to shots/transitions/QA.
- Scripted and human visual checks are reported separately.
- Final delivery verifies duration, aspect ratio, resolution, FPS, encoding, missing frames and playability after specs are confirmed.

## 10. Risks and unknowns
- Artwork rights and public display permissions are not confirmed.
- Close-up enlargement may exceed raster resolution.
- Room dimensions, display wall lengths, ceiling heights, door positions and connectors are unknown.
- Runtime, aspect ratio, resolution, FPS, codec and audio/text direction are unknown.
- Blender and external solver environment is unverified.
- Original ZIP (approximately 43.1 MB) is not committed; only manifest metadata/hash is stored at this stage.

## 11. Owner review items
- Confirm or revise the three proposed room themes and artwork assignments.
- Review the lobby branching / return route and overall museum mood.
- Confirm video duration and output format.
- Confirm whether detail crops/enlargements, captions, narration and music are allowed/wanted.
- Confirm usage/display rights for all 15 artworks.

## 12. Roadmap
Owner review → revise package → explicit Gate P approval for v0.2.0 → authorized read-only workstation/Blender/tool preflight → build one integrated minimal whitebox in disposable output → camera walkthrough → Gate A → freeze spatial baseline → artwork placement and final production → render and delivery QA.

## 13. Gate status
Gate P = PENDING_OWNER_REVIEW. This document is not whitebox approval. Do not create whitebox geometry, .blend scene, or camera animation until the owner explicitly approves this exact package/version and its scope.
