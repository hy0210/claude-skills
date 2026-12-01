---
name: finalize-issue
description: 在 implement-issue-with-test 完成實作、使用者手動測試告一段落後的收尾流程：依序執行 simplify-general 精簡程式碼、code-review-general 多輪審查直到沒有回歸錯誤、OpenSpec 歸檔（/opsx:archive），每個階段結束都用 mesh:create-commit commit 一次。當使用者說「收尾」「做收尾」「實作完了幫我收尾」「準備 archive」，或呼叫 /finalize-issue 時使用。
---

# Finalize Issue

`implement-issue-with-test` 實作完成、使用者手動測試差不多後的收尾流程。目的是確保精簡、審查、歸檔三件事都有做，且每個階段的修改各自成為一個 commit。

## 流程總覽

依序執行，每一階段達成結束條件並通過「commit 閘門」後，才進入下一階段：

| 階段 | Sub-Skill | 結束條件（摘要） |
|------|-----------|------------------|
| 0 | （本檔「開始前」） | 實作階段的變更已 commit |
| 1 | `sub-skills/simplify.md` | 使用者明確表示沒有要再精簡的地方 |
| 2 | `sub-skills/code-review.md` | 最後一輪審查沒有回歸錯誤，或使用者認為已無值得修改之處 |
| 3 | `sub-skills/openspec-archive.md` | change 已移入 `openspec/changes/archive/` |

各階段的完整結束條件寫在對應 sub-skill。

## 開始前

1. 執行 `git branch --show-current`。若在 base branch（`main`、`dev`、`version/*` 等），停下詢問使用者，不要繼續。
2. 執行 `git status --porcelain`。若有未 commit 的變更，這些是實作階段的成果，先問使用者：「要先把實作的變更 commit 嗎？」
   - 同意 → 執行下方「commit 閘門」。
   - 不同意 → 停下，請使用者自行處理後再呼叫本 skill。不可帶著實作變更進入階段 1，否則精簡的修改會和實作混在同一個 commit。
3. 讀取 `sub-skills/simplify.md` 開始階段 1。

## Commit 閘門

每個階段結束後、進入下一階段前都要執行：

1. `git status --porcelain` 為空 → 告知使用者「此階段無變更，略過 commit」，直接進下一階段。
2. 若此階段改到程式碼（不含只動 `openspec/` 文件的情況），執行專案的測試與 lint（參考 `package.json` scripts）。失敗 → 修正後重跑；修不好就停下詢問使用者，不可帶著失敗 commit。
3. 用 Skill 工具呼叫 `mesh:create-commit` 完成 commit。
4. 執行 `git status --porcelain` 確認工作目錄乾淨，再進入下一階段。

## 銜接原則

- 每個階段完成後，主動讀取下一個 sub-skill 檔案再繼續。
- 「使用者明確表示」指使用者的回覆本身就是結束的意思（例如「沒有了」「下一步」「可以了」）。沉默、只回答提問、或只回覆某幾項處置，都不算；不確定時直接問「要進入下一階段嗎？」。
- 不可自行跳過任何階段。使用者要求跳過時，照做並在最終總結註明哪個階段被跳過。
- 呼叫的子 skill（`simplify-general`、`code-review-general`）各有自己的確認流程，照其規則執行，不可代替使用者回覆。

## 終止條件

階段 3 的 commit 閘門完成後，輸出總結並結束：

```
## 收尾總結
| 階段 | 結果 | Commit |
|------|------|--------|
| 精簡 | 修改 N 項／無修改 | <short sha> 或「無」 |
| Code review | 共 N 輪，修改 N 項 | <short sha> 或「無」 |
| 歸檔 | openspec/changes/archive/<資料夾名稱> | <short sha> |
```

不要 push，也不要建立 PR，除非使用者要求。
