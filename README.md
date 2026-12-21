# Office Video Factory

V1.2.0 — 試製框架（非正式部門制度）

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
