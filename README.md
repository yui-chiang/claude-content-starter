# Claude Content Starter

一套多 agent 內容自動化系統。輸入一段草稿或語音逐字稿，自動完成策略分析、文章撰寫、品質把關，最終發布到 WordPress。

---

## 目錄

- [30 秒快速開始](#30-秒快速開始)
- [你會得到什麼](#你會得到什麼)
- [三個上手階段](#三個上手階段)
  - [Phase 1 — 本機輸出](#phase-1--本機輸出現在就跑)
  - [Phase 2 — 發布到 WordPress](#phase-2--發布到-wordpress20-分鐘)
  - [Phase 3 — 自動生成封面圖](#phase-3--自動生成封面圖30-分鐘)
- [系統架構](#系統架構)
- [檔案說明](#檔案說明)
- [常見問題](#常見問題)
- [下一步](#下一步)

---

## 30 秒快速開始

**前提：已安裝 Claude Code**

```bash
# 1. 用 Claude Code 開啟這個資料夾
# 2. 在對話框輸入：
/start-article sample_input.md
# 3. 等 2–3 分鐘
# 4. 打開 output/article.md
```

就這樣。第一次不需要 WordPress，不需要任何帳號，先看到結果再說。

---

## 你會得到什麼

```
輸入：一段草稿、筆記、或語音逐字稿（sample_input.md 是現成範例）

輸出：
  output/
  └── article.md    ← 完整 Markdown 文章，含標題、結構、小標
```

開啟 `publish_to_wordpress` 後，文章會自動推送到你的 WordPress 草稿。

---

## 三個上手階段

### Phase 1 — 本機輸出（現在就跑）

不需要任何設定。

```
/start-article sample_input.md
```

**成功標誌：** `output/article.md` 出現了一篇完整文章。

---

### Phase 2 — 發布到 WordPress（+20 分鐘）

> **⚠️ 前置條件：必須先完成 WordPress MCP 設定**
>
> 發布功能需要透過 WordPress MCP 與你的網站溝通。在開始以下步驟前，請先按照教學完成安裝與授權：
>
> **教學：[WordPress MCP 設定指南](https://yujustcoding.com/step-by-step/wordpress-mcp-setup.html)**
>
> 完成 MCP 設定後，再繼續以下步驟。

1. 完成 `SETUP_CHECKLIST.md` 的 Phase 2（設定 WordPress MCP）
2. 填寫 `config.yaml` 的 WordPress 設定：
   ```yaml
   wordpress:
     site_url: "https://yoursite.com"
   ```
3. 開啟模組：
   ```yaml
   modules:
     publish_to_wordpress: true
   ```
4. 再跑一次：
   ```
   /start-article sample_input.md
   ```

**成功標誌：** WordPress 後台出現一篇草稿文章。

---

### Phase 3 — 自動生成封面圖（+30 分鐘）

1. 完成 `SETUP_CHECKLIST.md` 的 Phase 3（設定 Open Design）
2. 填寫 `templates/DESIGN_SYSTEM_TEMPLATE.md`（你的品牌色彩）
3. 開啟模組：
   ```yaml
   modules:
     image_gen: true
   ```
4. 再跑一次：
   ```
   /start-article sample_input.md
   ```

**成功標誌：** WordPress 草稿文章裡出現封面圖。

---

## 系統架構

```
你的輸入（草稿 / 筆記 / 逐字稿）
         ↓
    TA — 整理輸入內容
         ↓
    CS — 建立文章策略與架構
         ↓
    AW — 撰寫完整文章
         ↓
  [選用] EQ + PP — 品質把關與優化
         ↓
  [選用] HI + IMG — 生成封面圖
         ↓
  [選用] WP — 發布到 WordPress 草稿
```

每個 agent 有明確分工，輸出品質穩定，可重複每日執行。

---

## 檔案說明

```
claude-content-starter/
├── config.yaml                   ← 你唯一需要改的設定檔
├── sample_input.md               ← 現成範例輸入，第一次直接用這個
├── .claude/
│   ├── CLAUDE.md                 ← 系統架構總覽
│   ├── agents/                   ← 各 agent 定義
│   └── commands/
│       └── start-article.md      ← /start-article 指令
├── templates/
│   ├── ARTICLE_STYLE_TEMPLATE.md ← 填入你的寫作風格
│   └── DESIGN_SYSTEM_TEMPLATE.md ← 填入你的品牌色彩（Phase 3 用）
├── output/                       ← 文章輸出位置（自動建立）
├── README.md                     ← 本文件
└── SETUP_CHECKLIST.md            ← 分階段設定指南
```

---

## 常見問題

**Q：第一次跑要多久？**
約 2–3 分鐘。可以在 Claude Code 看到每個 agent 的進度。

**Q：可以輸入中文草稿嗎？**
可以。支援中文輸入，輸出語言依 `config.yaml` 的 `language` 設定。

**Q：WordPress 會直接發布嗎？**
不會。固定為草稿（draft），需要你手動審閱後才發布。

**Q：我可以自訂 AI 的寫作風格嗎？**
可以，填寫 `templates/ARTICLE_STYLE_TEMPLATE.md` 即可。

**Q：WordPress 發布功能無法使用？**
請確認已完成 WordPress MCP 設定。教學請見：[https://yujustcoding.com/step-by-step/wordpress-mcp-setup.html](https://yujustcoding.com/step-by-step/wordpress-mcp-setup.html)

**Q：想了解系統怎麼設計的？**
這套系統的完整設計邏輯、每個 agent 的分工原因、以及如何打造屬於你自己的版本，在課程中完整說明。

---

## 下一步

跑完第一次之後，你可以：

1. 換成你自己的輸入（把 `sample_input.md` 的內容換成你的草稿）
2. 填寫 `templates/ARTICLE_STYLE_TEMPLATE.md` 讓 AI 寫出你的語氣
3. 依照上手階段逐步開啟更多模組

想知道怎麼從這個 Starter Kit 出發，打造每日自動產文的完整系統？
→ **[課程連結]**
