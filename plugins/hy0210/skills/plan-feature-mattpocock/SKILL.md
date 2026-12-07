---
name: plan-feature-mattpocock
description: "把 PM 的需求文字（可附 Figma 連結）整理成 spec issue，再拆成可獨立驗收的 sub-issue ticket：讀 Figma 與現有程式碼、逐輪釐清需求、必要時列出問 PM 的問卷、開 spec issue、拆 ticket，並在 PM 之後回覆時同步更新已開的 issue。只在使用者明確呼叫本 skill 時使用。"
argument-hint: <PM 需求文字> [Figma 連結（零或多個）]
---

# Plan Feature

把「PM 需求文字 + Figma」整理成 GitHub 上的 spec issue 與 ticket，作為實作（`implement-issue` 系列）之前的前置流程。沒有 Figma 的需求也適用，相關步驟會略過。

## 流程總覽

| 步驟 | Sub-Skill | 包裝的既有 skill | 目的 |
|------|-----------|------------------|------|
| 1 | `sub-skills/intake.md` | `hy0210:figma-link-guard`（有 Figma 時） | 平行讀 Figma 和現有程式碼，建立事實基礎 |
| 2 | `sub-skills/grill.md` | `mattpocock-skills:grilling` | 逐輪釐清決策 |
| 3 | `sub-skills/questionnaire.md`（條件式） | 無 | 把「待確認」的題目整理成問 PM 的問卷，列在對話中 |
| 4 | `sub-skills/spec.md` | `mattpocock-skills:to-spec` | 產出 spec，確認後開成 GitHub issue |
| 5 | `sub-skills/tickets.md` | `mattpocock-skills:to-tickets` | 拆成 sub-issue ticket，有 Figma 時每張附畫面連結 |
| 6 | `sub-skills/sync.md`（可重複） | 無 | PM 回覆或改口時，同步更新已開的 issue |

- 步驟 3 只在步驟 2 收集到「待確認」題目時執行，否則從步驟 2 直接進步驟 4。
- 步驟 6 可在任何時間點單獨觸發（PM 回覆可能在步驟 4、5 之後才到）。單獨觸發時直接讀取 `sub-skills/sync.md`。

## 開始前

1. 確認輸入：PM 需求文字（必要）、PM 定義的 issue 編號（必要，例如 `W1106`）、Figma 連結（選填）。缺需求文字或 issue 編號就詢問使用者，不要自行推測編號。沒有 Figma 連結時，問一次「這個需求沒有設計稿，對嗎？」，確認後以無 Figma 模式進行。
2. 在 scratchpad 建立工作資料夾 `plan-feature/<feature-slug>/`，slug 和使用者確認。後續各步驟的產出都放這裡，**不寫進 repo**：

   | 檔案 | 產生於 |
   |------|--------|
   | `figma-screens.md`（有 Figma 時） | 步驟 1 |
   | `decisions.md`（決策、Out of Scope、待確認、需後端提供） | 步驟 2 |
   | `spec.md` | 步驟 4 |
   | `tickets/<NN>-<slug>.md`、`issue-map.md`（本機檔 ↔ issue number／id） | 步驟 5 |

3. 讀取 `sub-skills/intake.md` 開始步驟 1。

## 呼叫 mattpocock skill 的方式

`to-spec`、`to-tickets` 設有 `disable-model-invocation`，無法用 Skill 工具呼叫。改用 Glob 找到該 skill 的 `SKILL.md`（`~/.claude/plugins/cache/**/mattpocock-skills/**/skills/**/<skill 名稱>/SKILL.md`，有多個版本時取最新），讀取後依其流程執行。`grilling` 沒有此限制，直接用 Skill 工具呼叫。

被包裝的 skill 與本 skill 的規則衝突時，**以本 skill 與 sub-skill 的規則為準**（例如寫檔位置、發布前要先確認）。

## 每步銜接原則

- 每步完成、**使用者確認後**才進下一步；完成後主動讀取下一個 sub-skill 檔案再繼續。
- 任何一步遇到阻礙就停下來問，不可自行推測繼續。例如：Figma MCP 失敗、Figma 內容和描述不符、issue 被他人修改過、`gh` 指令失敗。
- 不 commit、不建分支、不改程式碼、不改詞彙表 `CONTEXT.md` 與 ADR。
- 可以讀 `backend/`，但絕對不能修改。需要後端配合的事項整理成「需後端提供」清單。
- 開 issue、編輯 issue 之前都要先經過使用者確認。

## 終止條件

步驟 5 的 ticket 發布並驗證完成後，本 skill 結束，輸出 spec issue 與各 ticket 的連結。之後若使用者帶來 PM 的新回答，再單獨執行步驟 6。
