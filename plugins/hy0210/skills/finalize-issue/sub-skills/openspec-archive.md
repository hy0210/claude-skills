# Sub-Skill: OpenSpec Archive

> 由 `finalize-issue` 主 skill 在階段 3 載入。完成後回到主 skill 執行 commit 閘門並輸出總結。

## 關於 /opsx:archive

`/opsx:archive` 是 OpenSpec 的斜線指令，在 Claude Code 的聊天框中輸入。它會把 change 的 delta specs 合併回 `openspec/specs/`，並將 `openspec/changes/<change-name>/` 移到 `openspec/changes/archive/<日期>-<change-name>/`。

⚠️ 不要用 bash 執行 `openspec archive`。`/opsx:archive` 是在 Claude Code 聊天中輸入的斜線指令。

## 1. 找出要歸檔的 change

列出 `openspec/changes/` 底下的資料夾（排除 `archive/`）：

- 只有一個 → 向使用者確認是否歸檔這個。
- 多個 → 列出來請使用者選，不要用分支名稱自行猜測。
- 沒有 → 告知使用者找不到可歸檔的 change，停下詢問。

## 2. 確認任務已完成

讀取該 change 的 `tasks.md`。若有未打勾的任務，列出來並詢問使用者：補完、確認可忽略，或中止歸檔。不可自行把任務打勾。

## 3. 執行歸檔

在聊天中輸入 `/opsx:archive <change-name>`。過程中 OpenSpec 若詢問是否同步 specs 或處理衝突，轉問使用者，不可代答。

## 結束條件

同時滿足：

1. `openspec/changes/<change-name>/` 已不存在。
2. `openspec/changes/archive/` 底下出現對應的 `<日期>-<change-name>/` 資料夾。

兩者都確認後回到主 skill 執行 commit 閘門。
