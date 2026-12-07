# Sub-Skill: Sync

> 由 `plan-feature-mattpocock` 主 skill 在步驟 6 載入，可在任何時間點單獨觸發、可重複執行。完成後回到主 skill，等使用者帶來下一次 PM 回覆。

## 目的
PM 回覆或改口時，把新答案同步到已開的 spec issue 與 ticket。

---

## 1. 確認本機副本與線上一致

1. 找到 scratchpad 的 `plan-feature/<feature-slug>/`。找不到（例如換了 session）就停下來問使用者，不要自行重建。
2. 對 `issue-map.md` 裡的每個 issue 執行 `gh issue view <number> --json body --jq .body`，和本機副本比對。
3. 有任何不一致（issue 被別人改過）→ 停下來，列出差異，等使用者決定以哪份為準。

---

## 2. 輸出對照表

逐條比對 PM 新回答與 spec、每張 ticket：

| 決策 | Issue | 段落 | 目前內容 | 相同／相反／新增 | 改成 |
|------|-------|------|----------|------------------|------|

同時找出新回答帶來的連帶影響。例如原本寫「截斷舊資料」，PM 改成保留，驗收條件就要補「載入時不得截斷」。

規則：
- PM 連續改口時，以**最新**的回答為準，並撤回因舊答案而提出的問題。
- 新回答若讓 ticket 拆分或依賴關係改變，列出來讓使用者決定，不要自行增減 ticket。
- 有疑點先問，問完再改。

---

## 3. 更新

使用者確認對照表後，對每個要改的 issue：

1. 先修改 scratchpad 的本機副本（`spec.md` 或 `tickets/*.md`），同步更新 `decisions.md`。
2. 更新線上 issue：
   ```bash
   gh issue edit <number> --repo <owner>/<repo> --body-file <本機副本>
   ```
3. 用關鍵字 grep 確認改動已生效：
   ```bash
   gh issue view <number> --repo <owner>/<repo> --json body --jq .body | grep -n "<關鍵字>"
   ```

## 完成條件
- 對照表上的每一項都已更新到本機副本與線上 issue
- grep 確認所有改動已生效
- 向使用者回報更新了哪些 issue、哪些段落

本次同步到此結束。PM 再有新回覆時，重新載入 `sub-skills/sync.md`。
