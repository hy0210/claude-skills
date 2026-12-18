---
name: pr-explain-review
description: 審別人發的 PR：使用者貼上 GitHub PR 連結後，先不切分支，把變更解釋寫成暫存 md（改了什麼、前後差異、對應程式碼、手動驗證步驟）讓使用者先測舊版；經使用者同意再切到 PR 分支，呼叫 code-review-general 審查並把結果寫成另一份暫存 md，兩份都自動在 VS Code 開啟。只在使用者呼叫 /pr-explain-review 時使用。
---

# PR Explain Review

使用者貼上 PR 連結（`github.com/<owner>/<repo>/pull/<number>`）。分三個階段：解釋（不切分支）→ 詢問後切分支 → 審查，產出 `explain.md` 與 `review.md`。

**全程不修改 PR 的程式碼、不在 PR 上留言或 approve。** 使用者要回覆留言時，建議改用 `/hy0210:reply-pr-comment`。

## 1. 解釋：explain.md（不切分支）

使用者要先在目前分支測舊行為，這個階段**不執行 `gh pr checkout`、`git switch`、`git checkout` 等會切換分支或改動工作目錄的指令**。

1. 確認目前 repo 就是 PR 的 repo（`gh repo view --json nameWithOwner`）；不是就停下來問。
2. 取 PR 資訊：`gh pr view <url> --json title,body,author,baseRefName,headRefName,files,commits`。PR body 有關聯 issue 就用 `gh issue view` 讀，作為理解目的的依據。
3. 取變更內容：`gh pr diff <url>`。上下文（呼叫端、被呼叫端、對應的頁面元件）直接讀目前工作目錄的檔案，這就是「更改前」的程式碼。
4. 目前分支不是 `baseRefName` 時，在 explain.md 開頭和回覆中提醒：目前程式碼可能和 PR 的 base 不同，測舊行為前建議先切到 base。
5. 工作資料夾放在系統暫存目錄（Windows 為 `$env:TEMP`，其他為 `$TMPDIR` 或 `/tmp`）：`pr-explain-review/<repo>-<number>/`。已存在就覆寫裡面的檔案。

寫入 `explain.md`：

```markdown
# PR #<number>：<title>

> 作者：<author>　base：<baseRefName>　head：<headRefName>　關聯 issue：<有就列>

## 一句話摘要

## 改了什麼

逐項列出，每項包含：
- **更改前**：使用者看到／系統行為是什麼
- **更改後**：變成什麼
- **對應程式碼**：`檔案:行號`，附關鍵片段（diff 格式，只貼重點幾行）
- **為什麼這樣改**：從 PR 描述、issue 或程式碼推得出來才寫；推不出來寫「PR 未說明」

## 影響範圍

會受影響的頁面、元件、API、共用函式；改到共用的東西要特別點出其他使用處。

## 手動驗證步驟

每個情境：
1. 前置條件（帳號角色、資料狀態、feature flag 等）
2. 到哪個畫面、哪個區塊，依序做哪些操作
3. 舊版預期看到什麼（對照「更改前」）
4. 新版預期看到什麼（對照「更改後」）

除了正常流程，也列出邊界情境與可能被波及的舊功能（迴歸檢查）。
```

- 純重構、型別、設定類變更沒有畫面差異時，直接寫「使用者端無差異」，驗證步驟改成怎麼確認沒壞（跑哪些頁面或指令）。
- 從程式碼推測的地方標「推測」，不要寫成確定。

寫完執行 `code -r "<explain.md 完整路徑>"` 開檔，告知路徑。

## 2. 詢問後切分支

用 AskUserQuestion 問使用者現在是否切到 PR 分支（例如舊版測完了沒）。**使用者同意前停在這裡**，期間可以回答關於 explain.md 的問題，必要時更新它。

使用者同意後：

1. 確認工作目錄乾淨（`git status --porcelain`）；有未 commit 的變更就停下來問，不要自行 stash。
2. 記下目前分支名稱，最後告訴使用者怎麼切回去。
3. 切到 PR 分支並算出 base：
   ```
   gh pr checkout <url>
   git fetch origin <baseRefName>
   git merge-base origin/<baseRefName> HEAD
   ```
   以 merge-base 的 SHA 作為 `<base>`。

## 3. 審查：review.md

呼叫 `hy0210:code-review-general`，並明確告訴它：

- base 已指定為階段 2 的 merge-base SHA（註明對應 `origin/<baseRefName>`），不要再問 base；審查範圍與 effort 照它的流程詢問使用者。
- 它的第 3 節回報內容除了回覆在對話，**也完整寫入 `review.md`**，開頭加上 PR 標題與連結。
- **執行到第 3 節回報為止，跳過第 4、5 節**：這是別人的 PR，不 stage、不修改任何檔案。使用者之後對某項有疑問，可以重新查證並回答，必要時更新 `review.md`，但仍不改程式碼。

寫完執行 `code -r "<review.md 完整路徑>"` 開檔。回報兩份檔案的完整路徑，並提醒目前停在 PR 分支，切回原分支用 `git switch <原分支>`。
