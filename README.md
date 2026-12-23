# 3D Forge — Beyond the Canvas

> AI／開發者必須先讀取 `AI_READ_INSTRUCTIONS.md` 與 `PROJECT_CONTEXT.md`，不可只讀 README 就開始修改或生成。

本 Repository 是 15 幅顧客指定油畫的現代美術館電影式展示專案。

## 權威入口
1. `AI_READ_INSTRUCTIONS.md`
2. `PROJECT_CONTEXT.md`
3. `PROJECT_STATE.json`
4. `DECISION_LOG.md`
5. `planning/EXHIBITION_ROOM_MANIFEST.json`
6. `planning/SPATIAL_MOVEMENT_PLAN.json`
7. `planning/TRANSITION_LIBRARY.json`
8. `planning/OCCLUSION_TRANSITION_SPEC.json`
9. `planning/CAMERA_CONCEPT.json`
10. `planning/SHOT_MANIFEST.json`、`TRANSITION_PLAN.json`、`WHITEBOX_SCOPE.json`
11. `planning/GATE_P_REVIEW_CHECKLIST.md`、`planning/ARCHITECTURE_CONSISTENCY_AUDIT.md`

目前設計基準：`STB-v0.5`。一個整合場景、入口、中央大廳及三間主題展室。加入15幅作品共用的極細展示側框與中央大廳兩根柱體；14段轉場混合可見運鏡、實體遮擋與藝術內容匹配。七個實體隱藏剪接點必須達到100%畫面遮擋。

Gate P 已核准 STB-v0.5 的一次性整合白模與 720P 公開實驗預覽；所有 15 幅 AI 生成油畫可用於本專案 MP4。所有尺寸與座標仍為 PROTOTYPE_ONLY；Gate A 未開始，不代表正式場景核准。渲染僅在 feature branch，main 不變。
