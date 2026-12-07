# 🤖 香港學界 AI 教育共學平台 · HK AI EDU HUB

> 一個匯聚香港學界（小學及中學）**AI 教育平台、互動教學小遊戲與自學工具**的開源共學平台。
> 號召教育同工與學生，把碎片化的創意集合在一起，互相學習、互相啟發。

🌐 **線上預覽主站**：https://rockfulam.github.io/aieduhub/

---

## ✨ 平台特色

- **雙向連結預覽網站**：點擊作品即可開啟「左側安全沙盒 Iframe 預覽 ＋ 右側 Prompt 與教學用途展示區」，並附帶「🔗 回到 GitHub Issue」與「🌐 獨立全螢幕網頁」連結。
- **香港教育局（EDB）中小學雙層分類**：先按學段（全部 / 小學 / 中學 / 跨學段通用），再按 EDB 熱門科目篩選。
- **零後端、全開源**：完全以 **GitHub Issue + Comments + Actions + Pages** 驅動，無需伺服器。

---

## 🚀 如何提交作品（Issue + Comment 自動化流）

1. **開啟提交表單**：到本倉庫的 **Issues → New issue → 🚀 提交 AI 教育工具 / 教學小遊戲**（或直接點網站右上角「➕ 透過 Issue 提交作品」）。
2. **填寫主文**：選擇「適用學段」、「所屬科目」，並貼上由 AI 生成的**單頁 HTML 完整程式碼**。
3. **在 Comment 留言**：提交後，於該 Issue 的**留言區**貼上你使用的 **AI Prompt（提示詞）** 與 **課堂教學用途**。
4. **自動發佈**：GitHub Actions 會自動：
   - 將 HTML 轉存為 `games/app-<issue>/index.html`；
   - 把 Issue 資訊與 Comments 整合進 `games.json`；
   - 在 Issue 自動回覆**預覽連結**；
   - 推送到 **GitHub Pages** 上線。

> 💡 提交與留言後，網站會即時同步你的 Prompt 與教學用途。

---

## 📚 香港教育局（EDB）中小學熱門科目分類一覽

### 🏫 小學組 (Primary)
| 科目 |
| --- |
| 中國語文 |
| 英國語文 |
| 數學科 |
| 小學科學科 |
| 小學人文科 |
| STEAM 與編程 |
| 普通話 |
| 視覺藝術及音樂 |

### 🎓 中學組 (Secondary)
| 科目 |
| --- |
| 中國語文 |
| 英國語文 |
| 數學科 |
| 公民與社會發展 |
| 物理 |
| 化學 |
| 生物 |
| 資訊及通訊科技 (ICT) |
| 中國歷史 |
| 歷史 |
| 地理 |
| 經濟 |
| 企會財 (BAFS) |

### 🌐 跨學段通用
| 類別 |
| --- |
| 班級經營與行政 |
| SEN 學習支援 |
| 跨學科遊戲 |

---

## 🗂️ 專案結構

```
.
├── index.html                     # 主網站（學段切換 + EDB 科目篩選 + 沙盒預覽彈窗）
├── games.json                     # 作品資料庫（由 Actions 自動維護）
├── games/                         # 各作品獨立 HTML（demo-* 為示範，app-* 由 Issue 生成）
│   ├── demo-circuit/index.html    # 小學科學科：電路與導電探究實驗
│   ├── demo-solarterms/index.html # 小學人文科：二十四節氣與中華文化互動卡
│   ├── demo-tangent/index.html    # 中學數學科：DSE 函數與微積分切線可視化
│   └── demo-binary/index.html     # 中學 ICT：二進制與邏輯門闖關遊戲
└── .github/
    ├── ISSUE_TEMPLATE/submit_edu_app.yml   # 提交表單
    └── workflows/sync_app_store.yml        # 自動化解析與發佈
```

---

## ⚙️ 首次使用設定

1. 到 **Settings → Pages**，將 **Source** 設為 `Deploy from a branch`，Branch 選 `main` / `/(root)`，儲存。
2. 確保倉庫已啟用 **Issues**，並讓 Actions 有權限寫入（本 workflow 已設定 `contents: write`、`issues: write`）。
3. 提交第一款 Issue，觀察 Actions 執行並自動回覆預覽連結。

---

## 🛠️ 作品上傳後如何修正（作者自助）

作品的學段、科目、簡介、HTML、Prompt／教學用途都存放在**你自己開的 Issue** 裡，因此**作者本人即可自行修正**，不需要管理員：

- **改分類／內容**：打開你的 Issue → 內文右上 `⋯ → Edit` → 修改對應欄位（例如把 `### 適用學段` 下的 `中學` 改成 `小學`）→ `Save`。
- **改 Prompt／用途**：直接在 Issue 下方新增或編輯 **Comment**（若表單已含 Prompt 欄位，也可編輯主文對應段落）。
- 儲存後 **GitHub Actions 會自動重跑**，更新 `games.json` 並重新發佈 Pages。

> ⚠️ 請改 **Issue 主文／留言**，不要直接改 `games.json`——它由 Actions 自動產生，手改會被下一次執行蓋掉（Issue 才是單一資料來源）。

## ⏱️ 修正後多久生效？（更新延遲與快取）

1. Issue 編輯 → Actions 執行：約 **30–90 秒**。
2. Pages 重建：約 **10–30 秒**。
3. **快取**：GitHub Pages 對檔案設 `max-age=600`（CDN 最多約 10 分鐘）。主站已改用**帶時間戳的防快取抓取**（`games.json?cb=…`），所以通常 **1–2 分鐘**內就會更新；若仍看到舊分類，請**硬重新整理**（`Cmd/Ctrl+Shift+R`）。

## 👥 誰做什麼（作者 vs 管理員）

| 項目 | 作者（提交者） | 管理員（倉庫 owner／collaborator） |
|---|---|---|
| 建／改／關自己的 Issue、填 HTML、寫 Prompt 留言 | ✅ | ✅（可代管他人） |
| 改學段／科目／簡介／HTML | ✅ 編輯自己的 Issue | ✅ |
| 表單欄位增修、workflow、主站 `index.html` | ❌ | ✅ |
| 徹底下架／移除某作品檔案 | 可關 Issue | ✅（編輯倉庫） |
| 首次外部貢獻者的 Actions 批准 | ❌ | ✅（Actions → Approve and run） |

> 公開倉庫對**第一次貢獻的新帳號**，其觸發的 Actions 會先進入「**Awaiting approval**」，需管理員到 **Actions** 頁點 **Approve and runs** 才會發佈；同一帳號批准過一次後即自動執行。

## 🖱️ 主站操作小提示

- 作品卡片的**科目徽章（🔍）可點擊**，直接開啟該作品的沙盒預覽。
- 卡片下方另有「🌐 獨立網頁」「🔗 Issue 原址」連結。

---

## 🗑️ 作者如何下架／重新上架自己的作品（自助）

你**不需要**管理權限，只要對自己的 Issue 下指令，Actions 會自動幫你從網站移除：
- **下架**：在你的 Issue 留言區輸入 `#下架`（放最前面）送出；或把標題加上 `[下架]` 後儲存。
- **重新上架**：留言 `#上架`，或把標題的 `[下架]` 刪除後儲存。
- 約 1–2 分鐘生效；看不到請硬重新整理（`Cmd/Ctrl+Shift+R`）。
- 注意：**關閉 Issue 不等於下架**。

> 完整圖文說明見根目錄 [`下架指南.md`](./下架指南.md)。

---

## 📄 授權與共學精神

本平台的價值在於「**分享 Prompt 背後的教學思路**」。歡迎老師與同學一起，把每一次與 AI 協作的過程公開、可複製、可改進，讓香港學界的 AI 教育生態共同成長。
