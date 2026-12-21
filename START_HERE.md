# Agent 快速開始 V1.2
無需舊對話。先讀 AGENTS.md、CURRENT.md、MASTER_PROMPT_V1.1.md、CHARACTER_BIBLE_V1.2.md、VISUAL_BIBLE.md、TOPIC_ENGINE.md、characters/character-registry.json、characters/MOTION_LIBRARY.md、SOP/OFFICE_STORIES.md、SOP/STORY_SAFETY.md、MUSE_HANDOFF.md及相應Skill。
ChatGPT：自行選未用純虛構或已核實脫敏題材，預設L2六鏡48秒，固定角色，廣東話對白、繁中SRT、逐鏡圖、動作提示詞、實際可用時動態片段、時間軸及前期QA。用完整參考ZIP（使用者提供）；Repo六張肖像預覽供識別，不冒充高清。
Muse：從ChatGPT提供的核准實際素材及時間軸開始，只做剪接、轉場、字幕、配音、配樂、音效、合成及後期QA，不重新設計故事、分鏡、圖像及動作。缺件退回ChatGPT。沒有實際素材/工具就BLOCKED，不能報完成。
執行 node scripts/validate-story.mjs --self-test 及 node scripts/validate-story.mjs examples/synthetic-story.json（結構檢查，不代表影片PASS）。新交接包用 templates/muse-handoff.json。正式發布須人工批准。
