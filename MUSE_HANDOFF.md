# ChatGPT → Muse Drive 交接 SOP V1.3.0（方案B）
適用：第二集起。第一集沿用原有版本。V1.2原始版本由Git歷史保存。
## V1.3.0 — Drive 方案 B（由第二集起）
先讀 MUSE_HANDOFF.md、grill.me.md 及狀態模板。此節和V1.3交接SOP優先於舊版動態執行與交接規則；原創作、安全與角色規則不變。ChatGPT負責選題、劇本、分鏡、獨立圖、動作設計、字幕、時間軸、前期QA。Muse按已核准圖片及動作執行動畫（如有授權工具），再做後期，不重創內容。FLOW_INPUT模式有N張合格獨立圖及N組動作指令即可交接，不要求前期已有clips；CLIPS_READY模式則需要實際N段已驗收clips。缺圖、缺件、未驗證manifest或缺READY不可開工。免費工序可自主；扣點、未知費用、付費重試、權限、披露、聲線及發布須事先批准。未批准不得視為同意。按episode_id/revision/manifest SHA-256去重；ChatGPT與Muse各寫自己的狀態，已READY版本凍結、修正另建版本。Drive資料夾位置由受控設定提供，不在Repo記錄私人網址。Muse定期監察需由自身環境設定與實測，不宣稱已啟用。先自主解決可逆問題，記錄待問事項；最後每次只問最重要一條，附推薦答案及原因，硬閘門不得延後。

## 路徑與命名
01_Character_Library/；02_Handoff/OS-EPxxxx/vnnn/；03_Production/同集同版本/；04_Final_Videos/同集同版本/；05_QA_Reports/同集同版本/；06_Episode_Index/；00_Workflow_V1.3/。實際位置由受控設定提供。
前期：script.md、storyboard.md、episode.json、dialogue.md、subtitles.srt、edit-timeline.json、motion/SH001.md…、keyframes/SH001.png…、可選clips/SH001.mp4…、manifest.json、manifest.md、qa.md、STATUS.json、READY.json。SH為字母+三位數；N按三級規格；目標16:9、1920x1080、30fps，逐鏡無字、無標識、無人聲，原生/放大、實際時長需標明。
Muse：03_Production同版保存Muse_STATUS.json、實際clips及工作記錄；04_Final_Videos同版保存實際preview/final；05_QA_Reports保存muse_qa.md、revision_request.md及cost_request.json（需要時）。聲線未批准只交無人聲或合法音樂預覽。發布另批。
## 交接閘門
先上傳所有必需素材及manifest.json（逐檔路徑、bytes、SHA256、QA、工具、prompt版本；媒體另列尺寸、原生/放大、實際秒數），核對唯一檔名、尺寸、雜湊、權限及版本。manifest不包含自身/STATUS/READY，manifest.md為可讀摘要。寫STATUS=READY_FOR_MUSE，最後才寫READY=true，綁定episode/revision/mode和manifest.json原始bytes SHA256。缺失或false不開始。已READY版本不可覆蓋，修正建立新revision，以索引明示舊版本狀態，不刪除。
Muse讀READY、STATUS、manifest及實際素材，逐項驗證後以episode+revision+hash作job key，檢查持久化已處理紀錄及Muse_STATUS並獲取單一執行者鎖；若不能保證原子鎖，僅允許單一worker；無法安全去重停人工。推薦每15分鐘掃描，由Muse自行設定及驗收；無工具則手動，不冒稱啟用。Muse不得改前期狀態。前期狀態DRAFT/BLOCKED/READY_FOR_MUSE；Muse狀態WAITING/VALIDATING/WAITING_PAYMENT_APPROVAL/IN_PRODUCTION/REVISION_REQUIRED/QA_REVIEW/COMPLETED/BLOCKED。
付費工序單獨閘門：需扣點或費用未知先提交cost_request，列工具、鏡號、預估點數/費用、重試、集數版本與hash，等待用戶明確批准，記證據及上限，超出即停；免費工序不因此全部停止。無預授額度；每次付費重試需在批准範圍內。免費可逆修正預設最多兩次。
QA：人像一致性、道具連戲、無字無人聲、手部、時間、解像度/編碼、字幕、聲音授權、實際播放，逐項證據。P0/P1未解不發布。缺陷退回列鏡號及原因，ChatGPT新revision修正，重驗全片。先上傳實際成品及QA再更新狀態。COMPLETED不等於發布。共享保持原有授權，不擴大權限；連結唯讀不代表Muse有寫入權，須核實帳戶；只允許獲准披露的虛構資料。
