# 設定清單

三個階段，按順序完成。每個階段都有驗收標準，確認成功再往下。

---

## Phase 1 — 本機輸出（現在就能跑）

**前提：已安裝 Claude Code**
沒有安裝？前往 [claude.ai/code](https://claude.ai/code) 下載。

### 步驟

- [ ] 用 Claude Code 開啟 `claude-content-starter/` 資料夾
- [ ] 在對話框輸入：
  ```
  /start-article sample_input.md
  ```
- [ ] 等待 2–3 分鐘，看到每個 agent 的進度訊息
- [ ] 確認 `output/article.md` 出現

### 驗收標準

✅ `output/article.md` 存在且內容是一篇完整文章

### 常見問題

**Q：輸入指令後沒有任何反應**
→ 確認你是在 `claude-content-starter/` 資料夾內開啟 Claude Code，不是在上一層

**Q：出現「找不到 agent」的錯誤**
→ 確認 `.claude/agents/` 資料夾和裡面的 `.md` 檔案都存在

**Q：文章內容跑出來但語言不對**
→ 打開 `config.yaml`，確認 `article.language` 的設定

---

## Phase 2 — 自動發布到 WordPress（+20 分鐘）

完成 Phase 1 之後再進行這個階段。

### 2-1：取得 WordPress 應用程式密碼

- [ ] 登入你的 WordPress 後台
- [ ] 前往：**使用者 → 個人資料 → 應用程式密碼**
- [ ] 輸入名稱（例如：`Claude Content Starter`），點擊「新增應用程式密碼」
- [ ] 複製並保存產生的密碼（只會顯示一次）

> **注意：** 應用程式密碼格式像這樣：`xxxx xxxx xxxx xxxx xxxx xxxx`
> 這不是你平常登入用的密碼

### 2-2：在 Claude Code 設定 WordPress MCP

開啟 Claude Code 的設定檔（`~/.claude/settings.json` 或專案的 `.claude/settings.json`），加入：

```json
{
  "mcpServers": {
    "wordpress": {
      "command": "npx",
      "args": ["-y", "your-wordpress-mcp-package"],
      "env": {
        "WORDPRESS_URL": "https://yoursite.com",
        "WORDPRESS_USERNAME": "your_username",
        "WORDPRESS_APP_PASSWORD": "xxxx xxxx xxxx xxxx xxxx xxxx"
      }
    }
  }
}
```

> 將 `your-wordpress-mcp-package` 替換為你使用的 WordPress MCP 套件名稱。
> 常見選項請參考你的課程資料或詢問社群。

- [ ] 儲存設定檔
- [ ] 重新啟動 Claude Code

### 2-3：更新 config.yaml

打開 `config.yaml`，填寫 WordPress 設定並開啟模組：

```yaml
modules:
  publish_to_wordpress: true   # 改為 true

wordpress:
  site_url: "https://yoursite.com"   # 填入你的 WordPress 網址
  post_status: "draft"               # 保持 draft，不要改
```

- [ ] 儲存 `config.yaml`

### 2-4：測試發布

- [ ] 在 Claude Code 輸入：
  ```
  /start-article sample_input.md
  ```
- [ ] 等待流程跑完，確認出現：
  ```
  ✅ 文章已推送到 WordPress 草稿
  ```
- [ ] 登入 WordPress 後台 → 文章 → 草稿，確認文章出現

### 驗收標準

✅ WordPress 後台的草稿列表出現新文章

### 常見問題

**Q：出現 `MCP_UNAVAILABLE` 錯誤**
→ 確認步驟 2-2 的設定正確，且 Claude Code 已重新啟動

**Q：出現 `CONFIG_MISSING` 錯誤**
→ 確認 `config.yaml` 的 `wordpress.site_url` 已填寫（不是空字串）

**Q：WordPress 連線失敗**
→ 確認應用程式密碼正確（含空格）、WordPress 網址正確（含 https://）

**Q：文章推送成功但沒有標題**
→ 確認 `output/article.md` 的第一行是 `# 你的標題`（H1 格式）

---

## Phase 3 — 自動生成封面圖（+30 分鐘）

完成 Phase 2 之後再進行這個階段。圖片生成需要 Open Design 工具。

### 3-1：設定 Open Design

- [ ] 安裝 Open Design 並確認可以正常運作
- [ ] 確認你有一個基本的設計模板

> 需要 Open Design 的安裝說明？
> 參考部落格文章：[Open Design 設定教學連結]

### 3-2：填寫你的品牌設定

打開 `templates/DESIGN_SYSTEM_TEMPLATE.md`，依說明填入你的品牌色彩和排版設定。

- [ ] 填寫主色系
- [ ] 填寫字體設定
- [ ] 儲存檔案

### 3-3：更新 config.yaml

```yaml
modules:
  image_gen: true   # 改為 true

image:
  width: 800        # 封面圖寬度（可依需求調整）
  height: 600       # 封面圖高度
  design_config: "templates/DESIGN_SYSTEM_TEMPLATE.md"
```

- [ ] 儲存 `config.yaml`

### 3-4：測試圖片生成

- [ ] 在 Claude Code 輸入：
  ```
  /start-article sample_input.md
  ```
- [ ] 確認 `output/images/cover.png` 出現

### 驗收標準

✅ `output/images/cover.png` 存在且是一張有意義的封面圖

### 常見問題

**Q：圖片生成失敗**
→ 確認 Open Design 已正確安裝，且 `DESIGN_SYSTEM_TEMPLATE.md` 已填寫

**Q：圖片生成成功但樣式不對**
→ 調整 `templates/DESIGN_SYSTEM_TEMPLATE.md` 的品牌設定，重新跑一次

---

## 完成所有階段之後

你的系統現在可以：

```
輸入草稿 → 自動寫文章 → 自動生成封面圖 → 自動推送到 WordPress 草稿
```

每次只需要：
1. 準備一份草稿（幾句話到幾百字都可以）
2. 執行 `/start-article 你的草稿.md`
3. 到 WordPress 後台審閱後發布

---

## 客製化你的系統

想讓 AI 寫出你的語氣和風格？

→ 填寫 `templates/ARTICLE_STYLE_TEMPLATE.md`

這個檔案告訴 Article Writer 你的寫作風格，填完之後產出的文章會更接近你的聲音。
詳細說明見該檔案內的指引。
