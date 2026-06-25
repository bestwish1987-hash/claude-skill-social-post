# CLAUDE.md

給在這個 repo 工作的 AI 助手的指引。**這不是一般程式專案，是一個 Claude Code skill 的開源散佈版**——內容幾乎全是 Markdown（一套讓 AI 學會使用者語氣、規劃內容、自動發社群貼文的知識庫與路由），沒有 build / test / lint。

> 語言：整個 repo 以**繁體中文**書寫，請維持。技術名詞、檔名、規則編號（R1-R35、F1-F27、Mode A/B/C）保留原樣。

---

## 這個 repo 是什麼

`claude-skill-social-post` 是 [`social-post`](https://github.com/Hao0321/claude-skill-social-post) 這個 Claude Code skill 的**公開、通用、MIT 授權版**，作者 駱君昊 (Hao)。

它讓 Claude 透過 **Claude in Chrome MCP**：
1. **學使用者的 FB 個人貼文語氣** → 寫進 `style_profile.md`
2. **排 14 天內容日曆** → 寫進 `content_plan.md`
3. **每天生成各平台草稿 → 使用者確認 → 自動發** 到 FB / IG / Threads / X
4. **追蹤戰績 + 每兩週 review** → 回寫日曆優化

核心知識是一套從 **< 5K 粉小創作者實證**歸納的 viral 公式（F1-F27）與規則（R1-R35），不是抄百萬粉名人套路。

## 目錄結構

```
claude-skill-social-post/
├── README.md              # 對外說明（起源故事、戰績、Quickstart、FAQ、限制）
├── LICENSE                # MIT
├── CHANGELOG.md           # 完整版本史（~65KB，v0.x → v1.0.1，逆向工程紀錄）
├── docs/
│   └── setup.md           # 從零到每天自動發文的完整 step-by-step
└── social-post/           # ★ 真正的 skill 本體（使用者會 copy 到 ~/.claude/skills/social-post）
    ├── SKILL.md           # 路由 / 索引（~130 行，靠 frontmatter description 觸發）
    ├── references/        # 模組化知識庫，依「意圖」按需載入（省 token）
    │   ├── learn_style.md          # P1：學風格流程
    │   ├── phase0_plan.md          # P0：排 14 天日曆
    │   ├── generate_and_publish.md # P2：生成 + 發佈流程
    │   ├── formulas.md             # F1-F27 公式全文
    │   ├── rules.md                # R1-R35 規則完整定義
    │   ├── evaluation.md           # FB 演算法權重 + 4 指標 + 診斷
    │   ├── case_studies.md         # 實戰案例解剖
    │   ├── facebook.md / instagram.md / threads.md / x.md  # 各平台操作細節
    ├── style_profile.example.md    # 範本（使用者改名為 style_profile.md 後由 Claude 覆寫）
    └── content_plan.example.md     # 範本（同上 → content_plan.md）
```

## skill 的運作模型（改任何內容前必懂）

- **`SKILL.md` 是路由器，不是內容**。它靠 frontmatter 的 `description` 觸發，然後依使用者意圖（發文 / 學風格 / 排程 / 診斷 / 查規則）決定**只讀哪些 reference**。目的是省 token，所以 `SKILL.md` 要保持精簡——詳細內容放 `references/`，不要塞回 SKILL.md。
- **`references/*.md` 按需載入**。新增公式 / 規則 / 平台細節時，放進對應的 reference，並在 `SKILL.md` 的「階段路由」「核心規則速查」「快速查詢」表加一行索引。
- **`*.example.md` 是給使用者的種子檔**。使用者安裝後 `mv style_profile.example.md style_profile.md` 再讓 Claude 填寫。所以：**真實的 `style_profile.md` / `content_plan.md` 永遠不該出現在這個 repo**（見下方安全規則）。

## 🛡️ 硬規則（修改時絕對不可破壞）

1. **發佈安全閘不可 bypass**：skill 每次實際發佈前，必須在對話裡拿到使用者明確「確認」字眼。即使使用者說「全自動」、即使用 `--dangerously-skip-permissions`，這層都不能省。改 `SKILL.md` / `generate_and_publish.md` 時務必保留。
2. **R25 — FB / Threads 正文絕不附外部連結**（演算法硬規則，違反觸及暴跌）。
3. **不提交任何個人資料到這個公開 repo**。`.gitignore` 已排除 `social-post/style_profile.md`、`social-post/content_plan.md`、`social-post/_scraped_posts_draft.md`、`.claude/`（除 `.claude/skills/`）。新增種子內容請放 `*.example.md`，不要放真人資料。
4. **保留 LICENSE 與 SKILL.md 頂部的作者標註註解**（MIT 條件）。

## 開發 / 維護慣例

- **私人版先行**：新規則 / 公式先在私人客製版（如姊妹 repo `social-post-nico`）跑 3-5 篇實戰、有正面戰績，才回同步到這個通用版。**絕不把任何人的 `style_profile.md` / `content_plan.md` 搬進來**。
- **每次同步 = 新版號 + CHANGELOG 條目 + push**。版號用語意化（`vMAJOR.MINOR.PATCH`），CHANGELOG 寫清楚 Added / Changed / 實證數據（觀眾數、非追蹤者 %、留言數等戰績是這個專案的「測試結果」）。
- **規則編號連續不重用**：廢除的規則標 `~~R9~~`（劃線）並註明併入哪條，不要回收編號。新增接最大號往後。
- **三處索引要同步**：改 `references/rules.md` 的規則範圍時，記得更新 `SKILL.md` 的「核心規則速查」表與「路由」表裡的 `R1-RXX` 字樣（過去發生過 doc drift，靠姊妹 skill `code-cleanup` 的 audit 才抓到）。
- **README 的版本更新區塊**倒序排列（最新在上），跟 CHANGELOG 呼應。

## 沒有的東西

- 沒有 build / test / lint / CI——這是純 Markdown 知識庫，「驗證」靠真實發文戰績。
- 沒有程式碼（`.gitignore` 預留 Python/Node 忽略規則，但目前無腳本）。
- 改完直接 commit：descriptive message（中文 OK），push 到指定開發分支。

## 平台 / 環境前提

- 依賴 `mcp__Claude_in_Chrome__*`（瀏覽器自動化）。不可用時 skill 應停手、不模擬。
- 登入牆出現時請使用者手動登入，**不自動填密碼**。
- FB DOM 常變 → 選擇器失效時用 `get_page_text` fallback（細節在 `references/facebook.md`）。
