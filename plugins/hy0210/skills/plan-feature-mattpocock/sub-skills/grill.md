# Sub-Skill: Grill

> 由 `plan-feature-mattpocock` 主 skill 在步驟 2 載入（前一步為 `intake.md`）。完成後回到主 skill：有「待確認」題目時載入 `questionnaire.md`，沒有則載入 `spec.md`。

## 目的
逐輪釐清需求決策，把結果記錄到 `decisions.md`。

---

## 1. 載入 grilling

用 Skill 工具載入 `mattpocock-skills:grilling`。第一輪問題從 `intake.md` 的不一致清單開始。

---

## 2. 提問格式

- 每輪把當下可問的問題**全部列出**，每題編號並附上建議答案。
- **先查事實再提問**：答案取決於套件或技術能力的題目（例如「縮排」該怎麼做），先查清楚套件內建什麼、要自己做什麼，再把選項連同這些事實一起給使用者決定。不要讓使用者回「這要看套件能做什麼」。

---

## 3. 處理使用者的回答

| 回答類型 | 處理 |
|----------|------|
| 直接決定 | 記入 `decisions.md` 的「決策」 |
| 「維持現況」 | 記入「Out of Scope」 |
| 「待確認」 | 記入「待確認」，交給步驟 3 |

需要後端配合的事項不要自己做，記入「需後端提供」。

每輪結束後更新 `decisions.md`，再依新決策列出下一輪問題，直到沒有可問的問題。

---

## 4. 結束確認

向使用者列出 `decisions.md` 的完整內容，確認無誤。

## 完成條件
- 沒有尚未提問的問題
- `decisions.md` 已包含決策、Out of Scope、待確認、需後端提供
- 使用者確認內容無誤

接著：
- 「待確認」有題目 → 載入 `sub-skills/questionnaire.md`
- 「待確認」為空 → 載入 `sub-skills/spec.md`
