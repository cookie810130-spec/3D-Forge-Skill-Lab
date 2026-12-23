# Architecture Review Pack — Beyond the Canvas

- Version: 0.4.0
- Date: 2026-12-23
- Status: DRAFT_FOR_OWNER_REVIEW
- Skill: 3D Forge Director v0.4.0
- Project ID: beyond-the-canvas-gallery-20261223
- Branch: feature/three-gallery-architecture-v0.2
- Shot / transition baseline: STB-v0.4 (REVIEW_READY; not yet approved)

## 1. Project goal
Create a cinematic modern museum video for all 15 supplied oil paintings. Each work must first be readable as a complete painting, then receive selected close-up treatment to reveal subject details and brushwork without distorting or replacing the original artwork.

## 2. Confirmed constraints and assets
- Exactly three exhibition rooms.
- Owner explicitly selected transition style B: cinematic occlusion hidden cuts, to reduce unnecessary modeling.
- 15 supplied images inspected and hashed; 5 portrait JPEG (1728×2304) and 10 landscape PNG (1536×1024); see assets/ARTWORK_MANIFEST.json.
- Original images remain unmodified.
- Official titles, artists and display/publication rights remain UNKNOWN.

## 3. Museum spatial program
One integrated museum scene:
- Public space: museum entrance.
- Public space: central lobby / orientation hall.
- Room A: 人物與生命 — ART_01, ART_04, ART_05, ART_08 (4 works).
- Room B: 風景與海岸 — ART_02, ART_06, ART_07, ART_13, ART_15 (5 works).
- Room C: 海洋生態與浪潮 — ART_03, ART_09, ART_10, ART_11, ART_12, ART_14 (6 works).

The central lobby remains the recognizable spatial hub. It does not require full surrounding wings or complete corridors to each room where those paths are never shown. Room assignments remain a curation proposal.

## 4. Camera and transition style — B: cinematic occlusion hidden cuts
The owner's selected style uses real architectural occluders to conceal edits:
1. Camera approaches a motivated doorframe, wall edge, column or foreground wall.
2. The occluder progressively covers the image until it reaches 100% frame coverage.
3. Perform the hidden edit only at full occlusion.
4. Resume from a matched position/composition on the next shot, maintaining screen direction, camera height, focal intent, motion speed, exposure and color continuity.
5. Move away from the occluder to reveal the lobby or next exhibition room.

The purpose is to avoid constructing unseen return corridors, long connectors and hidden building areas merely to preserve an unshown continuous walk. The central lobby can be shown as a short orientation cue before the next room reveal; the camera need not physically traverse every meter between portals.

### Key room transitions
- T02: Lobby → Room A. Pan to Room A portal; approach frame-filling doorframe; cut at full occlusion; continue from the room-side frame and reveal the artwork wall.
- T06: Room A → Room B. Approach Room A exit frame/wall edge; cut at full occlusion; resume beside the Room B-side lobby reveal, briefly establish the lobby cue, then reveal Room B.
- T10: Room B → Room C. Repeat the motivated doorframe/wall-edge wipe, resume near the Room C-side lobby cue and reveal Room C.
- T14: Room C → final lobby view. Hide the edit at Room C exit frame; resume behind a lobby-side occluder and pull away into the closing wide shot.

Within-room artwork changes use wall-parallel local tracking when a real movement is needed, or editorial match cuts where no physical travel is implied.

## 5. Artwork camera language
- Establish each artwork as a complete image first.
- Use near-front-facing push-ins and controlled pan/tilt within the source image to show details.
- Return to the complete painting before moving on.
- Use wall-parallel lateral tracking for local gallery travel.
- Do not orbit around a flat artwork plane or pass through the canvas.
- Preserve the original aspect ratio and respect raster resolution when enlarging.

S09 separately presents ART_07 and ART_13. S14 separately presents ART_11, ART_12 and ART_14. Together the shot beats cover all 15 image IDs.

## 6. Reduced camera-driven whitebox
One integrated whitebox scene. Proposed geometry is limited to:
- Entrance surfaces seen in the opening shot.
- The visible central lobby footprint and only the room portals needed by the establishing/closing compositions.
- Camera-visible sections of Room A, B and C: artwork walls, local floor patches and visible side surfaces.
- Doorframe edges, wall corners, columns or foreground panels that actually cover the frame at hidden-edit points.
- The 15 artwork image planes with original aspect ratios.

Explicitly do NOT build:
- Full unseen return corridors between room and lobby.
- Long connectors between Room A, B and C that are skipped by hidden edits.
- Wall backsides, building structure, unvisited rooms/floors or unseen ceiling details.
- Furniture, crowds, decoration or painting-content 3D reconstruction without shot/QA dependencies.
- Final PBR, complex lighting, particles or expensive effects in the whitebox phase.

A short connector or additional wall portion may be added only if an approved shot reveals it, the camera physically travels through it, or it changes occlusion/lighting/reflection/QA. Record the exact shot/transition dependency before adding it. The scope is DRAFT and does not authorize generation.

## 7. Spatial continuity and cut QA
Hidden cuts reduce geometry, not continuity requirements. Each cut must pass:
- Full-frame occlusion at the cut point (100% coverage).
- Matched screen direction and compatible motion speed.
- Compatible camera height and focal-length intent.
- Compatible exposure/white balance/contrast where the surfaces meet.
- Plausible reveal of lobby or next room; avoid viewer disorientation.
- No wall/canvas penetration in the visible portions.
- No geometry built solely to support unseen camera travel.

Scripted checks and human visual review must be reported separately. No claim of zero collision unless the test method supports it.

## 8. Tools and solver status
Blender native geometry/Python remains a candidate; local installation/version is NOT_TESTED. BlenderProc and CinemaTraj remain candidates only, not installed or integrated claims. Validate official source, license, fixed version, dependencies and compatibility before isolated tests. Do not invent unverified solvers. If no validated solver exists, use explicitly labeled manual semantic anchors and Blender-native camera preview after approval.

## 9. Data flow and persistent project state
15-image ZIP → read-only validation/hash → artwork / room manifests → STB-v0.4 shot and transition baseline → architecture review → Gate P → authorized environment/tool preflight → one minimal integrated whitebox with occlusion proxies → camera walkthrough and cut QA → Gate A → spatial baseline → artwork layout / finishing → render and delivery QA.

The repository is the Single Source of Truth. Read README and AI_READ_INSTRUCTIONS, then PROJECT_CONTEXT, PROJECT_STATE, DECISION_LOG and the current manifests before resuming.

## 10. Acceptance criteria
- Exactly three exhibition rooms; all 15 artworks assigned once and shown in full at least once.
- Opening and closing shots establish the entrance/lobby and three-room organization.
- Each hidden cut occurs at 100% occlusion and matches direction, speed, camera height, focal intent and exposure.
- The post-cut reveal provides enough spatial orientation.
- No unneeded corridor or unseen geometry is present in the whitebox.
- Artwork images keep native aspect ratio; detail magnification is source-resolution aware.
- Camera remains clear of visible walls and artwork planes.
- Scripted checks and human visual review are separately documented.
- Final delivery meets confirmed duration/aspect/resolution/FPS/codec specifications.

## 11. Risks and unknowns
- Artwork rights and crop permission are unconfirmed.
- Excessive detail magnification may exceed source raster resolution.
- Hidden cuts can cause spatial confusion or visible jumps if occlusion/motion does not match; T06/T10/T14 require special review.
- Exact dimensions and room sizes remain unknown.
- Runtime, aspect ratio, resolution, FPS, codec, narration/music/title-card decisions remain unknown.
- Blender and solver availability is unverified.

## 12. Owner review items
1. Review the three room assignments and lobby hub layout.
2. Review STB-v0.4 use of full-frame doorframe/wall-edge hidden cuts at T02/T06/T10/T14.
3. Review reduced whitebox scope: no full unseen return corridors; only visible geometry and actual occluders.
4. Confirm video runtime/output specs and whether captions, narration, music or image crops are wanted.
5. Confirm usage/display rights for the 15 paintings.

## 13. Roadmap
Owner review → revise package → explicit Gate P approval of v0.4.0 → authorized read-only environment/tool checks → build one minimal integrated whitebox in a disposable output directory → camera walkthrough and hidden-cut QA → Gate A approval → freeze spatial baseline → final artwork layout/lighting/camera → render, encode and delivery QA.

## 14. Gate status
Gate P = PENDING_OWNER_REVIEW. The owner's selection of transition style B confirms the preferred transition style only; it does not approve the entire architecture package or authorize whitebox generation. Do not create whitebox geometry, .blend scene or camera animation until the owner explicitly approves this exact v0.4.0 package and its scope.
