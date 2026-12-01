# Sub-Skill: Simplify

> 由 `finalize-issue` 主 skill 在階段 1 載入。完成後回到主 skill 執行 commit 閘門，再載入 `code-review.md`。

## 1. 執行一輪精簡

用 Skill 工具呼叫 `hy0210:simplify-general`，範圍為目前分支相對 base branch 的變更。依其流程列出建議、等使用者逐項回覆、修改。

## 2. 每輪結束後詢問

一輪修改完成（或該輪沒有任何建議、或使用者全部略過）後，問使用者：

- 「再跑一輪 simplify」→ 回到步驟 1。
- 「進入 code review」→ 本階段結束。

不可在使用者沒回覆的情況下自行再跑一輪，也不可自行進入下一階段。

## 結束條件

使用者明確表示沒有要再精簡的地方。該輪是否有修改不影響結束判斷。
