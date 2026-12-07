# Sub-Skill: Questionnaire

> 由 `plan-feature-mattpocock` 主 skill 在步驟 3 載入，僅在 `grill.md` 收集到「待確認」題目時執行。完成後回到主 skill，繼續載入 `spec.md`。

## 目的
把 `decisions.md` 的「待確認」題目整理成問 PM 的問卷，直接列在對話中，讓使用者複製轉給 PM。不寫檔。

## 題目規則
- 收件人是 PM：只問規格決策，不談技術細節（套件、元件、API 名稱都不出現）。
- 每題附上「為什麼要問」和 A／B／C 選項。
- 「待確認」的每一題都要被涵蓋，重要的排前面。

## 完成條件
- 問卷已列在對話中，涵蓋所有「待確認」題目
- 使用者確認問卷內容

接著載入 `sub-skills/spec.md`。PM 尚未回覆不影響開 spec：未決事項寫進 spec 的 Further Notes，PM 回覆後用 `sync.md` 更新。
