<p align="center">
  <img src="../../assets/hero.png" alt="anti_ai_style - 去 AI 味編輯與設計品質 Skill" width="100%" />
</p>

<p align="center">
  <strong>Language:</strong>
  <a href="../../README.md">English</a> |
  <a href="README.md">繁體中文</a>
</p>

<p align="center">
  <a href="../../CHANGELOG.md"><img src="https://img.shields.io/badge/version-v1.0.0-E07856?style=flat" alt="Version v1.0.0" /></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT license" /></a>
  <img src="https://img.shields.io/badge/dependencies-zero-2ea44f" alt="零相依套件" />
  <a href="../../tests/acceptance-cases.md"><img src="https://img.shields.io/badge/tests-3%20suites-2ea44f" alt="3 套測試案例" /></a>
</p>

<p align="center">
  <a href="https://github.com/ncusspm25/anti_ai_style"><img src="https://img.shields.io/github/stars/ncusspm25/anti_ai_style?style=flat" alt="GitHub stars" /></a>
  <a href="https://github.com/ncusspm25/anti_ai_style/forks"><img src="https://img.shields.io/github/forks/ncusspm25/anti_ai_style?style=flat" alt="GitHub forks" /></a>
  <a href="https://github.com/ncusspm25/anti_ai_style/issues"><img src="https://img.shields.io/github/issues/ncusspm25/anti_ai_style?style=flat" alt="GitHub issues" /></a>
  <a href="https://github.com/ncusspm25/anti_ai_style/commits/main"><img src="https://img.shields.io/github/last-commit/ncusspm25/anti_ai_style?style=flat" alt="Last commit" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/-Markdown-000000?logo=markdown&logoColor=white" alt="Markdown" />
  <img src="https://img.shields.io/badge/-Codex-10A37F" alt="Codex" />
  <img src="https://img.shields.io/badge/-Claude%20Code-D97757" alt="Claude Code" />
  <img src="https://img.shields.io/badge/-Antigravity-4285F4" alt="Antigravity" />
  <img src="https://img.shields.io/badge/-Cursor-181717" alt="Cursor" />
</p>

> [!WARNING]
> **編輯與設計品質工具，不是 AI 偵測繞過器。** 請僅從官方倉庫 [github.com/ncusspm25/anti_ai_style](https://github.com/ncusspm25/anti_ai_style) 安裝。本技能會在保留事實與既有功能的前提下減少制式 AI 樣板，但絕不宣稱能判斷作者身分或保證通過 AI 偵測器。

## 快速導覽

<div align="center">

<table aria-label="anti_ai_style 快速連結">
<tr>
<td width="33%" align="center">
  <a href="#安裝與設定">
    <img src="../../assets/icons/install.svg" height="42" alt="安裝指南" /><br />
    <strong>安裝步驟</strong>
  </a><br />
  <sub>純 Markdown · 零外部依賴</sub>
</td>
<td width="33%" align="center">
  <a href="../../SKILL.md">
    <img src="../../assets/icons/architecture.svg" height="42" alt="運作模式" /><br />
    <strong>模式與規則庫</strong>
  </a><br />
  <sub>6 種模式 · 6 份規則手冊</sub>
</td>
<td width="33%" align="center">
  <a href="../../README.md">
    <img src="../../assets/icons/docs.svg" height="42" alt="English README" /><br />
    <strong>English README</strong>
  </a><br />
  <sub>Full English documentation</sub>
</td>
</tr>
</table>

</div>

<sub>**100% 可攜、MIT 開源。** 純 Markdown Agent Skill（執行 ID：`anti-ai-style`），附選用 Codex 介面設定檔 `agents/openai.yaml`。</sub>

<p align="center"><a href="#安裝與設定">直接跳至安裝 ↓</a></p>

# anti_ai_style

`anti_ai_style` 是一套可跨平台攜帶的 Agent Skill，專門審查並實質改寫帶有濃重「AI 味」或模板感的文字、簡報文件、網頁介面、社群圖卡與生圖 Prompt。它會在保護事實、數據、引文與程式行為的前提下，先診斷結構問題、再進行實質改版，而不是只打一個分數交差。

```text
先讀真實來源 -> 診斷結構與重複樣板 -> 兩階段改寫 -> 核對事實與剩餘風險
```

可攜執行識別碼為 `anti-ai-style`（符合 Agent Skills 命名規範），專案名稱 `anti_ai_style` 與「去 AI 味」、「不像 AI 做的」等自然語句同樣可觸發。

> 先修正結構與證據，絕不為了「看起來像真人」而編造案例或數據。

| 內含模組 | 數量 | 功用 |
| --- | ---: | --- |
| 核心路由 | 1（`SKILL.md`） | 證據優先檢查、6 種模式分流、非觸發邊界與交付前品質稽核 |
| 專題規則庫 | 6（`references/`） | 文字、文件版面、視覺／UI、生圖 Prompt、禁用樣板彙整與品質清單 |
| 風格與報告模板 | 3（`templates/`） | 個人語氣檔、品牌視覺檔與審查報告模板（由使用者自訂填入） |
| 實戰改寫範例 | 4（`examples/`） | 文字、文件、視覺介面與生圖 Prompt 的改前／改後對照 |
| 行為驗證案例 | 3（`tests/`） | 觸發、排除觸發與 A–G 七大驗收案例 |
| 來源說明 | 1（`ATTRIBUTION.md`） | 公開研究參考專案與授權記錄 |

## 安裝與設定

> [!IMPORTANT]
> 適用於任何支援 Agent Skills 的工具（Codex、Claude Code、Antigravity、Cursor 等），無須安裝額外執行環境或金鑰。

### 推薦：透過 Skills CLI 安裝

```bash
npx skills add ncusspm25/anti_ai_style
```

### 手動複製安裝

<details>
<summary><strong>Codex、Claude Code、Antigravity 與 Cursor 安裝路徑</strong></summary>

| 工具 | 常見路徑 |
| --- | --- |
| Codex | `~/.codex/skills/anti-ai-style/` |
| Claude Code | `~/.claude/skills/anti-ai-style/` |
| Antigravity | `~/.agents/skills/anti-ai-style/` |
| Cursor | `.cursor/skills/anti-ai-style/` |

```bash
git clone https://github.com/ncusspm25/anti_ai_style.git ~/.agents/skills/anti-ai-style
```

複製後重新啟動代理即可；若使用僅支援舊式 Rule 檔的 Cursor 版本，可將 `SKILL.md` 內文貼入規則檔並維持本倉庫為原始維護來源。

</details>

## 使用方式與模式分流

呼叫 `$anti-ai-style` 或直接用自然語言下指令：

```text
這份簡報看起來很像 AI 做的。請先讀檔，再直接改善版面與文字。
```

```text
Use $anti-ai-style to revise this report while preserving every number and citation.
```

若只要診斷不改檔，請在指令中註明「僅做審查／audit-only」。想套用固定個人文風或品牌視覺，可複製 `templates/` 裡的模板至專案中填寫（空白模板不會被套用）。

| 輸入類型 | 模式 | 載入參考 |
| --- | --- | --- |
| 文章、Email、報告內文、貼文、腳本 | `writing` | `writing-rules.md` + `banned-patterns.md` |
| Word、PDF、簡報、HTML 文件版面 | `document` | `document-rules.md` + `banned-patterns.md` |
| 網站、Dashboard、App 元件介面 | `interface` | `visual-rules.md` + `banned-patterns.md` |
| 社群圖卡、海報、縮圖、靜態視覺 | `visual` | `visual-rules.md` + `banned-patterns.md` |
| 圖片生成或編輯 Prompt | `image-prompt` | `image-prompt-rules.md` + `banned-patterns.md` |
| 混合型交付物 | `mixed` | 事實盤點 + 對應模式 + 單一總稽核 |

## 授權與致謝

本專案以 [MIT License](../../LICENSE) 釋出；上游研究參考（`blader/humanizer`、`Nutlope/hallmark`、`anthropics/skills`）皆詳實記錄於 [ATTRIBUTION.md](../../ATTRIBUTION.md)。
