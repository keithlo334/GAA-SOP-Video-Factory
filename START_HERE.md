# Agent 快速開始 V1.3
無需舊對話。先讀 AGENTS.md、CURRENT.md、MASTER_PROMPT_V1.1.md、CHARACTER_BIBLE_V1.2.md、VISUAL_BIBLE.md、TOPIC_ENGINE.md、characters/character-registry.json、characters/MOTION_LIBRARY.md、SOP/OFFICE_STORIES.md、SOP/STORY_SAFETY.md、MUSE_HANDOFF.md及相應Skill。
ChatGPT：自行選未用純虛構或已核實脫敏題材，預設L2六鏡48秒，固定角色，廣東話對白、繁中SRT、逐鏡圖、動作提示詞、實際可用時動態片段、時間軸及前期QA。用完整參考ZIP（使用者提供）；Repo六張肖像預覽供識別，不冒充高清。
Muse：按已核准圖與動作執行動畫，再做後期；不重創。FLOW_INPUT交接不要求前期clips；CLIPS_READY交接要求真實clips。缺圖或不符閘門不開工。
執行 node scripts/validate-story.mjs --self-test 及 node scripts/validate-story.mjs examples/synthetic-story.json（結構檢查，不代表影片PASS）。新交接包用 templates/muse-handoff.json。正式發布須人工批准。

## V1.3.0 — Drive 方案 B（由第二集起）
先讀 MUSE_HANDOFF.md、grill.me.md 及狀態模板。此節和V1.3交接SOP優先於舊版動態執行與交接規則；原創作、安全與角色規則不變。ChatGPT負責選題、劇本、分鏡、獨立圖、動作設計、字幕、時間軸、前期QA。Muse按已核准圖片及動作執行動畫（如有授權工具），再做後期，不重創內容。FLOW_INPUT模式有N張合格獨立圖及N組動作指令即可交接，不要求前期已有clips；CLIPS_READY模式則需要實際N段已驗收clips。缺圖、缺件、未驗證manifest或缺READY不可開工。免費工序可自主；扣點、未知費用、付費重試、權限、披露、聲線及發布須事先批准。未批准不得視為同意。按episode_id/revision/manifest SHA-256去重；ChatGPT與Muse各寫自己的狀態，已READY版本凍結、修正另建版本。Drive資料夾位置由受控設定提供，不在Repo記錄私人網址。Muse定期監察需由自身環境設定與實測，不宣稱已啟用。先自主解決可逆問題，記錄待問事項；最後每次只問最重要一條，附推薦答案及原因，硬閘門不得延後。
