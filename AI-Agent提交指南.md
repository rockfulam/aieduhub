# 🤖 請 AI 助理幫你提交（免網頁填表）

> 給**一般老師／同學**：**不用懂任何指令**。只要你有一個能幫你操作 GitHub 的 AI 助理（已連接你的 GitHub），把下面一段話貼給它，它就會自動幫你把作品建立成 Issue 並發佈到網站。

## 你需要準備（3 樣）
1. 一個 **GitHub 帳號**（能登入 https://github.com ）。
2. 一個**已連接你 GitHub 的 AI 助理**（例如學校／公司配置的 AI 工具，或已在你電腦登入 `gh` 的助理）。
3. 你寫好的**單一 HTML 檔案**（你的遊戲／工具網頁）。

> 🅰️ **最省事的做法**：如果你沒有「能操作 GitHub 的 AI 助理」，就直接用**網頁表單**一個欄一個欄填即可（很簡單）：
> https://github.com/rockfulam/aieduhub/issues/new?template=submit_edu_app.yml

---

## 怎麼做：把下面這段話，貼給你的 AI 助理
（把 `____` 改成你的資料，並在最後貼上你的 HTML）

```
請幫我把下面這個單一 HTML 檔案，提交到「香港學界 AI 教育共學平台」的 GitHub 倉庫
rockfulam/aieduhub，建立一個帶 edu-app 標籤的 Issue，欄位依平台表單格式：
作者/學校、適用學段、所屬科目、作品一句話簡介、💡如何寫Prompt、🏫課堂教學用途，
最後一欄放「完整 HTML」。建立後請回我預覽連結。

作者/學校：____
適用學段：中學（或 小學／跨學段通用）
所屬科目：數學科
作品一句話簡介：____
💡 如何寫 Prompt（可留空）：____
🏫 課堂教學用途（可留空）：____

完整 HTML：
（把整份 HTML 貼在這裡）
```

助理會自動建立 Issue → 平台（GitHub Actions）約 **1–2 分鐘**內發佈 → 回你預覽連結。

---

## 提交後
- 到網站看你的作品：https://rockfulam.github.io/aieduhub/ （在對應學段／科目下）。
- **想補充 Prompt／教學用途**：直接在那個 Issue 下方**留言**，網站會同步顯示。
- **想下架自己的作品**：在該 Issue 留言 `#下架`（或標題加 `[下架]`），約 1–2 分鐘自動移除。

## 常見問題
- **助理說沒權限／要我登入？** 請先讓助理連接你的 GitHub（或改用上面的網頁表單）。
- **提交後網站沒出現？** 公開倉庫**第一次**由你提交時，管理員需在 Actions 點一次「批准」；批准過之後就會自動上線。
- **我會不會弄壞網站？** 不會。你只新增自己的 Issue，不影響別人的作品。

---

## 給管理員／進階（一般用戶可略過）
- 本質上「AI 助理幫你提交」＝由助理代跑 `gh issue create`（或 GitHub API）建立符合表單格式的 Issue；**建立 Issue 走 API/`gh`，不是 `git push`**。
- 前提：倉庫需已建立 `edu-app` 標籤；Issue 主文欄位標籤要與表單**完全一致**，且**「單頁 HTML 完整程式碼」必須放最後一欄**、內容避免出現 `###`。
- 首次貢獻者的 Actions run 需 admin 在 **Actions → Approve and runs** 核准。
- 手動指令範例：
  ```
  gh issue create --repo rockfulam/aieduhub --title "[AI教學作品]: 我的作品" \
    --label edu-app --body-file issue_body.md
  ```
