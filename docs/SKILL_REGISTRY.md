# 可選第三方 Skills 登記 V1.0.0

2026-12-21 已透過 GitHub 查閱以下原始說明。此登記不是安裝或安全批准，未進行程式碼/依賴審計、授權核實及實機測試。

| Repo | 已核對入口 | 使用階段 | 狀態 |
|---|---|---|---|
| https://github.com/TateZhouSiu/create-storyboard-skill | README.md；skills/create-storyboard/SKILL.md（README 所示路徑） | G1 連續性、shot cards、交接矩陣；其影片提示詞面向 SceneDance/Seedance，Flow 需改寫 | REVIEW_REQUIRED |
| https://github.com/stevenke1981/storyboard-generator-skill | SKILL.md | G1/G2 角色 bible、單鏡圖與動態 prompt、contact sheet、manifest | REVIEW_REQUIRED |
| https://github.com/remotion-dev/skills | README.md | G4 合成、字幕、render 指導 | REVIEW_REQUIRED |

採用原創 Factory Skill 統籌，不把兩個 storyboard skills 強制串接重複生成；選一個為主，其餘作參考。可完全以原創流程手工完成。

## 安裝閘門
1. 取得使用者對安裝與權限的確認。
2. 在隔離環境讀取指定 commit、LICENSE、SKILL.md、腳本及依賴；記錄 commit SHA、授權、外部網路、憑證及寫入權限。
3. 禁止把內部資料放入安裝命令、測試或外部工具。不得執行來歷不明的遠端腳本。
4. 以完全合成案例 smoke test，記錄結果。只有通過的版本可標 ENABLED。
5. Remotion README 提供 npx skills add remotion-dev/skills；僅作上游命令參考，未經審查不要執行。安裝及工具使用需另核對實際版本與授權條件。

Google Flow 不是本 Repo 已安裝 Skill；僅作經批准的人工影片生成渠道。沒有已驗證的直接 API、瀏覽器控制或自動下載能力。
