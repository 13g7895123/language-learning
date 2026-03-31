# 越南文發音教練 AI 技術規格書

## 文件目的
本文件定義一套「越南文發音練習 + AI 判斷 + 中文回饋」系統的完整技術規格，目標是讓學習者先聽標準越南文發音，再跟讀錄音，系統完成辨識、評分、錯誤定位與中文解釋，最後提供重練建議與個人化學習路徑。[cite:142][cite:176]

此系統的核心是把文字轉語音（TTS）、自動語音辨識（ASR）、音素/聲調分析與中文教學回饋整合成單一產品流程，而不是只做一般語音轉文字功能。[cite:141][cite:164]

## 產品範圍
產品第一階段聚焦越南文初學者與中級學習者，支援單字、短語、短句與固定情境對話四類練習內容，並以「是否容易被聽懂」與「是否接近標準聲調/聲母/韻母」作為主要評估方向。[cite:141][cite:176]

產品輸出包含四種結果：標準語音示範、ASR 辨識結果、發音評分結果、中文糾錯說明。中文回饋必須避免只顯示抽象分數，而要說明錯在哪裡、怎麼修正、建議再練哪一類音。[cite:141][cite:164]

## 使用者角色
| 角色 | 說明 |
|---|---|
| 學習者 | 進行越南文聽讀與跟讀練習，查看中文回饋與歷史弱點。 |
| 教學管理者 | 維護課程、詞庫、句庫、難度與示範音設定。 |
| 系統管理者 | 維護模型、服務配額、記錄、監控與權限。 |

## 核心使用流程
1. 學習者選擇一個單字、短語或句子。
2. 系統用 TTS 播放標準越南文，且可切換正常語速與慢速模式。[cite:171]
3. 學習者錄音後上傳音訊。
4. ASR 將音訊轉成越南文文字與時間對齊資料，必要時附帶詞級或字級時間戳記。[cite:176]
5. 評分模組比對目標文本與辨識結果，計算整句、詞級與錯誤類型分數。
6. 回饋模組把技術分析結果轉成中文說明，例如「`chào` 的聲調不夠下降」、「`tr` 聽起來比較像 `ch`」。
7. 系統保存本次練習紀錄，更新個人弱點模型與後續推薦練習內容。

## 功能需求
### 1. 練習內容管理
- 支援單字、短語、句子、情境對話四種內容層級。
- 每筆內容需包含：越南文原文、中文翻譯、拼寫提示、難度、主題、目標聲調、目標音素、示範音設定、是否公開。
- 系統需能標示越南文中需要重點訓練的項目，例如 6 聲調、`tr/ch`、`d/gi/r`、`ng/nh` 等常見錯誤組合。[cite:141]

### 2. TTS 示範播放
- 系統需提供越南文標準示範音播放。
- 至少提供 2 種播放模式：正常速度、慢速模式。
- 建議支援男聲與女聲切換。
- 若採 Azure Speech，越南文 `vi-VN` 已支援 `vi-VN-HoaiMyNeural` 與 `vi-VN-NamMinhNeural` 兩種神經語音，可作為第一版商用方案。[cite:171][cite:page:2]

### 3. 錄音與音訊處理
- 前端支援瀏覽器錄音，格式優先採 `wav` 或 `webm`。
- 上傳前需執行靜音裁切、音量正規化、基本雜訊抑制。
- 單次錄音長度建議限制在 15 秒內；長句可改分段練習。

### 4. ASR 辨識
- 系統需支援越南文語音辨識。
- 若採 OpenAI Audio API，支援 Vietnamese 語言的轉寫，且可輸出逐字或逐段時間資訊；音訊檔案大小上限為 25 MB。[cite:176][cite:page:2]
- 若採開源最佳化方案，PhoWhisper 是以 Whisper 為基礎、針對越南文 844 小時資料微調的模型，公開結果顯示在多個越南文 ASR 基準上達到 SOTA 表現，適合自架或高控制需求場景。[cite:163][cite:164]

### 5. 發音評分
系統需輸出下列四類分數：
- 整句總分（0–100）
- 詞級分數
- 聲調分數
- 音素分數

評分不應只依賴文字是否辨識正確，而應同時考慮：
- 目標文本與辨識文本距離
- 聲調特徵偏差
- 關鍵音素混淆
- 音節流暢度與停頓位置

第一版可先採規則式與模型混合評分：
- 文字相似度：Levenshtein distance / token accuracy
- 詞級命中率：word match ratio
- 聲調規則：從詞典取得目標聲調，結合 pitch contour 估計偏差
- 關鍵音素混淆表：如 `tr↔ch`、`d↔gi↔r`

### 6. 中文回饋生成
- 回饋必須使用繁體中文。
- 中文回饋需分成三層：結論、錯誤位置、修正建議。
- 範例：
  - 結論：這次大致正確，但第二個字的聲調不自然。
  - 錯誤位置：`chào` 聽起來比較像平聲。
  - 修正建議：請把尾音往下帶，像中文「好」字收尾但更短。
- 回饋生成可使用 LLM，但應以前處理模組產出的結構化錯誤為主，避免讓模型直接自由猜測。

### 7. 歷史與個人化練習
- 保存每次練習的音訊、辨識結果、分數、錯誤標籤、回饋內容。
- 建立個人弱點分佈，例如聲調錯誤率、音素混淆排名、進步曲線。
- 系統依據歷史結果推薦下一輪練習內容，例如「你最近最常錯的是 `tr/ch`，建議先練 10 個對比詞」。

## 非功能需求
### 效能
- 單句 10 秒內錄音的整體分析時間目標：3 秒內返回首版結果。
- TTS 生成快取命中時，播放等待時間需小於 500 ms。
- ASR 與回饋生成服務需可水平擴充。

### 可用性
- 系統全年可用率目標為 99.5%。
- 若 ASR 或 LLM 暫時失敗，需回退為「僅文字比對 + 基本規則回饋」模式。

### 安全與隱私
- 音訊與成績資料屬個人學習資料，需做權限控管與審計記錄。
- 儲存音訊檔時應支援到期刪除策略。
- 若提供未成年學習者版本，應可關閉音訊長期留存。

## 系統架構
### 邏輯架構
系統可拆成 8 個服務：
1. Web / App 前端
2. API Gateway
3. 課程與詞庫服務
4. TTS 服務
5. ASR 服務
6. 評分與錯誤分析服務
7. 中文回饋生成服務
8. 練習紀錄與推薦服務

### 建議部署模式
| 模組 | MVP 建議 | 進階版建議 |
|---|---|---|
| TTS | Azure Speech / 第三方雲端 TTS | 自架越南文 TTS 或混合雲快取 |
| ASR | OpenAI Audio API Whisper 系列 | PhoWhisper 自架推論服務 |
| 評分 | Python 規則 + 音高分析 | 專屬 pronunciation scoring model |
| 中文回饋 | LLM API | 自建提示模板 + 小模型微調 |
| 儲存 | PostgreSQL + S3 相容物件儲存 | PostgreSQL + Redis + 物件儲存 + 向量庫 |

Azure Speech 明確支援越南文 `vi-VN` 的語音轉文字與文字轉語音；OpenAI 的 speech-to-text 文件也列出 Vietnamese 為支援語言，因此雲端混合架構在第一版可行性高。[cite:page:2][cite:176]

## 服務介面規格
### 1. 取得練習題目
`GET /api/v1/exercises/{id}`

回應：
```json
{
  "id": "ex_1001",
  "type": "phrase",
  "text_vi": "xin chào",
  "text_zh": "你好",
  "difficulty": 1,
  "focus_tags": ["tone", "initial_consonant"],
  "tts_voice": "vi-VN-HoaiMyNeural"
}
```

### 2. 產生示範語音
`POST /api/v1/tts/generate`

請求：
```json
{
  "text": "xin chào",
  "locale": "vi-VN",
  "voice": "vi-VN-HoaiMyNeural",
  "speed": 1.0
}
```

回應：
```json
{
  "audio_url": "https://cdn.example.com/tts/ex_1001_normal.mp3",
  "duration_ms": 920,
  "cached": true
}
```

### 3. 上傳錄音並分析
`POST /api/v1/pronunciation/analyze`

表單欄位：
- `exercise_id`
- `audio_file`
- `user_id`
- `attempt_no`

回應：
```json
{
  "attempt_id": "att_98765",
  "recognized_text": "xin chao",
  "target_text": "xin chào",
  "overall_score": 82,
  "word_scores": [
    {"word": "xin", "score": 92},
    {"word": "chào", "score": 71}
  ],
  "issues": [
    {
      "type": "tone_error",
      "word": "chào",
      "severity": "medium",
      "message_zh": "第二個字的聲調不夠下降。"
    }
  ],
  "feedback_zh": "整體接近正確，但 chào 的聲調較平，建議把尾音往下收。",
  "next_action": "replay_slow_tts"
}
```

## 模型與演算法設計
### TTS 層
第一版以雲端 TTS 為主，優先要求：
- 可穩定輸出越南文
- 可調整語速
- 可指定 voice
- 可大量快取重用

Azure Speech 已提供越南文神經語音，可直接作為標準示範音來源。[cite:171][cite:page:2]

### ASR 層
ASR 有兩條推薦路線：
- 雲端路線：OpenAI Audio API，適合快速開發與低維運成本，支援多種格式與逐字時間資訊。[cite:176]
- 自架路線：PhoWhisper，針對越南文微調，適合需要更高可控性、客製詞庫與成本優化的版本。[cite:163][cite:164]

### 發音分析層
發音分析不建議只用 ASR 文字結果做是否正確判定，因為這會漏掉「辨識正確但口音/聲調仍不自然」的情況。較合理做法是組合以下訊號：
- ASR 轉寫一致性
- 詞級時間對齊
- 音高曲線與目標聲調模板距離
- 關鍵聲母/韻母混淆規則
- 語速、停頓與重讀位置

### 中文回饋層
回饋生成採「結構化錯誤 + 中文模板 + LLM 潤飾」三段式：
1. 分析服務輸出結構化錯誤 JSON。
2. 規則模板先生成保底回饋。
3. LLM 依 CEFR 等級、使用者母語與歷史錯誤做自然化說明。

此設計可降低 LLM 幻覺與評語不一致問題，也方便之後做 A/B test。

## 資料模型
### users
- `id`
- `name`
- `email`
- `native_language`
- `target_language`
- `created_at`

### exercises
- `id`
- `type`
- `text_vi`
- `text_zh`
- `difficulty`
- `topic`
- `focus_tags`
- `voice_default`
- `created_at`

### attempts
- `id`
- `user_id`
- `exercise_id`
- `audio_url`
- `recognized_text`
- `overall_score`
- `feedback_zh`
- `created_at`

### attempt_issues
- `id`
- `attempt_id`
- `issue_type`
- `token`
- `expected`
- `actual`
- `severity`
- `message_zh`

### user_skill_profile
- `user_id`
- `tone_accuracy`
- `phoneme_accuracy`
- `fluency_score`
- `updated_at`

## 前端規格
### 練習畫面
需包含：
- 越南文原文
- 中文翻譯
- 播放標準音按鈕
- 慢速播放按鈕
- 開始錄音 / 停止錄音按鈕
- 分析中狀態
- 分數卡片
- 中文回饋區
- 錯誤高亮區
- 再聽一次 / 再錄一次按鈕

### 體驗要求
- 錄音按鈕必須清楚顯示目前狀態。
- 結果回饋頁必須先顯示一句總結，再顯示細節，避免資訊太雜。
- 手機版需單手可操作，優先支援 PWA 或行動網頁。

## 評分規則範例
| 錯誤類型 | 判斷方法 | 中文回饋樣板 |
|---|---|---|
| tone_error | 目標聲調與 pitch contour 偏差過大 | 聲調不對，尾音方向要再往下。 |
| consonant_confusion | 關鍵聲母混淆，如 `tr/ch` | 這個音比較像 ch，請把舌位再往後一點。 |
| vowel_error | 韻母與目標音差異過大 | 母音口型不夠明顯，請把嘴型再張開一點。 |
| fluency_pause | 詞中間停頓異常 | 這句中間停太久，建議一口氣念完前兩個字。 |

## 監控與營運
- API 成功率
- TTS 生成延遲
- ASR 平均處理時間
- LLM 回饋生成延遲
- 練習完成率
- 平均重錄次數
- 常見錯誤排行榜
- 每日每模型成本

## 驗收指標
### 技術驗收
- TTS 能穩定產出越南文示範音。
- ASR 能正確處理越南文輸入音訊並回傳轉寫結果。[cite:176][cite:164]
- 中文回饋可讀、具體、可操作。
- 系統可保存與查詢歷史練習紀錄。

### 產品驗收
- 學習者可在 3 分鐘內完成首次練習。
- 至少 80% 測試者能理解中文糾錯內容。
- 至少 70% 測試者認為慢速示範音有幫助。

## 開發階段建議
### Phase 1：MVP
- 固定題庫
- 單字與短句
- 雲端 TTS
- 雲端 ASR
- 規則式評分
- 模板化中文回饋

### Phase 2：Beta
- 歷史紀錄
- 個人弱點統計
- LLM 中文回饋優化
- 教學後台
- A/B test 不同回饋文案

### Phase 3：正式版
- PhoWhisper 自架或混合推論
- 更精細的聲調分析
- 對話式口說練習
- 個人化推薦課程
- 多語種擴充

## 技術選型建議
| 類別 | 推薦 |
|---|---|
| 前端 | Next.js / Vue 3 + Web Audio API |
| 後端 API | Go / Python FastAPI |
| 非同步任務 | Celery / Dramatiq / Go workers |
| 資料庫 | PostgreSQL |
| 快取 | Redis |
| 物件儲存 | S3 相容儲存 |
| TTS | Azure Speech（越南文） |
| ASR | OpenAI Audio API 或 PhoWhisper |
| 分析 | Python + librosa / torchaudio |
| LLM 中文回饋 | GPT/Grok/Gemini 類 API |
| 監控 | Prometheus + Grafana + OpenTelemetry |

## 風險與對策
| 風險 | 說明 | 對策 |
|---|---|---|
| 單靠 ASR 造成誤判 | 文字辨識對了不代表發音自然 | 加入聲調與音高分析、多訊號評分 |
| 越南文地區口音差異 | 北中南發音差異可能影響評分 | 先定義教學標準口音，之後再做口音容忍設定 |
| LLM 回饋不一致 | 可能出現模糊或過度自由的教學文字 | 先用結構化錯誤 + 模板，再讓 LLM 潤飾 |
| 成本上升 | ASR、TTS、LLM 都按量計費 | 快取 TTS、限制音檔長度、熱門題庫預生成 |

## 結論
本系統最適合的第一版落地方式，是採用「雲端 TTS + 雲端或 Whisper 系 ASR + 規則式分析 + 中文 LLM 回饋」的混合架構，先把使用流程與回饋品質做穩，再逐步把越南文辨識與聲調分析能力內建化。[cite:171][cite:176][cite:164]

若目標是快速驗證市場，優先建議使用 Azure 的越南文 TTS 與 OpenAI/Whisper 類 ASR；若目標是更細緻的越南文口說教學與成本控制，後續可轉向 PhoWhisper 自架與專用 pronunciation scoring pipeline。[cite:171][cite:163][cite:164]
