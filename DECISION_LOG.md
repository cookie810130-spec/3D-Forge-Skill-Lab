# Decision Log

## D-001 — Project purpose
- Date: 2026-12-23
- Decision: Cinematic modern museum video for 15 supplied oil paintings.
- Source: Owner request.
- Status: CONFIRMED.

## D-002 — Skill baseline
- Date: 2026-12-23
- Decision: Strictly follow 3D Forge Director Skill v0.4.0 and its Gate P process.
- Source: Owner request + uploaded Skill.
- Status: CONFIRMED.

## D-003 — Visual concept
- Date: 2026-12-23
- Decision: Propose contemporary minimalist museum with differentiated gallery zones.
- Source: AI design proposal.
- Status: PROPOSED.

## D-004 — No whitebox before Gate P
- Date: 2026-12-23
- Decision: No whitebox, .blend scene or camera animation before explicit approval.
- Source: Skill v0.4.0.
- Status: CONFIRMED process rule.

## D-005 — Exactly three exhibition rooms
- Date: 2026-12-23
- Decision: Organize the 15 paintings into exactly three themed exhibition rooms; entrance and central lobby are public spaces and do not count as exhibition rooms.
- Source: Owner explicit instruction.
- Status: CONFIRMED.

## D-006 — Proposed artwork grouping
- Date: 2026-12-23
- Decision: Room A 人物與生命 (4); Room B 風景與海岸 (5); Room C 海洋生態與浪潮 (6).
- Source: AI curation proposal based on supplied artwork previews.
- Status: PROPOSED; owner review pending.

## D-007 — One integrated museum scene
- Date: 2026-12-23
- Decision: One integrated whitebox scene with entrance, lobby, three rooms, circulation connectors and artwork image planes.
- Source: Architecture proposal.
- Status: PROPOSED; Gate P pending.

## D-008 — Central lobby circulation
- Date: 2026-12-23
- Decision: The three exhibition rooms branch from the central lobby; camera route returns through the lobby between exhibition chapters.
- Source: Architecture proposal.
- Status: PROPOSED; owner review pending.


## D-009 — Hub-and-spoke circulation
- Date: 2026-12-23
- Decision: Route camera from entrance to central lobby, then Room A → lobby → Room B → lobby → Room C → lobby closing.
- Source: AI spatial movement proposal.
- Status: PROPOSED; owner review pending.

## D-010 — Physical room transition method
- Date: 2026-12-23
- Decision: Room-to-room changes show physical exit through a room threshold, travel back into the central lobby, reorient, and enter the next room. Hidden cuts only at natural occlusions with matched camera position, direction and speed.
- Source: AI camera/transition design proposal.
- Status: PROPOSED; owner review pending.

## D-011 — Artwork camera language
- Date: 2026-12-23
- Decision: Establish each painting full-frame, use near-front-facing push-ins and wall-parallel tracking; do not orbit flat image planes or cross the artwork plane.
- Source: Visual fidelity and camera-readability design rule.
- Status: PROPOSED; owner review pending.


## D-012 — Owner selected cinematic hidden transitions (B)
- Date: 2026-12-23
- Decision: Use cinematic occlusion hidden cuts at motivated doorframes, wall edges, columns or foreground walls.
- Source: Owner explicit selection and stated goal to substantially reduce unnecessary modeling.
- Status: CONFIRMED.

## D-013 — Reduce unseen spatial geometry
- Date: 2026-12-23
- Decision: Do not model full return corridors or unshown connecting areas where a motivated full-frame occlusion cut can move the camera to the next composition. Keep only visible surfaces on both sides, local occluders and lobby cues needed for orientation.
- Source: AI implementation of owner-selected transition style B.
- Status: PROPOSED; pending Gate P review.

## D-014 — Hidden-cut continuity rules
- Date: 2026-12-23
- Decision: Hide edits only at 100% frame occlusion; match screen direction, camera height, focal intent, motion speed and exposure. The post-cut reveal must provide coherent spatial orientation.
- Source: AI camera continuity specification.
- Status: PROPOSED; pending Gate P review.


## D-015 — Picture-frame side-edge transitions
- Date: 2026-12-23
- Decision: Add picture-frame edge wiping to the overall transition plan. The proposal uses a uniform ultra-thin external display-side frame on all 15 works; ART_01/ART_04 and ART_02/ART_15 are selected for T03/T07 physical side-edge wipes.
- Source: Owner explicit request to include picture-frame edges.
- Status: Requirement CONFIRMED; frame profile and exact geometry PROPOSED, Gate P pending.

## D-016 — Lobby column transition motif
- Date: 2026-12-23
- Decision: Add column-based transitions and reuse a central-lobby hero column as the recurring occlusion/reveal motif. The proposal includes two simple rectangular columns in the lobby only; COL_LOBBY_01 is the main transition column and COL_LOBBY_02 balances the lobby wide composition.
- Source: Owner explicit request to include columns.
- Status: Requirement CONFIRMED; count, form and placement PROPOSED, Gate P pending.

## D-017 — STB-v0.5 mixed transition rhythm
- Date: 2026-12-23
- Decision: Keep 14 transition slots but classify seven as strict 100% physical occlusion cuts, five as editorial artwork matches and two as visible camera moves.
- Source: Integrated camera/transition proposal.
- Status: PROPOSED; owner review pending.


## D-018 — Owner approved STB-v0.5 for public experimental whitebox preview
- Date: 2026-12-23
- Decision: Approve the complete STB-v0.5 Gate P scope for one disposable integrated whitebox and a 1280×720, 16:9, 24fps, H.264 MP4 preview with no audio. All 15 AI-generated paintings may appear in the preview MP4 and low-resolution preview inputs may reside in this public experimental repository.
- Source: Owner explicit instruction: 「核准,並且油畫自由運用,可以放入MP4中」 and clarification that the repository is public experimental and the paintings are AI-generated.
- Limits: This is project-preview authorization only. Original artwork files remain immutable; Gate A remains NOT_STARTED; coordinates and dimensions remain PROTOTYPE_ONLY; no production scene or main-branch merge is authorized.
- Status: APPROVED_FOR_PREVIEW_ONLY.
