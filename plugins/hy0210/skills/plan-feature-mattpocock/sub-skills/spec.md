# Sub-Skill: Spec

> 由 `plan-feature-mattpocock` 主 skill 在步驟 4 載入（前一步為 `grill.md` 或 `questionnaire.md`）。完成後回到主 skill，繼續載入 `tickets.md`。

## 目的
依 `decisions.md` 產出 spec，使用者確認後開成 GitHub issue。

---

## 1. 載入 to-spec

依主 skill「呼叫 mattpocock skill 的方式」讀取 `to-spec`，依其 spec 範本撰寫。以下規則優先：

- **先寫草稿，不直接發布**：to-spec 寫完就發布的步驟改為本檔第 4 節的流程。
- Issue tracker 與 label 不靠 `/setup-matt-pocock-skills`，改從 `frontend/AGENTS.md`、`docs/agents/issue-tracker.md`、`docs/agents/triage-labels.md` 取得。找不到這些檔案時停下來問。

---

## 2. 確認測試切入點

寫草稿前，先和使用者確認測試切入點：

1. 依 `intake.md` 的調查結果，確認現有測試環境（例如 vitest 是 node 環境、沒有 component test）。
2. 據此提案切入點，原則是越少越好，最好只有一個。
3. 使用者確認後才寫進 Testing Decisions。

---

## 3. 撰寫草稿

寫入 scratchpad 的 `spec.md`：

- 標題格式：`<type> [FE] [<PM issue 編號>] …`，`<type>` 用 Conventional Commits 類型（新功能 `feat`、修正 `fix`），例如 `feat [FE] [W1284] KOL 帳號分析：跨平台帳號 Switch 與收藏／封鎖整組套用`。
- 不寫 to-spec 範本的 User Stories 章節。
- Out of Scope 取自 `decisions.md` 的「Out of Scope」。
- Further Notes 列出未決事項（含已寄出問卷、等 PM 回覆的題目）和文案矛盾。
- **設計流程不會提供色票**：顏色一律照專案現有色彩變數加上 Figma 實作；同一個用途沿用原本開發時用的顏色。不要把「等色票」列為阻塞項目。

寫完執行 `code -r "<spec.md 完整路徑>"` 在 VS Code 開檔，請使用者確認，有修改就改 `spec.md` 後再確認一次。

---

## 4. 開 issue

使用者確認草稿後：

1. 用 `gh label list --repo <owner>/<repo>` 確認要用的 label 都存在。不存在就停下來問，不要自行建立 label。
2. 建立 issue：
   ```bash
   gh issue create --repo <owner>/<repo> --title "<type> [FE] [<PM issue 編號>] …" --body-file <scratchpad>/…/spec.md --label <label>
   ```
3. 記下 issue number，並取得 issue id（步驟 5 掛 sub-issue 要用）：
   ```bash
   gh api repos/<owner>/<repo>/issues/<number> --jq .id
   ```
   兩者寫入 `issue-map.md`。

## 完成條件
- 測試切入點已和使用者確認
- spec issue 已建立，`spec.md` 與線上 body 一致
- `issue-map.md` 已記錄 spec issue 的 number 與 id

接著載入 `sub-skills/tickets.md`。
