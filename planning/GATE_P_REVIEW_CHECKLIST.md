# Gate P Owner Review Checklist — STB-v0.5

- Project: Beyond the Canvas
- Branch: `feature/three-gallery-architecture-v0.2`
- Baseline: STB-v0.5
- Status: PENDING_OWNER_REVIEW
- Whitebox status: NOT CREATED

## A. Overall museum structure

- One integrated scene.
- One entrance and one central lobby.
- Exactly three exhibition rooms:
  - Room A — 人物與生命: ART_01, ART_04, ART_05, ART_08.
  - Room B — 風景與海岸: ART_02, ART_06, ART_07, ART_13, ART_15.
  - Room C — 海洋生態與浪潮: ART_03, ART_09, ART_10, ART_11, ART_12, ART_14.
- The central lobby is a recognizable orientation hub. Hidden cuts may skip unseen return corridors.

## B. Picture-frame system

- One ultra-thin, low-reflection external display-side frame style for all 15 artworks.
- Source images remain immutable, full aspect ratio and uncropped.
- T03 uses the side-returns of ART_01 and ART_04.
- T07 uses the side-returns of ART_02 and ART_15.
- Only the frame side-return may occlude the lens; never use the artwork face.
- Front trim remains visually thin. Side-return depth/width is a separate camera-driven parameter and remains UNKNOWN until whitebox calibration.
- If the side-return cannot reach 100% coverage, replace the wipe with visible lateral tracking.

## C. Lobby column system

- `COL_LOBBY_01`: main reusable transition column at T02/T06/T10/T14.
- `COL_LOBBY_02`: optional secondary wide-shot balance column for S02/S15.
- Both are simple rectangular low-polygon proxies, not detailed finished architecture.
- Columns exist only in the central lobby in this proposal; no columns are added inside Room A/B/C.
- They must not block the three room portals or the camera-safe path.
- Exact count, position and dimensions remain proposed / UNKNOWN until review and whitebox verification. COL_LOBBY_02 may be removed if it does not improve composition.

## D. Fourteen-transition rhythm

| ID | Transition | Type |
|---|---|---|
| T01 | Entrance → lobby reveal | Visible camera move |
| T02 | Lobby main column → Room A | Strict 100% occlusion |
| T03 | ART_01 frame edge → ART_04 frame edge | Strict 100% occlusion |
| T04 | ART_04 portrait → ART_08 owl eye | Editorial subject match |
| T05 | ART_08 → ART_05 | Visible wall-parallel tracking |
| T06 | Room A exit → lobby main column → Room B | Strict 100% occlusion |
| T07 | ART_02 frame edge → ART_15 frame edge | Strict 100% occlusion |
| T08 | ART_15 → ART_07 / ART_13 | Editorial color/composition match |
| T09 | Room B actual wall corner → ART_06 | Strict 100% occlusion |
| T10 | Room B exit → lobby main column → Room C | Strict 100% occlusion |
| T11 | ART_03 coral → ART_10 jellyfish | Editorial shape match |
| T12 | ART_10 jellyfish → ART_09 whale | Editorial shape match |
| T13 | ART_09 whale → ART_11/12/14 waves | Editorial brushstroke/motion match |
| T14 | Room C exit → lobby main column → closing wide | Strict 100% occlusion |

Seven strict physical cuts: T02, T03, T06, T07, T09, T10, T14.

## E. Whitebox scope proposed for approval

One integrated whitebox scene with nine logical geometry groups:
1. Entry visible surfaces.
2. Lobby visible surfaces and three portals.
3. Room A visible surfaces.
4. Room B visible surfaces and actual local wall corner if needed.
5. Room C visible surfaces.
6. Local occluders for the seven strict cuts.
7. Fifteen artwork image planes.
8. Fifteen minimal frame-side proxies.
9. Two proposed lobby columns (secondary column may be omitted after composition check).

Not included: full unseen return corridors, wall backsides, hidden building structure, columns inside exhibition rooms, ornate frames, reflective glass, furniture/crowds or 3D reconstruction of objects inside paintings.

## F. Acceptance conditions after Gate P

- Each of the seven strict cuts reaches measured 100% physical frame occlusion.
- Screen direction, camera height, focal intent, movement speed, exposure and white balance match.
- No camera penetration through wall, frame, canvas or column.
- All 15 artworks are shown full-frame at least once.
- Frame side edges do not cover source image content.
- Lobby columns do not block room entrances or final wide-shot readability.
- T09 uses a real required wall corner or is downgraded to visible tracking.
- Scripted checks and visual review are reported separately.

## G. Approval boundary

Approval of this checklist means approval of the STB-v0.5 architecture concept and its reduced whitebox scope only. It does not approve the final render, finished materials, lighting, duration or delivery settings.

Current status: Gate P remains pending. No whitebox, .blend scene or camera animation may be created until the owner explicitly approves this complete package.
