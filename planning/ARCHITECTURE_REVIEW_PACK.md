# Architecture Review Pack — Beyond the Canvas

- Version: 0.5.0
- Date: 2026-12-23
- Status: DRAFT_FOR_OWNER_REVIEW
- Skill: 3D Forge Director v0.4.0
- Project ID: beyond-the-canvas-gallery-20261223
- Branch: feature/three-gallery-architecture-v0.2
- Shot / transition baseline: STB-v0.5 (REVIEW_READY; not yet approved)

## 1. Project goal
Create a cinematic modern museum video for all 15 supplied oil paintings. Each work must first be readable as a complete painting, then receive selected close-up treatment to reveal subject details and brushwork without distorting or replacing the original artwork.

## 2. Confirmed constraints and assets
- Exactly three exhibition rooms.
- Owner selected transition style B: cinematic occlusion hidden cuts, to reduce unnecessary modeling.
- Owner requested that picture-frame edges and columns be incorporated into the overall transition plan.
- 15 supplied images were inspected and hashed; original image bytes remain unchanged.
- Official titles, artists, display/publication rights and crop permission remain UNKNOWN.

## 3. Museum spatial program
One integrated scene:
- Public space: museum entrance.
- Public space: central lobby / orientation hall.
- Room A — 人物與生命: ART_01, ART_04, ART_05, ART_08 (4 works).
- Room B — 風景與海岸: ART_02, ART_06, ART_07, ART_13, ART_15 (5 works).
- Room C — 海洋生態與浪潮: ART_03, ART_09, ART_10, ART_11, ART_12, ART_14 (6 works).

The central lobby remains the recognizable spatial hub. The proposal adds two simple rectangular columns to the visible lobby composition: COL_LOBBY_01 is the reusable main occlusion column; COL_LOBBY_02 is a secondary balancing column for the lobby wide shot. No columns are proposed inside the three exhibition rooms. Column count, positions and dimensions remain subject to Gate P and camera validation.

## 4. STB-v0.5 overall camera / transition rhythm
The 14 transitions deliberately alternate between physical movement, strict physical occlusion, and editorial artwork matches. Seven cuts require 100% physical occlusion:

| ID | Transition | Method | Strict 100% cut |
|---|---|---|---|
| T01 | Entrance → lobby | Continuous dolly-in and slight crane/tilt reveal | No |
| T02 | Lobby → Room A | Main lobby column wipe | Yes |
| T03 | ART_01 → ART_04 | Picture-frame side-edge wipe | Yes |
| T04 | ART_04 → ART_08 | Portrait / owl-eye subject match | No |
| T05 | ART_08 → ART_05 | Short wall-parallel lateral reveal | No |
| T06 | Room A → Room B | A exit doorframe / wall edge, resume behind lobby column | Yes |
| T07 | ART_02 → ART_15 | Picture-frame side-edge wipe | Yes |
| T08 | ART_15 → ART_07 / ART_13 | Color / landscape composition match | No |
| T09 | ART_13 → ART_06 | Actual Room B display-wall corner wipe | Yes |
| T10 | Room B → Room C | B exit wall edge, resume behind lobby column | Yes |
| T11 | ART_03 → ART_10 | Coral branch / jellyfish shape match | No |
| T12 | ART_10 → ART_09 | Jellyfish bell / whale-back shape match | No |
| T13 | ART_09 → ART_11 / ART_12 / ART_14 | Brushstroke and wave-motion match | No |
| T14 | Room C → closing lobby | C exit doorframe, resume behind lobby column and pull back | Yes |

Full pre-cut, cut-point, post-cut and geometry definitions are in `planning/TRANSITION_PLAN.json`. The reusable catalog is `planning/TRANSITION_LIBRARY.json`.

## 5. Artwork frame system
- All 15 works use one consistent ultra-thin, low-reflection, minimalist 3D display-side-frame proposal.
- The source image remains untouched. The frame sits outside the full image plane and must not crop or overlap image content.
- T03 uses the side-return of ART_01 / ART_04 frames; T07 uses ART_02 / ART_15.
- The camera approaches the frame side, not the artwork face. The frame side-return must cover 100% before the cut. Never pass through a canvas or frame.
- If the frame side cannot fully occlude the view in the approved camera setup, convert that transition to a visible lateral track; do not lower the 100% threshold.
- Frame profile dimensions are UNKNOWN and must be derived only after Gate P during authorized whitebox calibration.

## 6. Lobby column system
- Proposed count: two low-polygon rectangular column proxies in the central lobby only.
- COL_LOBBY_01: main occlusion / reveal column reused at T02, T06, T10 and T14.
- COL_LOBBY_02: secondary composition-balancing column for S02/S15 only when visible and useful.
- Columns must not block room portals, artworks or the camera-safe travel envelope.
- No columns are proposed inside Room A, B or C.
- Exact positions and dimensions remain UNKNOWN; validate full-frame coverage and camera clearance after Gate P.

## 7. Reduced camera-driven whitebox
One integrated scene with nine logical geometry groups:
1. G_ENTRY_VISIBLE — entrance and short visible threshold.
2. G_LOBBY_VISIBLE — visible lobby surfaces and three room portals.
3. G_ROOM_A_VISIBLE — only camera-visible Room A wall/floor/portal surfaces.
4. G_ROOM_B_VISIBLE — only camera-visible Room B surfaces and actual short wall corner for T09.
5. G_ROOM_C_VISIBLE — only camera-visible Room C wall/floor/portal surfaces.
6. G_OCCLUDERS — doorframes, wall edges and local occlusion faces for seven strict cuts.
7. G_ARTWORK_PLANES — 15 original-ratio artwork image planes.
8. G_ARTWORK_FRAME_EDGES — simple, consistent frame-side proxies for all 15 artworks.
9. G_LOBBY_COLUMNS — COL_LOBBY_01 and COL_LOBBY_02.

Do NOT build full unseen return corridors, wall backsides, unvisited rooms/floors, columns inside exhibition rooms, ornate frames, reflective glass, geometry covering the original image, furniture/crowds/decor without shot dependency, final PBR, complex lighting or expensive effects in the whitebox phase.

## 8. Strict hidden-cut QA
Required strict cut IDs: T02, T03, T06, T07, T09, T10, T14.
- Verify measured frame occlusion = 100% on every strict cut.
- Verify screen direction, movement speed, camera height, focal intent, exposure and white balance.
- Verify no collision or penetration through frame, canvas, column, wall or floor.
- Verify the post-cut reveal provides recognizable spatial orientation.
- If any physical occluder fails full coverage, redesign the shot as a visible move or explicit editorial match cut.
- Motion blur, shadow, darkness, defocus, whip-pan and light bloom do not count as physical occlusion by themselves.
- Scripted checks and human visual review must be reported separately.

## 9. Tools and solver status
Blender native geometry/Python remains a candidate; local installation/version is NOT_TESTED. BlenderProc and CinemaTraj remain candidates only, not installed or integrated claims. Validate official source, license, fixed version, dependencies and compatibility before isolated tests. No environment preflight or whitebox generation has been authorized.

## 10. Data flow and persistent state
15-image ZIP → read-only validation/hash → artwork / room manifests → STB-v0.5 shot and transition baseline → architecture review → Gate P → authorized environment/tool preflight → one minimal integrated whitebox with frame/column/occlusion proxies → camera walkthrough and seven-cut QA → Gate A → spatial baseline → artwork layout / finishing → render and delivery QA.

The repository is the Single Source of Truth. Read AI_READ_INSTRUCTIONS.md, PROJECT_CONTEXT.md, PROJECT_STATE.json, DECISION_LOG.md, then the room, shot, transition-library, transition-plan, whitebox and spatial manifests before resuming.

## 11. Risks and unknowns
- Artwork display/publication rights and crop permission are unconfirmed.
- Excessive detail magnification may exceed source raster resolution.
- Picture-frame side edges may be too narrow to provide full occlusion; test after Gate P and fall back to lateral tracking if needed.
- Lobby columns may block room portals or the camera path; verify line of sight and collision clearance.
- Hidden cuts can show jumps if occlusion or motion does not match.
- Exact room dimensions, column positions and frame profiles remain UNKNOWN.
- Runtime, aspect ratio, resolution, FPS, codec, narration/music/title-card decisions remain unknown.
- Blender and solver availability is unverified.

## 12. Owner review items
1. Review the three-room assignment and central-lobby hub.
2. Review the 14-transition rhythm, especially the seven 100% occlusion points.
3. Review the ultra-thin frame-side system on all 15 artworks and its use at T03/T07.
4. Review the two proposed lobby columns and the repeated use of COL_LOBBY_01.
5. Review reduced whitebox scope: no full unseen corridors and no exhibition-room columns.
6. Confirm output specifications, narration/music/title cards and artwork usage rights.

## 13. Roadmap
Owner review → revise package → explicit Gate P approval of this exact STB-v0.5 architecture package and whitebox scope → authorized read-only environment/tool checks → build one minimal integrated whitebox in a disposable output directory → camera walkthrough and seven-cut QA → Gate A approval → freeze spatial baseline → final artwork layout/lighting/camera → render, encode and delivery QA.

## 14. Gate status
Gate P = PENDING_OWNER_REVIEW. The owner's request to add picture-frame edges and columns confirms those design elements should be included in the proposal; it does not approve the complete architecture package or authorize whitebox generation. Do not create whitebox geometry, a .blend scene or camera animation until the owner explicitly approves this exact STB-v0.5 package and its scope.
