# Architecture Review Pack — Beyond the Canvas

- Version: 0.3.0
- Date: 2026-12-23
- Status: DRAFT_FOR_OWNER_REVIEW
- Skill: 3D Forge Director v0.4.0
- Project ID: beyond-the-canvas-gallery-20261223
- Branch: feature/three-gallery-architecture-v0.2
- Camera/transition baseline: STB-v0.3 (REVIEW_READY, not approved)

## 1. Project goal
Create a cinematic modern museum video for all 15 supplied oil paintings. Each work must first be readable as a complete painting, then receive selected close-up treatment to reveal subject details and brushwork without distorting or replacing the original artwork.

## 2. Confirmed constraints and assets
- Exactly three exhibition rooms (owner-confirmed).
- 15 supplied images inspected and hashed; 5 portrait JPEG (1728×2304) and 10 landscape PNG (1536×1024); see assets/ARTWORK_MANIFEST.json.
- Original images remain unmodified.
- Official titles, artists, and display/publication rights are UNKNOWN.

## 3. Museum spatial program
One integrated museum scene:
- Public space 1: Museum entrance.
- Public space 2: Central lobby / orientation hall.
- Room A: 人物與生命 — ART_01, ART_04, ART_05, ART_08 (4 works).
- Room B: 風景與海岸 — ART_02, ART_06, ART_07, ART_13, ART_15 (5 works).
- Room C: 海洋生態與浪潮 — ART_03, ART_09, ART_10, ART_11, ART_12, ART_14 (6 works).

## 4. Spatial layout and visitor/camera circulation
Proposed topology: hub-and-spoke. The entrance leads into the central lobby. Three separate room doorways branch from the lobby. For concept planning, Room A may sit on one side wing, Room B on the opposite side wing and Room C on the far/rear wing. These are relative cues only; no coordinates, dimensions, room proportions or exact compass directions are fixed.

Camera route: Entrance → Lobby → Room A → Lobby → Room B → Lobby → Room C → Lobby closing. The central lobby is a visible spatial node, not an invisible teleport point. Each room is entered and exited through a doorway. Short connectors are only built where the camera travels.

Conceptual topology (not to scale):
```text
                 [ROOM C]
                    |
[ROOM A] ---- [CENTRAL LOBBY] ---- [ROOM B]
                    |
                [ENTRANCE]
```

## 5. Camera language inside the museum
- Entrance: slow forward dolly, cross threshold, slight crane-up to reveal the lobby.
- Lobby: stable wide establishing view; slow pan to show three room portals; pause at lobby center before each branch.
- Room entrance: pan to the chosen portal, dolly through doorway, then turn toward display wall.
- Artwork: first show complete image front-on; then gentle push-in and controlled pan/tilt over source image; return to full image before moving on.
- Between artworks in one room: wall-parallel lateral tracking. Do not cut diagonally through rooms or walls.
- Room exit: pull back from the final painting, turn toward exit, travel along a clear aisle and cross the doorway back to lobby.
- Between rooms: show return to lobby, reorient toward next portal, and cross into next room. No unexplained teleport cuts.
- Closing: return to lobby center and combine slow dolly-out with crane-up to reveal lobby and all three room entrances.

Do not orbit around a flat painting plane or pass the camera through a canvas. A hidden edit at a doorframe/foreground occlusion is optional only if camera position, heading, direction and speed match across the edit; it cannot erase the logical spatial route.

## 6. Inter-room transition specification
STB-v0.3 defines all 14 shot transitions and movement sequences in planning/TRANSITION_PLAN.json. Critical composite transitions:
- T06: Room A → exit A → central lobby → orient to B → enter Room B.
- T10: Room B → exit B → central lobby → orient to C → enter Room C.
- T14: Room C → exit C → central lobby → final wide pullback/crane-up.

These transitions require continuous connector geometry and visible thresholds. Within-room transitions use lateral tracking when the camera physically moves; editorial match cuts are allowed only when no physical travel is implied.

## 7. Artwork presentation and camera QA
All 15 artworks have stable IDs and per-artwork presentation beats. S09 separately presents ART_07 and ART_13. S14 separately presents ART_11, ART_12 and ART_14. Every painting gets a full-image hold before details. Preserve native aspect ratio. Detail crops must respect source resolution. Keep artwork surface nearly front-on; use small pan/tilt within the image rather than orbiting around it.

## 8. Minimal whitebox scope
One integrated whitebox scene: entrance, central lobby, Room A, Room B, Room C, necessary portals/connectors/turning space, and 15 artwork image planes. Geometry must be camera-driven and tied to shots, transitions and QA. Do not build unvisited building areas, hidden backsides, unneeded levels, crowds, decoration, painting-content 3D reconstructions, final PBR materials or costly effects. Exact dimensions and XYZ remain UNKNOWN pending Gate P and subsequent spatial derivation.

## 9. Tools and solver status
Blender native geometry/Python remains a candidate; local installation/version is NOT_TESTED. BlenderProc and CinemaTraj remain candidates only, not installed or integrated claims. Validate official source, license, fixed version, dependencies and compatibility before isolated tests. Do not invent unverified solvers.

## 10. Technical workflow
15-image ZIP → read-only asset validation/hash → artwork and room manifests → shot/transition baseline → camera/spatial movement review → Gate P → authorized environment/tool preflight → one minimal integrated whitebox → camera walkthrough → QA → Gate A → spatial baseline → final artwork layout/lighting/camera → rendering and delivery QA.

## 11. Acceptance criteria
- Exactly three exhibition rooms; all 15 artworks assigned once and presented at least once in full.
- Physical camera route connects entrance, lobby and all rooms through visible thresholds.
- Camera returns to lobby between room chapters; no unexplained room-to-room teleport.
- Within-room camera movement is continuous where specified; artwork stays readable, near-front-on and undistorted.
- No camera crosses walls or artwork planes; movement is reviewed at entry, midpoint, exit and transitions.
- Scripted checks and human visual review are reported separately.
- Final video meets confirmed resolution/FPS/aspect/time/codec specs.

## 12. Risks and unknowns
Artwork rights and crop permission are unconfirmed. Exact dimensions, door widths, wall lengths, room heights and route clearances are unknown. Runtime and output specs are unknown. Blender and solver availability is unverified. Detail magnification may exceed source pixel resolution.

## 13. Owner review items
1. Approve/revise the hub-and-spoke layout and conceptual placement of A/B/C around the lobby.
2. Approve/revise the physical transition method: leave each room → return to central lobby → enter next room.
3. Approve/revise camera language: full-frame first, front-on push-in, wall-parallel tracking, return to full-frame.
4. Confirm runtime, output format, audio/text and crop permission when ready.

## 14. Gate status
Gate P = PENDING_OWNER_REVIEW. This package is not whitebox authorization. No whitebox geometry, .blend scene or camera animation may be generated until the owner explicitly approves this exact v0.3.0 architecture package and scope.
