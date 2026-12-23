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
