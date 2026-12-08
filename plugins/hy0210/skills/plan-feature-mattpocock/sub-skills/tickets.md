# Sub-Skill: Tickets

> 由 `plan-feature-mattpocock` 主 skill 在步驟 5 載入（前一步為 `spec.md`）。完成後本 skill 結束；之後 PM 回覆時單獨載入 `sync.md`。

## 目的
把 spec 拆成可獨立驗收的 ticket，發布成 spec issue 的 sub-issue，並設定依賴。

---

## 1. 載入 to-tickets

依主 skill「呼叫 mattpocock skill 的方式」讀取 `to-tickets`，依其切片原則與 issue 範本撰寫。以下規則優先：

- Issue tracker 與 label 的來源同 `spec.md` 第 1 節。
- 粒度依本檔第 2 節，發布方式依本檔第 5 節。

---

## 2. 切片原則

每張 ticket 都要**能獨立驗收**。使用者偏好少而完整的切片：

- 共用模組這類的 prefactor，併進第一個用到它的 ticket，不要單獨開。
- 不要因為某項細節還沒定就拆出一張 ticket（例如文字顏色）。

---

## 3. 確認拆分

依 to-tickets 的「Quiz the user」格式，把拆分結果列給使用者，確認粒度和依賴關係。有調整就重列，直到使用者同意。

---

## 4. 撰寫 ticket body

每張 ticket 寫入 scratchpad 的 `tickets/<NN>-<slug>.md`（依依賴順序編號，blocker 在前），除 to-tickets 範本的區塊外，另加：

- **Figma**（有 Figma 時）：列出涉及的畫面連結，取自 `figma-screens.md`。沒有 Figma 時省略此區塊。
- **外部依賴**，分兩區：
  - 需後端提供
  - 需設計／PM 提供

  並註明：前端可以先用 mock 開發，驗收時接真 API，外部依賴不擋開工。
- 依賴改用原生 blocked-by 設定，body 不寫「Blocked by」區塊。

寫完對每張 ticket 執行 `code -r "<ticket 檔案完整路徑>"` 在 VS Code 開檔，全部 body 給使用者確認後才發布。

---

## 5. 發布

依編號順序（blocker 先建）逐張執行：

1. 建立 issue：
   ```bash
   gh issue create --repo <owner>/<repo> --title "<type> [FE] [<PM issue 編號>] …" --body-file <ticket 檔案> --label <label>
   ```
   標題格式同 spec，沿用同一個 PM issue 編號，例如 `feat [FE] [W1288] 後台：POPUP 預覽`。
2. 取得新 issue 的 id：`gh api repos/<owner>/<repo>/issues/<number> --jq .id`，number 與 id 寫入 `issue-map.md`。
3. 掛成 spec issue 的 sub-issue（`sub_issue_id` 填 **id，不是 number**）：
   ```bash
   gh api -X POST repos/<owner>/<repo>/issues/<spec number>/sub_issues -F sub_issue_id=<ticket id>
   ```
4. 設定依賴（每個 blocker 各一次，`issue_id` 填 blocker 的 id）：
   ```bash
   gh api -X POST repos/<owner>/<repo>/issues/<ticket number>/dependencies/blocked_by -F issue_id=<blocker id>
   ```

不要修改 parent（spec）issue 的內容。任何一個指令失敗就停下來回報，不要重試或略過。

---

## 6. 驗證

全部建完後再 GET 一次，確認設定成功：

```bash
gh api repos/<owner>/<repo>/issues/<spec number>/sub_issues --jq '.[].number'
gh api repos/<owner>/<repo>/issues/<ticket number>/dependencies/blocked_by --jq '.[].number'
```

和 `issue-map.md` 與確認過的依賴關係比對，有缺漏就停下來回報。

## 完成條件
- 所有 ticket 已建立並掛在 spec issue 底下
- 依賴關係已用原生 blocked-by 設定，GET 驗證無誤
- `spec.md`、`tickets/*.md`、`issue-map.md` 都留在 scratchpad，供 `sync.md` 使用

本 skill 到此結束，輸出 spec issue 與各 ticket 的連結。之後使用者帶來 PM 的新回答時，載入 `sub-skills/sync.md`。
