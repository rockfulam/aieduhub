# 🤖 香港学界 AI 教育共学平台 · HK AI EDU HUB

**语言 / Language：** [繁體中文](./README.md) · [English](./README.en.md) · 简体中文

> 一个汇聚香港学界（小学及中学）**AI 教育平台、互动教学小游戏与自学工具**的开源共学平台。
> 号召教育同工与学生，把碎片化的创意集合在一起，互相学习、互相启发。

🌐 **在线预览主站**：https://rockfulam.github.io/aieduhub/

---

## ✨ 平台特色

- **双向链接预览网站**：点击作品即可打开「左侧安全沙盒 Iframe 预览 ＋ 右侧 Prompt 与教学用途展示区」，并附带「🔗 回到 GitHub Issue」与「🌐 独立全屏网页」链接。
- **香港教育局（EDB）中小学双层分类**：先按学段（全部 / 小学 / 中学 / 跨学段通用），再按 EDB 热门科目筛选。
- **零后端、全开源**：完全以 **GitHub Issue + Comments + Actions + Pages** 驱动，无需服务器。

---

## 🚀 如何提交作品（Issue + Comment 自动化流）

1. **打开提交表单**：到本仓库的 **Issues → New issue → 🚀 提交 AI 教育工具 / 教学小游戏**（或点网站右上角「➕ 通过 Issue 提交作品」）。
2. **填写正文**：选择「适用学段」「所属科目」，并粘贴由 AI 生成的**单页 HTML 完整代码**。
3. **在 Comment 留言**：提交后，在该 Issue 的**留言区**粘贴你使用的 **AI Prompt（提示词）** 与 **课堂教学用途**。
4. **自动发布**：GitHub Actions 会自动：
   - 将 HTML 转存为 `games/app-<issue>/index.html`；
   - 把 Issue 信息与 Comments 整合进 `games.json`；
   - 在 Issue 自动回复**预览链接**；
   - 推送到 **GitHub Pages** 上线。

> 💡 提交与留言后，网站会实时同步你的 Prompt 与教学用途。

---

## 📚 香港教育局（EDB）中小学热门科目分类一览

> 点击科目即可打开该科目的作品清单（GitHub Pages 筛选页）。

### 🏫 小学组 (Primary)
| 科目（点一下看作品） |
| --- |
| [中国语文](https://rockfulam.github.io/aieduhub/?subject=中國語文) |
| [英国语文](https://rockfulam.github.io/aieduhub/?subject=英國語文) |
| [数学科](https://rockfulam.github.io/aieduhub/?subject=數學科) |
| [小学科学科](https://rockfulam.github.io/aieduhub/?subject=小學科學科) |
| [小学人文科](https://rockfulam.github.io/aieduhub/?subject=小學人文科) |
| [STEAM 与编程](https://rockfulam.github.io/aieduhub/?subject=STEAM%20與編程) |
| [普通话](https://rockfulam.github.io/aieduhub/?subject=普通話) |
| [视觉艺术及音乐](https://rockfulam.github.io/aieduhub/?subject=視覺藝術及音樂) |

### 🎓 中学组 (Secondary)
| 科目（点一下看作品） |
| --- |
| [中国语文](https://rockfulam.github.io/aieduhub/?subject=中國語文) |
| [英国语文](https://rockfulam.github.io/aieduhub/?subject=英國語文) |
| [数学科](https://rockfulam.github.io/aieduhub/?subject=數學科) |
| [公民与社会发展](https://rockfulam.github.io/aieduhub/?subject=公民與社會發展) |
| [物理](https://rockfulam.github.io/aieduhub/?subject=物理) |
| [化学](https://rockfulam.github.io/aieduhub/?subject=化學) |
| [生物](https://rockfulam.github.io/aieduhub/?subject=生物) |
| [信息科技 ICT](https://rockfulam.github.io/aieduhub/?subject=資訊及通訊科技%20ICT) |
| [中国历史](https://rockfulam.github.io/aieduhub/?subject=中國歷史) |
| [历史](https://rockfulam.github.io/aieduhub/?subject=歷史) |
| [地理](https://rockfulam.github.io/aieduhub/?subject=地理) |
| [经济](https://rockfulam.github.io/aieduhub/?subject=經濟) |
| [企会财 BAFS](https://rockfulam.github.io/aieduhub/?subject=企會財%20BAFS) |

### 🌐 跨学段通用
| 类别（点一下看作品） |
| --- |
| [班级经营与行政](https://rockfulam.github.io/aieduhub/?subject=班級經營與行政) |
| [SEN 学习支持](https://rockfulam.github.io/aieduhub/?subject=SEN%20學習支援) |
| [跨学科游戏](https://rockfulam.github.io/aieduhub/?subject=跨學科遊戲) |

---

## 🗂️ 项目结构

```
.
├── index.html                     # 主网站（学段切换 + EDB 科目筛选 + 搜索 + 沙盒预览弹窗）
├── games.json                     # 作品数据库（由 Actions 自动维护）
├── games/                         # 各作品独立 HTML（demo-* 为示范，app-* 由 Issue 生成）
└── .github/
    ├── ISSUE_TEMPLATE/submit_edu_app.yml   # 提交表单
    └── workflows/sync_app_store.yml        # 自动化解析与发布
```

---

## ⚙️ 首次使用设置

1. 到 **Settings → Pages**，将 **Source** 设为 `Deploy from a branch`，Branch 选 `main` / `/(root)`，保存。
2. 确保仓库已启用 **Issues**，并让 Actions 有写入权限（本 workflow 已设 `contents: write`、`issues: write`）。
3. 提交第一个 Issue，观察 Actions 执行并自动回复预览链接。

---

## 🛠️ 作品上传后如何修正（作者自助）

作品的学段、科目、简介、HTML、Prompt／教学用途都存放在**你自己开的 Issue** 里，因此**作者本人即可自行修正**，不需要管理员：

- **改分类／内容**：打开你的 Issue → 正文右上 `⋯ → Edit` → 修改对应字段（例如把 `### 適用學段` 下的 `中學` 改成 `小學`）→ 保存。
- **改 Prompt／用途**：直接在 Issue 下方新增或编辑 **Comment**。
- 保存后 **GitHub Actions 会自动重跑**，更新 `games.json` 并重新发布 Pages。

> ⚠️ 请改 **Issue 正文／留言**，不要直接改 `games.json`——它由 Actions 自动生成，手改会被下一次执行覆盖（Issue 才是单一数据来源）。

## ⏱️ 修正后多久生效？（更新延迟与缓存）

1. Issue 编辑 → Actions 执行：约 **30–90 秒**。
2. Pages 重建：约 **10–30 秒**。
3. **缓存**：GitHub Pages 对文件设 `max-age=600`（CDN 最多约 10 分钟）。主站已改用带时间戳的防缓存抓取（`games.json?cb=…`），通常 **1–2 分钟**内更新；若仍看到旧内容请**硬刷新**（`Cmd/Ctrl+Shift+R`）。

## 👥 谁做什么（作者 vs 管理员）

| 项目 | 作者（提交者） | 管理员（owner／collaborator） |
|---|---|---|
| 建／改／关自己的 Issue、填 HTML、写 Prompt 留言 | ✅ | ✅（可代管他人） |
| 改学段／科目／简介／HTML | ✅ 编辑自己的 Issue | ✅ |
| 表单字段增修、workflow、主站 `index.html` | ❌ | ✅ |
| 彻底下架／移除某作品文件 | 可关 Issue | ✅（编辑仓库） |
| 首次外部贡献者的 Actions 批准 | ❌ | ✅（Actions → Approve and run） |

> 公开仓库对**第一次贡献的新账号**，其触发的 Actions 会先进入「**Awaiting approval**」，需管理员到 **Actions** 页点 **Approve and runs** 才会发布；同一账号批准过一次后即自动执行。

## 🖱️ 主站操作小提示

- 顶部有**搜索框**（名称／科目／学校／关键字），并生成可分享链接（`?q=…`）。
- 作品卡片的**科目徽章（🔎 筛选）可点击** → 筛选出该科目的所有游戏（`?subject=…`）。
- 点**作品标题**或「▶️ 网站沙盒预览」→ 打开沙盒预览；另有「🌐 独立网页」「🔗 Issue 原址」链接。

---

## 🗑️ 作者如何下架／重新上架自己的作品（自助）

你**不需要**管理权限，只要对自己的 Issue 下指令，Actions 会自动帮你从网站移除：
- **下架**：在你的 Issue 留言区输入 `#下架`（放最前面）发送；或把标题加上 `[下架]` 后保存。
- **重新上架**：留言 `#上架`，或把标题的 `[下架]` 删除后保存。
- 约 1–2 分钟生效；看不到请硬刷新（`Cmd/Ctrl+Shift+R`）。
- 注意：**关闭 Issue 不等于下架**。

> 完整图文见 `下架指南.md`（繁体）。

---

## 🤖 请 AI 助理帮你提交（免网页填表）

普通用户**不用懂指令**：把一段话贴给「已连接你 GitHub 的 AI 助理」，它会自动帮你建立符合格式的 Issue（带 `edu-app` 标签、HTML 放最后一栏），Actions 再自动发布。若没有这类助理，直接用网页表单填也很快。
> 技术上建立 Issue 走 API／`gh`，**不是** `git push`（SSH 只能推文件）。
完整图文见 `AI-Agent提交指南.md`（繁体）。

---

## 📄 授权与共学精神

本平台的价值在于「**分享 Prompt 背后的教学思路**」。欢迎老师与同学一起，把每一次与 AI 协作的过程公开、可复制、可改进，让香港学界的 AI 教育生态共同成长。
