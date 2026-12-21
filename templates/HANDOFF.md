# 製作交接（空白模板）

Episode ID / 版本 / 主題 / 受眾 / 學習目標：
上游 Workflow / SOP 快照 / 個別 SOP 版本：
來源查詢日期及 Notion 狀態：
正式核實狀態 / 適用範圍 / 披露審核：
角色 bible / 場景 bible / 道具 bible：

## 本機證據表（禁止提交 Repo）
| Claim ID | Shot ID | 來源及版本 | 來源性質 | 衝突/例外 | 核實結果 | 審核人 |
|---|---|---|---|---|---|---|

## 素材 manifest
| ID | 版本 | 檔案 | SHA-256 | 實際寬高/秒數 | 工具/生成模式 | Prompt 版本 | QA |
|---|---|---|---|---|---|---|---|

## Flow 交接
每鏡匯入已驗收圖片、貼該鏡動態 prompt、設定可用比例/時長、預覽並匯出。記錄工具的實際限制與失敗原因。六鏡完成後再合成。
字幕使用 SRT UTF-8；以實際 clip 時間表校準。
交付清單：劇本、bible、episode.json、六張 keyframes、總覽、六段 clips、SRT、旁白、MP4、QA、變更紀錄。不存在的檔案填 NOT_RUN 或 BLOCKED，不填虛構路徑。
