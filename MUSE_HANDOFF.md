# ChatGPT → Muse 交接規範 V1.2.0
## 工序所有權
ChatGPT：選題/知識核對、劇情/劇本/對白、角色及場景連戲、三級分鏡、獨立分鏡圖、人物表情及動作、鏡頭運動設計、可用且獲准時生成實際動態片段、時間軸/SRT/配音文稿、前期QA與修正。未具備動態生成能力時標 BLOCKED，不把提示詞當實際影片，不把創作責任轉交Muse。
Muse：只負責後期——依核准圖片/片段及時間軸剪接、轉場、字幕、合法配音及配樂、音效、混音、色彩與輸出；可依核准動作做後期技術性運鏡，不擅自改故事、人物、圖像、表演或新增情節。缺鏡、角色漂移、動態不足等退回ChatGPT。未連接Muse或沒有工具能力時只提供交接包，不聲稱完成。
## 交接包（本地受控）
episode.json；script.md；storyboard.md；角色ID與版本；逐鏡 keyframes/SHxxx.png；如要求動態，clips/SHxxx.mp4；動作與運鏡指示 motion/SHxxx.md；dialogue.md；subtitles.srt；edit-timeline.json；manifest.json（路徑、SHA256、尺寸、時長、工具、角色ID、核對狀態）；前期QA.md；交接說明與禁止修改項。只列實際存在檔案。未經披露批准不傳外部工具。
- READY_FOR_MUSE：前期實際N張獨立圖、逐鏡動作、對白/字幕/時間軸、manifest及QA齊備；若要求動態，實際N段片均核對；沒有實際片段不能以動畫成品模式交接。
- READY_FOR_MUSE_STILL_ONLY：只在使用者接受靜態後期模式時用，標明非角色動態渲染。
- BLOCKED：缺圖、缺實際動態、來源/權限或未解決重大缺陷。
Muse 回傳 render.mp4、實際字幕/時間軸、音樂/配音授權、媒體規格、完整播放驗收與缺陷報告。預設16:9、1920x1080、30fps、H.264/AAC；三級目標時長（片頭尾計入）；9:16另構圖。人工批准前不發布。
