# Sub-Skill: Intake

> 由 `plan-feature-mattpocock` 主 skill 在步驟 1 載入。完成後回到主 skill，繼續載入 `grill.md`。

## 目的
在提任何問題之前，先從 Figma 與現有程式碼建立事實基礎。有 Figma 時，下方 1、2 兩項**同時進行**：先派出 Explore subagent，再處理 Figma。沒有 Figma 時略過第 2 節。

---

## 1. 派 Explore subagent 調查現有程式碼

用 Agent 工具派一個 Explore subagent（breadth：very thorough），附上 PM 需求文字，請它回報：

- 功能在程式碼裡的名稱（可能和 UI 名稱不同，例如通知 = placard）
- 前台、後台、後端 API 與資料欄位
- 實際技術棧：讀 `package.json`，不要假設
- 現有的驗證規則和互動行為
- 有沒有相關套件（含版本）
- 測試設置（測試框架、環境、是否有 component test）
- 詞彙表（`CONTEXT.md` 等）和 ADR

提醒 subagent：可以讀 `backend/`，但不能修改任何檔案。

---

## 2. 讀取 Figma（有 Figma 連結時）

先用 Skill 工具載入 `hy0210:figma-link-guard`，依其規則開啟所有 Figma 連結。

本步驟**不需要嚴格樣式**：`get_metadata` 回傳過大時，走 `figma-link-guard` 規則 2 的「不需嚴格樣式」路徑，改用 `get_screenshot` 輔助判斷，不需要停下來。

### 2.1 Figma 畫面清單
從 metadata 用腳本（寫在 scratchpad）取出 section 底下的頂層 frame 名稱與 node id，整理成表格寫入 `figma-screens.md`：

| 畫面名稱 | node id | URL |
|----------|---------|-----|

URL 格式：`https://www.figma.com/design/<fileKey>/<fileName>?node-id=<node id，冒號換成 ->`。步驟 5 每張 ticket 都會引用這張表。

### 2.2 文字比對
從 metadata 取出所有文字節點，和 PM 文字、Explore 回報的程式碼現況比對，找出不一致的地方。例如：
- Figma 工具列沒有 PM 寫的「縮排」按鈕
- Figma 按鈕文字是「完成」，程式碼寫「發布」
- Figma 範例資料暗示既有資料格式

---

## 3. 彙整給使用者

Explore subagent 回報後，比對 PM 文字與程式碼現況（有 Figma 時再加上 2.2 的結果），列出不一致清單，作為步驟 2 第一輪的問題。

向使用者輸出：
- Figma 畫面清單（有 Figma 時）
- 程式碼現況摘要（功能名稱、前後台、API、技術棧、測試設置、相關套件）
- 不一致清單

請使用者確認事實基礎無誤。

## 完成條件
- 有 Figma 時，`figma-screens.md` 已建立
- 程式碼現況已調查完畢
- 不一致清單已列出
- 使用者確認可以進入釐清階段

接著載入 `sub-skills/grill.md`，把不一致清單當作第一輪問題。
