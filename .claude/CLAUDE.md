# Claude Content Starter — 系統總覽

Version: 1.0 | 適合初次建立 AI 內容自動化系統的用戶

---

## 系統概覽

```
Input  : 草稿 / 筆記 / 語音逐字稿（任何形式的原始文字）
Output : 完整 Markdown 文章 → （選用）封面圖 → （選用）WordPress 草稿

模組由 config.yaml 控制，可以逐步開啟
```

---

## Agent 清單

| 代碼 | Agent 名稱 | 層級 | 職責 |
|------|-----------|------|------|
| SUP | Supervisor | 必選 | 接收指令、依序指派 agent、驗收輸出 |
| TA | Transcript Analyst | 必選 | 整理原始輸入 → TranscriptReport |
| CS | Content Strategist | 必選 | 規劃架構角度 → ContentBrief |
| AW | Article Writer | 必選 | 撰寫完整文章 |
| EQ | Editorial QA | 品質層 | 稽核文章品質 → QAReport |
| PP | Post-Production Editor | 品質層 | 修正 QA 發現的問題 |
| HI | HTML Image Creator | 圖片層 | 產出封面圖 HTML |
| IMG | Image Generator | 圖片層 | HTML 轉換為 PNG |
| WP | WordPress Publisher | 發布層 | 推送草稿到 WordPress |

**層級說明：**
- **必選**：每次都會執行
- **品質層**：`quality_layer: true` 時執行
- **圖片層**：`image_gen: true` 時執行
- **發布層**：`publish_to_wordpress: true` 時執行

完整 agent 定義：`.claude/agents/*.md`

---

## 執行流程

```
/start-article [輸入檔案]
        │
        ▼
┌─────────────────────┐
│   核心層（必選）      │
│  TA → CS → AW       │
│  輸出：output/article.md │
└─────────────────────┘
        │
        ▼ （quality_layer: true）
┌─────────────────────┐
│   品質層（選用）      │
│  EQ → PP            │
│  更新：output/article.md │
└─────────────────────┘
        │
        ▼ （image_gen: true）
┌─────────────────────┐
│   圖片層（選用）      │
│  HI → IMG           │
│  輸出：output/images/cover.png │
└─────────────────────┘
        │
        ▼ （publish_to_wordpress: true）
┌─────────────────────┐
│   發布層（選用）      │
│  WP                 │
│  推送：WordPress 草稿 │
└─────────────────────┘
```

---

## 路由矩陣

Supervisor 依據此表決定將哪個輸入交給哪個 agent：

| 輸入 | 指派給 | 產出 |
|------|--------|------|
| 原始草稿 / 筆記 | CPT-TA | TranscriptReport |
| TranscriptReport | CPT-CS | ContentBrief |
| TranscriptReport + ContentBrief | CPT-AW | 完整 Markdown 文章 |
| 文章 + ContentBrief | CPT-EQ | QAReport |
| 文章 + QAReport | CPT-PP | 修正後文章 |
| 文章 + 品牌設定 | CPT-HI | 封面圖 HTML |
| 封面圖 HTML | CPT-IMG | cover.png |
| 文章 + config.yaml | CPT-WP | WordPress 草稿 |

---

## Domain Lock（分工界線）

每個 agent 只能做自己職責範圍內的事。這不是建議，是強制規則。

| 需要做的事 | 正確 Agent |
|-----------|-----------|
| 整理與分析原始輸入 | TA |
| 決定文章角度與架構 | CS |
| 撰寫文章正文 | AW |
| 找出文章問題（不修改） | EQ |
| 修正文章問題 | PP |
| 設計封面圖 HTML | HI |
| HTML 轉 PNG | IMG |
| 發布到 WordPress | WP |

**為什麼要有 Domain Lock？**
讓每個 agent 專注做好一件事，才能在重複執行時保持穩定的輸出品質。
這是「每日自動產文」可以信任的基礎。

---

## 核心規則

1. **Supervisor 不產出內容** — 只負責指派、驗收、路由
2. **agent 依序執行** — 下一個 agent 等上一個完成才啟動
3. **WordPress 固定為草稿** — `post_status` 永遠是 `draft`，不直接發布
4. **輸出以 config.yaml 為準** — 模組未開啟的步驟一律跳過
5. **文章風格以 ARTICLE_STYLE_TEMPLATE.md 為準** — 若檔案不存在則由 AW 自行判斷

---

## 檔案結構

```
claude-content-starter/
├── config.yaml                        ← 唯一需要修改的設定檔
├── sample_input.md                    ← 第一次跑用這個
├── .claude/
│   ├── CLAUDE.md                      ← 本文件（系統總覽）
│   ├── agents/
│   │   ├── CPT-TA_TRANSCRIPT_ANALYST.md
│   │   ├── CPT-CS_CONTENT_STRATEGIST.md
│   │   ├── CPT-AW_ARTICLE_WRITER.md
│   │   ├── CPT-EQ_EDITORIAL_QA.md     ← 品質層
│   │   ├── CPT-PP_POST_PRODUCTION.md  ← 品質層
│   │   ├── CPT-HI_HTML_IMAGE_CREATOR.md ← 圖片層
│   │   ├── CPT-IMG_IMAGE_GENERATOR.md ← 圖片層
│   │   └── CPT-WP_WORDPRESS_PUBLISHER.md ← 發布層
│   ├── rules/
│   │   └── COMMON_RULES.md            ← 所有 agent 的共用規則
│   └── commands/
│       └── start-article.md           ← /start-article 指令
├── templates/
│   ├── ARTICLE_STYLE_TEMPLATE.md      ← 填入你的寫作風格（讓 AW 模仿你的語氣）
│   └── DESIGN_SYSTEM_TEMPLATE.md      ← 填入你的品牌色彩（圖片層使用）
├── output/                            ← 產出位置（自動建立）
│   ├── article.md
│   └── images/
│       └── cover.png
├── README.md
└── SETUP_CHECKLIST.md
```

---

## 想了解更多？

這份 Starter Kit 只是起點。

完整系統包含：16 個 agent、SEO 專員、多層讀者驗證、ADR 決策記錄，以及讓這套系統可以每日穩定運作的設計邏輯。

課程中會完整說明每一個設計決策——為什麼要拆這麼多 agent、品質層如何讓輸出可信任、如何根據你的 niche 調整整套系統。

→ **[課程連結]**
