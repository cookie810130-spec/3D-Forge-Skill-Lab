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
7. `planning/OCCLUSION_TRANSITION_SPEC.json`
8. `planning/CAMERA_CONCEPT.json`
9. `planning/SHOT_MANIFEST.json`、`TRANSITION_PLAN.json`、`WHITEBOX_SCOPE.json`

目前設計基準：`STB-v0.4`。空間結構為入口、中央大廳、三間主題展室及局部可見動線；採電影式隱藏轉場，避免建造不入鏡的長走廊。整合為一個白模場景。Gate P 尚未核准；禁止生成白模、正式場景或相機動畫。
