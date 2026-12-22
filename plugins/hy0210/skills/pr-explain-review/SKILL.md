---
name: pr-explain-review
description: 審別人發的 PR：使用者貼上 GitHub PR 連結後，先不切分支，把變更解釋寫成暫存 md（改了什麼、前後差異、對應程式碼、手動驗證步驟）讓使用者先測舊版；經使用者同意再切到 PR 分支，呼叫 code-review-general 審查並把結果寫成另一份暫存 md，兩份都自動在 VS Code 開啟。只在使用者呼叫 /pr-explain-review 時使用。
---

# PR Explain Review

使用者貼上 PR 連結（`github.com/<owner>/<repo>/pull/<number>`）。主流程三個階段：解釋（不切分支）→ 詢問後切分支 → 審查，產出 `explain.md` 與 `review.md`。之後依使用者要求進入階段 4～6：擬給作者的留言、發到 PR、PR 有新 commit 時重新審查。

**全程不修改 PR 的程式碼、不 approve。** 在 PR 上留言只透過階段 5，且只在使用者明確要求發到 PR 時執行。使用者要回覆別人的留言時，建議改用 `/hy0210:reply-pr-comment`。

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

1. 用 `git status --porcelain` 列出未 commit 的檔案，和 PR 的 `files` 比對：
   - 有交集 → 列出交集的檔案，停下來問使用者怎麼處理，處置方式由使用者決定。
   - 沒有交集 → 告知使用者這些未 commit 的檔案會跟著帶到 PR 分支，直接繼續。
   - `gh pr checkout` 因工作目錄衝突失敗 → 回報錯誤訊息，停下來問使用者。

   完成條件：已比對交集，且依結果詢問或告知使用者。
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

- base 已指定為階段 2 的 merge-base SHA（註明對應 `origin/<baseRefName>`），不要再問 base；審查範圍與 effort 照它的流程處理。
- 風格依據只用 repo 內的慣例與設定：repo 的 `CLAUDE.md`／`AGENTS.md`、lint 設定、既有寫法。使用者全域 `CLAUDE.md` 的寫作規則（例如註解字數限制）不列入審查依據。
- 它的第 3 節回報內容除了回覆在對話，**也完整寫入 `review.md`**，開頭加上 PR 標題、連結與這次審查的 HEAD SHA（`git rev-parse HEAD`）。
- 每一項都附「重現」段落，格式見下方。這條取代它第 3 節「與使用者操作有關才附重現」的規定。
- **執行到第 3 節回報為止，跳過第 4、5 節**：這是別人的 PR，不 stage、不修改任何檔案。使用者之後對某項有疑問，可以重新查證並回答，必要時更新 `review.md`，但仍不改程式碼。

`review.md` 只寫給使用者自己看，給 PR 作者的內容在階段 4 另外產生。每項的「重現」段落第一行標重現難度，四選一：

- `直接重現`：畫面、操作步驟、預期結果、實際結果。
- `需特定資料`：需要什麼資料、去哪裡找。
- `需造資料`：造資料的方法（例如 DevTools Local Overrides 改 API response），具體改哪個欄位、改成什麼。
- `無法手動重現`：原因，以及怎麼確認（讀哪幾行程式碼、寫什麼測試）。

```markdown
**重現**：`需造資料`
- 方法：DevTools Local Overrides 覆寫 `GET /api/orders` 的 response
- 欄位：`items[0].price` 改成 `null`
- 預期：…
- 實際：…
```

完成條件：`review.md` 每一項都有「重現」段落，第一行標了四種難度之一。

寫完執行 `code -r "<review.md 完整路徑>"` 開檔。回報兩份檔案的完整路徑，並提醒目前停在 PR 分支，切回原分支用 `git switch <原分支>`。

## 4. 給 PR 作者的留言

使用者挑好要留給作者的項目後才產生（例如「留 #2、#5」）。

- 只涵蓋使用者挑選的項目，沿用 `review.md` 的編號，方便使用者對照。
- 每則包含三項：問題說明、位置（`檔案:行號`）、一行重現。`無法手動重現` 的項目，一行重現改寫成一行確認方式。
- 語氣照 `hy0210:reply-pr-comment` 的「語氣」一節。
- 每則用 code block 分開列在對話中。

完成條件：每則留言都只有問題說明、位置、一行重現三項，且數量等於使用者挑選的項目數。

## 5. 發到 PR

只在使用者明確要求發到 PR 時執行。這個階段由 pr-explain-review 負責，不受 `hy0210:reply-pr-comment`「不貼到 PR」的規則限制。

1. 依使用者留下的項目，從 `#1` 開始重新編號。完成條件：編號從 `#1` 連續到最後一則。
2. 每則對應到 PR HEAD commit 的一行或一個範圍：
   - 用 `gh pr view <url> --json headRefOid` 取 HEAD SHA，和 `review.md` 開頭記錄的 SHA 比對；不同代表 PR 有新 commit，先走階段 6。
   - 每則設定 `path`、`line`（範圍再加 `start_line`）、`side: RIGHT`。
   - 從 `gh pr diff <url>` 該檔案的 hunk 標頭 `@@ -a,b +c,d @@` 確認行號落在 `c` 到 `c+d-1` 之間。

   完成條件：每則都有 `path`、`line`、`side`，且行號都在 PR diff 的 hunk 範圍內。
3. 把每則留言的 `path:line` 與內文列給使用者確認，並說明原因：已送出的 review 無法刪除，只能修改內文或折疊。完成條件：使用者確認全部內容。
4. 在工作資料夾寫入 `review-comments.json`，送出：
   ```json
   {
     "commit_id": "<HEAD SHA>",
     "event": "COMMENT",
     "body": "",
     "comments": [
       { "path": "src/a.ts", "line": 42, "side": "RIGHT", "body": "#1 …" },
       { "path": "src/b.vue", "start_line": 10, "line": 14, "side": "RIGHT", "body": "#2 …" }
     ]
   }
   ```
   ```
   gh api -X POST repos/{owner}/{repo}/pulls/{n}/reviews --input "<review-comments.json 完整路徑>"
   ```
   `comments[]` 一項一則，每則都是標在程式碼上的 inline review comment。API 回傳錯誤時，把錯誤訊息回報使用者並停在這一步。完成條件：API 回傳 review id。
5. 用 `gh api --paginate repos/{owner}/{repo}/pulls/{n}/comments` 取留言，篩出 `pull_request_review_id` 等於上一步 review id 的項目，逐則比對 `path`、`line`、內文。完成條件：數量與內容都和步驟 3 確認的一致；不一致的逐則回報。

## 6. PR 有新 commit

使用者說 PR 有更新、要重新檢查時執行。

1. 從 `review.md` 開頭取上次審查的 HEAD SHA（`<舊 HEAD>`）。依階段 2 步驟 1 檢查未 commit 的檔案，再執行 `gh pr checkout <url>` 拉最新 commit，並依階段 2 步驟 3 重算 merge-base。作者 force-push 導致 checkout 失敗時，回報並問使用者是否改用 `gh pr checkout <url> --force`。完成條件：`git rev-parse HEAD` 等於 `gh pr view <url> --json headRefOid` 的值。
2. 讀 `git diff <舊 HEAD>..HEAD`，掌握新 commit 改了什麼。
3. 舊的每一項回到新 HEAD 的程式碼重新查證，標為已解決或仍存在。完成條件：每個舊項目都有狀態。
4. 新變更以 `<舊 HEAD>` 為 base 呼叫 `hy0210:code-review-general`，其他參數同階段 3，但結果只回覆在對話，由步驟 5 寫入 `review.md`。新 commit 含合併 base 的 merge commit 時，改用新的 merge-base 為 base，審整份 PR。
5. `review.md` 整份重寫成最新狀態：仍存在與新增的項目重新編號，開頭註明這次審查的 HEAD SHA。已解決、仍存在、新增的差異只在對話中回報（附舊編號 → 新編號對照），不寫進檔案。完成條件：`review.md` 開頭的 SHA 等於目前 HEAD，且每一項都符合階段 3 的重現格式。
6. `explain.md` 中受新 commit 影響的段落一起更新。完成條件：新 commit 改到的每個檔案，`explain.md` 對應段落都已更新或確認不受影響。

兩份檔案都用 `code -r` 重新開啟。
