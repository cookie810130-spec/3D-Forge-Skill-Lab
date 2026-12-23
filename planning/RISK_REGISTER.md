# Risk Register

| Risk | Impact | Mitigation | Status |
|---|---|---|---|
| Artwork rights unclear | Public exhibition may be unauthorized | Obtain rights confirmation | OPEN |
| Detail crop exceeds raster resolution | Pixelation / loss of brush detail | Check source pixels and cap enlargement | OPEN |
| Portrait/landscape mix | Uneven display rhythm | Preserve native aspect ratio and adjust layout | OPEN |
| Runtime/output specs unknown | Cannot lock timing/render settings | Confirm before final camera timing | OPEN |
| Blender/solver not verified | Execution may be blocked | Authorized read-only preflight and isolated smoke tests | OPEN |
| Source ZIP not committed | Future sessions may lack source bytes | Decide Git LFS or durable asset store | OPEN |
| Hidden-cut mismatch | Visible jump, motion reversal or exposure flash | Cut at 100% occlusion; match direction, speed, camera height, focal intent and exposure | OPEN |
| Lobby orientation unclear after cut | Viewer may feel teleported or lose museum geography | Reveal a recognizable lobby cue after T06/T10; keep lobby visible in opening/closing | OPEN |
| Under-modeled visible doorway | Cut occluder may not cover full frame or camera may clip | Include both near-side and post-cut occluder surfaces; inspect frame edges in walkthrough | OPEN |
| Whitebox scope expands unnecessarily | Wasted modeling/render budget | Every geometry item must cite a shot, transition or QA need | OPEN |
| Picture-frame side edge fails 100% occlusion | Visible cut or camera collision | Give the frame a shallow side-return; test T03/T07 after Gate P; fallback to visible wall-parallel tracking | OPEN |
| Frame profile distracts from original paintings | Visual style inconsistency | Use one ultra-thin low-reflection profile outside the image plane; never cover source content | OPEN |
| Lobby column blocks portal or camera route | Spatial confusion / collision | Put columns only in lobby; test line of sight and camera clearance; COL_LOBBY_02 is optional if not needed | OPEN |
| Repeated column reveal feels repetitive | Reduced visual variety | Vary pre-cut occluder and camera direction while reusing COL_LOBBY_01; alternate with frame-edge and editorial matches | OPEN |
| Room B wall-corner cut cannot fully occlude | Failed strict transition | Verify real wall return; if coverage is under 100%, replace T09 with visible local tracking | OPEN |

| Preview derivative quality | Painting thumbnails may be soft in the camera preview | Use a verified quality-40 atlas derivative rather than the initial low-quality draft; final production source textures remain separate | CONTROLLED_FOR_PREVIEW |
| Gate scope expansion | Prototype may be mistaken for a production-approved design | Keep Gate A NOT_STARTED and all coordinates PROTOTYPE_ONLY in every report | CONTROLLED |
