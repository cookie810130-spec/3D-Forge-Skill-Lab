# Architecture Consistency Audit — STB-v0.5

- Date: 2026-12-23
- Project: Beyond the Canvas
- Branch: `feature/three-gallery-architecture-v0.2`
- Baseline checked: STB-v0.5
- Audit type: Cross-file structural and reference validation
- Result: DOCUMENT CONSISTENCY PASS
- Visual / geometric feasibility: NOT TESTED (requires authorized whitebox)

## 1. Checks passed

| Check | Result | Evidence |
|---|---|---|
| Source artwork manifest | PASS | 15 artwork IDs, ART_01–ART_15 |
| Shot manifest | PASS | 15 shots, order 1–15 |
| Artwork coverage | PASS | 15 unique artwork IDs used; no duplicate assignments |
| Room assignment | PASS | A=4, B=5, C=6; total 15 |
| Transition plan | PASS | 14 transitions |
| Transition references | PASS | All from/to shot IDs resolve |
| Transition ID uniqueness | PASS | No duplicate transition IDs |
| Strict hidden-cut count | PASS | 7: T02/T03/T06/T07/T09/T10/T14 |
| Occlusion spec alignment | PASS | Same seven IDs as TRANSITION_PLAN |
| Spatial plan alignment | PASS | Same seven IDs in occlusion_cut_protocol |
| Whitebox geometry | PASS | 9 logical geometry groups |
| Persistent project state | PASS | STB-v0.5; Gate P pending |
| Branch isolation | PASS | Changes remain on feature branch; main untouched |

## 2. Geometry groups

1. `G_ENTRY_VISIBLE`
2. `G_LOBBY_VISIBLE`
3. `G_ROOM_A_VISIBLE`
4. `G_ROOM_B_VISIBLE`
5. `G_ROOM_C_VISIBLE`
6. `G_OCCLUDERS`
7. `G_ARTWORK_PLANES`
8. `G_ARTWORK_FRAME_EDGES`
9. `G_LOBBY_COLUMNS`

## 3. Feasibility risks deferred to whitebox

### R1 — Artwork frame edge must fill the entire image
The visible front trim can remain extremely thin, but the side-return surface may need enough depth/width to cover the camera view. The front-facing profile and the side occlusion surface are separate design dimensions. Do not set numeric dimensions now. At T03 and T07, measure actual frame coverage. If coverage is less than 100%, convert that transition to visible lateral tracking; do not weaken the hidden-cut rule.

### R2 — Main lobby column sightlines
`COL_LOBBY_01` is reused across T02/T06/T10/T14. It must provide full occlusion while not blocking the three room portals, the opening/closing composition or the camera-safe path. Verify each camera view independently. `COL_LOBBY_02` is a secondary composition proposal and may be omitted if it blocks a portal or adds no useful balance.

### R3 — Room B wall corner T09
Only use a real display-wall return that belongs to the approved room layout. Do not add an artificial isolated wall solely to force a wipe. If a natural corner cannot reach 100% coverage or makes the camera path awkward, replace T09 with a visible wall-parallel track.

### R4 — Repeated column motif
Reusing the same lobby column supports spatial identity, but its screen position and movement direction should vary naturally across chapters. Avoid identical-looking wipes at every chapter boundary.

## 4. Explicit non-findings

This audit does NOT verify:
- Numeric dimensions, positions or camera coordinates.
- Physical 100% occlusion at any cut.
- Camera collision or clearance.
- Actual visual quality, focal lengths, frame depth, lighting or render performance.
- Blender or external solver availability.
- Artwork publication/display rights or crop permission.

Those checks require later authorized work and must not be reported as passed.

## 5. Current gate

- Gate P: `PENDING_OWNER_REVIEW`
- Gate A: `NOT_STARTED`
- Whitebox: NOT CREATED
- .blend scene: NOT CREATED
- Camera animation: NOT CREATED

No whitebox generation is permitted until the owner explicitly approves the complete STB-v0.5 architecture package and its nine-group reduced geometry scope.
