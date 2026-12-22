# Office Video Factory

V1.3.0 — 試製框架（非正式部門制度）

一個可重複使用的行政教育短片製作框架。此公開倉庫只保存原創製片規則、非敏感模板、獲批准虛構角色預覽與合成測試案例，不保存任何行政原文、內部網址、真實姓名、憑證、截圖或成品。

## 快速開始

1. 讓 Agent 先讀 AGENTS.md 及 CURRENT.md。
2. 在受控工作環境讀取已授權的現行 SOP，核對原始紀錄及適用範圍。
3. 呼叫 skills/sop-video-factory/SKILL.md；依 SOP/PRODUCTION.md 執行。
4. 在本機 private-work/ 內複製 templates/episode.json，填入脫敏內容。
5. 先審核六鏡頭及提示詞，再生成六張獨立圖片；檢查後才生成影片。
6. 使用受授權的影片工具或本機合成；驗收及人工批准前不得發布。

預設：6 鏡 × 8 秒 = 48 秒、16:9、1080p、繁體中文字幕、廣東話旁白、統一 3D 教育動畫風格。可依需求修改，但須記錄理由與實際時長。

第三方 Skill 只作可選依賴，見 docs/SKILL_REGISTRY.md。未安裝、未授權、未實測的能力不得宣稱可用。Google Flow 採人工匯入及輸出；不假設存在可用 API。

此框架不是行政 SOP 知識庫，也不會自動同步或改寫任何上游資料。

## Office Stories
新增原創半寫實職場故事引擎，讀 START_HERE.md。無需舊對話即可設計純虛構故事、三級分鏡、對白及提示詞。正式製作須另提供批准的乾淨角色參考、聲線及授權工具；行政內容須有受控來源。此倉庫不是影片生成服務。

## V1.2 ChatGPT × Muse
六位角色造型及動作方向已批准，見 [Character Bible](CHARACTER_BIBLE_V1.2.md) 和 [Character Library](characters/README.md)。ChatGPT完成故事、分鏡、逐鏡圖、人物動作及前期QA；Muse只依交接包完成後期。實際動畫工具與Muse連接須核對。正式生成使用另行提供的完整角色參考包；repo保存六張經核對低解像度預覽。[交接規範](MUSE_HANDOFF.md)。

## V1.3.0 — Drive 方案 B（由第二集起）
先讀 MUSE_HANDOFF.md、grill.me.md 及狀態模板。此節和V1.3交接SOP優先於舊版動態執行與交接規則；原創作、安全與角色規則不變。ChatGPT負責選題、劇本、分鏡、獨立圖、動作設計、字幕、時間軸、前期QA。Muse按已核准圖片及動作執行動畫（如有授權工具），再做後期，不重創內容。FLOW_INPUT模式有N張合格獨立圖及N組動作指令即可交接，不要求前期已有clips；CLIPS_READY模式則需要實際N段已驗收clips。缺圖、缺件、未驗證manifest或缺READY不可開工。免費工序可自主；扣點、未知費用、付費重試、權限、披露、聲線及發布須事先批准。未批准不得視為同意。按episode_id/revision/manifest SHA-256去重；ChatGPT與Muse各寫自己的狀態，已READY版本凍結、修正另建版本。Drive資料夾位置由受控設定提供，不在Repo記錄私人網址。Muse定期監察需由自身環境設定與實測，不宣稱已啟用。先自主解決可逆問題，記錄待問事項；最後每次只問最重要一條，附推薦答案及原因，硬閘門不得延後。
