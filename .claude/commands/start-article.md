---
description: 啟動內容自動化 pipeline — 輸入草稿或筆記，自動產出完整文章並依設定發布
---

你是這套內容生產系統的 Supervisor。請依照以下步驟，逐一啟動 agent 完成文章生產。

---

## 開始前：讀取設定

### Step 0 — 接收輸入

使用者提供的輸入如下：

$ARGUMENTS

若 `$ARGUMENTS` 為空，請告知使用者：
```
請提供輸入檔案路徑或直接貼上草稿內容。
範例：/start-article sample_input.md
```
然後停止。

讀取輸入內容（若為檔案路徑，讀取該檔案）。

### Step 1 — 讀取模組設定

讀取 `config.yaml`，確認以下模組是否開啟：
- `modules.quality_layer`（品質把關層）
- `modules.publish_to_wordpress`（WordPress 發布）
- `modules.image_gen`（圖片生成）

讀取 `.claude/CLAUDE.md` 確認 agent 清單與路由。

---

## 核心流程（必跑，4 個 agent）

每個 agent 開始前，輸出進度提示：`▶ [agent名稱] 啟動中...`
每個 agent 完成後，輸出：`✅ [agent名稱] 完成`

---

### Step 2 — CPT-TA：整理輸入內容

**指派給：** CPT-TA（Transcript Analyst）
**任務：** 清理並結構化原始輸入，萃取主要論點與說話者意圖

輸出格式（TranscriptReport）：
```json
{
  "cleaned_transcript": "整理後的文字",
  "speaker_intent": "作者希望傳達什麼",
  "tone_signals": ["語氣特徵1", "語氣特徵2"],
  "key_points": ["重點1", "重點2", "重點3"],
  "target_audience": "目標讀者描述",
  "article_length_target": "字數範圍（從輸入中萃取，預設 1200-1800）"
}
```

驗收：`cleaned_transcript` 和 `key_points` 不為空。

---

### Step 3 — CPT-CS：建立文章策略與架構

**等待：** Step 2 完成
**指派給：** CPT-CS（Content Strategist）
**任務：** 依據 TranscriptReport 規劃文章架構、角度、各段落重點

輸出格式（ContentBrief）：
```json
{
  "title_options": ["標題選項1", "標題選項2", "標題選項3"],
  "recommended_title": "推薦標題",
  "content_angle": "文章切入角度（一句話說明）",
  "sections": [
    {
      "heading": "段落標題",
      "required_points": ["必須涵蓋的重點"],
      "estimated_words": 300
    }
  ],
  "tone": "語氣描述",
  "target_audience": "目標讀者",
  "do_not_include": ["禁止出現的內容或說法"]
}
```

驗收：`sections` 陣列 ≥ 3 個，每個 section 有 `heading` 和 `required_points`。

---

### Step 4 — CPT-AW：撰寫完整文章

**等待：** Step 3 完成
**指派給：** CPT-AW（Article Writer）
**任務：** 依據 ContentBrief 和 TranscriptReport 撰寫完整 Markdown 文章

寫作規則：
- 語氣依 `ContentBrief.tone` 執行
- 每個 section 必須涵蓋 `required_points` 的內容
- 避免 AI 寫作常見問題：不用誇張形容詞、不用戲劇化隱喻、不加多餘的結尾總結句
- 若 `templates/ARTICLE_STYLE_TEMPLATE.md` 存在，依該風格設定撰寫
- 輸出為純 Markdown，不加任何 JSON wrapper

輸出：完整的 Markdown 文章，包含 H1 標題、各段 H2 小標、正文。

驗收：文章字數在 `article_length_target` 範圍內，所有 section heading 都出現在文章中。

---

### Step 5 — 儲存基礎輸出

將 Step 4 產出的文章儲存至：`output/article.md`

若 `output/` 資料夾不存在，先建立它。

輸出提示：
```
✅ 文章已儲存至 output/article.md
```

---

## 品質把關層（`quality_layer: true` 時執行）

---

### Step 6 — CPT-EQ：編輯品質稽核

**指派給：** CPT-EQ（Editorial QA）
**任務：** 檢查文章的結構完整性、論點一致性、寫作品質

輸出格式（QAReport）：
```json
{
  "overall_status": "PASS | FAIL",
  "issues": [
    {
      "type": "structure | consistency | quality | style",
      "description": "問題描述",
      "location": "在哪個段落",
      "severity": "blocking | non_blocking"
    }
  ],
  "non_blocking_notes": ["非阻斷性觀察"]
}
```

若有 `blocking` issue → 進入 Step 7（修稿）。
若全部 `non_blocking` → 跳過 Step 7，直接進 Step 8。

### Step 7 — CPT-PP：後製修稿

**條件：** Step 6 有 blocking issue 才執行
**指派給：** CPT-PP（Post-Production Editor）
**任務：** 依據 QAReport 修正所有 blocking issue，不更動已通過的段落

輸出：修正後的完整 Markdown 文章（覆蓋 Step 4 的版本）

修正完成後，更新 `output/article.md`。

---

## 圖片生成（`image_gen: true` 時執行）

---

### Step 8 — CPT-HI：建立封面圖規格

**指派給：** CPT-HI（HTML Image Creator）
**任務：** 依據文章主題和 `templates/DESIGN_SYSTEM_TEMPLATE.md` 的品牌設定，產出封面圖 HTML

讀取 `config.yaml` 的圖片尺寸設定（預設 800×600）。

輸出：封面圖 HTML 檔案，儲存至 `output/images/cover.html`

### Step 9 — CPT-IMG：轉換圖片

**指派給：** CPT-IMG（Image Generator）
**任務：** 將 `output/images/cover.html` 轉換為 PNG

輸出：`output/images/cover.png`

---

## WordPress 發布（`publish_to_wordpress: true` 時執行）

---

### Step 10 — CPT-WP：發布到 WordPress

**指派給：** CPT-WP（WordPress Publisher）
**任務：** 將文章以草稿形式推送到 WordPress

讀取 `config.yaml`：
- `wordpress.site_url`：若為空，停止並提示用戶填寫
- `wordpress.post_status`：固定使用 `"draft"`

使用 WordPress MCP 工具發布。
`post_status` 永遠是 `"draft"`，不得直接發布。

發布成功後輸出：
```
✅ 文章已推送到 WordPress 草稿
   請前往 WordPress 後台審閱後手動發布
```

---

## 完成

所有步驟執行完畢後，輸出完整摘要：

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ 完成！以下是這次的產出：

📄 文章：output/article.md
[若 image_gen: true]  🖼️  封面圖：output/images/cover.png
[若 publish_to_wordpress: true]  🚀 WordPress 草稿：已推送，請至後台審閱

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
下一步建議：
1. 打開 output/article.md 審閱文章內容
2. 若滿意，前往 WordPress 後台發布
3. 想要更穩定的輸出品質？在 config.yaml 開啟 quality_layer: true
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```
