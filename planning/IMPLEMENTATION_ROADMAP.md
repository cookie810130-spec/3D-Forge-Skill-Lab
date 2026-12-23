# Implementation Roadmap — STB-v0.4

1. Owner reviews three-room layout, hidden transition details and reduced whitebox scope (current).
2. Revise STB-v0.4 documents if requested; keep exact decisions and status labels.
3. Owner explicitly approves this architecture package and whitebox scope (Gate P).
4. Only after authorization, run read-only workstation / Blender / solver preflight.
5. Build one integrated minimal whitebox in a disposable output directory: camera-visible entrance, lobby composition, visible portions of three rooms, 15 image planes and local occlusion proxies.
6. Do not create full hidden return corridors or unseen connectors. Add geometry only when a shot, transition, occlusion, lighting/reflection or QA depends on it.
7. Camera walkthrough: test pre-cut approach, 100% occlusion, post-cut matched movement and reveal for T02/T06/T10/T14.
8. Review all 15 full-frame artwork beats and selected details; separately report scripted checks and human review.
9. Gate A approval; freeze only the approved spatial baseline.
10. Final artwork layout, materials, lighting, camera refinement, rendering, encoding and delivery QA.
