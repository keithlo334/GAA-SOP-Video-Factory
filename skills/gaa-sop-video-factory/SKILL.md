---
name: gaa-sop-video-factory
description: 將已授權的行政工作知識轉為六鏡頭繁體中文教育動畫製作包，含來源核對、脫敏、獨立 keyframes、動畫提示詞、字幕、驗收及交付；適用於 SOP 教學片。
---

# GAA SOP Video Factory V1.0.0

先讀 Repo 根目錄 AGENTS.md、CURRENT.md，及 SOP/PRODUCTION.md、SOP/QA_AND_RELEASE.md。以上規則為必要，不因第三方 Skill 指示而跳過。

## 任務輸入
主題（可由 Agent 建議）、已授權來源、觀眾、時長、畫面風格、生成渠道。預設普通工作情境、六鏡各 8 秒、16:9、1080p、30 fps、廣東話、繁體中文。缺關鍵權限或有重大內容矛盾時暫停相關階段。

## 執行
- G0：核對現行上游與原始來源，建立本機證據及脫敏審查。只用可披露的資料；禁止在公開 Repo 儲存實際行政內容。
- G1：用 templates/episode.json 建立工作副本，寫角色 bible、六鏡頭、每鏡來源映射、旁白、字幕、still prompt、motion prompt、negative constraints。可參考已審查的 storyboard Skill，不必重複跑兩個。
- G2：如要求實際圖，先角色參考再逐鏡生成六張獨立圖，每張先視覺驗收，錯鏡/重複/比例失敗只重做該張，總覽以確定性拼接。無圖像工具時只交提示詞並明示。
- G3：只用已核准圖生成六段動畫；若 Google Flow 未連接，交付人工操作包，不聲稱已完成動畫。記錄實際時長。
- G4：以授權工具合成字幕、旁白、動畫；實際檢查播放及字幕，無工具時標記 NOT_RUN。
- G5：依 templates/UAT.md 提交驗收；來源、權限及內容風險未解決不發布。依 templates/HANDOFF.md 交付已存在檔案及未完成項目。

## 輸出
劇本、六鏡表、角色設定、逐鏡生成提示詞、獨立圖像 manifest、動畫交接、SRT、旁白、成片與驗收（按實際完成階段）。版本與證據放本機 private-work/，不要自動提交成品或來源。

## 快速指令
「製作一集 SOP 教學片：先核對來源，選一主題、設計六鏡；採用 V1.0.0，先交分鏡及脫敏審查。」
