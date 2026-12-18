# claude-skills

hy0210 的個人 Claude Code skill，打包成單一 plugin `hy0210`。

## 安裝

```
/plugin marketplace add hy0210/claude-skills
/plugin install hy0210@claude-skills
```

建議開啟自動更新：`/plugin` → Marketplaces → `claude-skills` → Enable auto-update。

## 包含的 Skills

| 指令 | 說明 |
|------|------|
| `/hy0210:figma-link-guard` | Figma 連結安全守則 |
| `/hy0210:code-review-general` | code review：先確認範圍，逐項確認後統一修改 |
| `/hy0210:simplify-general` | 精簡程式碼：先列出要改什麼，同意後才修改 |
| `/hy0210:implement-issue` | 依 issue 實作的完整流程（需 OpenSpec） |
| `/hy0210:implement-issue-with-test` | TDD 版 issue 實作流程（需 OpenSpec） |
| `/hy0210:finalize-issue` | 實作完成後的收尾：精簡 → code review → OpenSpec 歸檔，每階段 commit |
| `/hy0210:plan-feature-mattpocock` | PM 需求 + Figma → 釐清需求 → spec issue → 拆 ticket，PM 回覆後同步更新 issue |
| `/hy0210:coderabbit-review-triage` | CodeRabbit review 建議分析 |
| `/hy0210:reply-pr-comment` | 擬 PR 留言回覆草稿：語氣平實，不自動貼上 |
| `/hy0210:pr-explain-review` | 審別人的 PR：先不切分支解釋變更與驗證步驟 → 同意後切分支 → code review，結果寫成暫存 md 並自動開啟 |

## 更新流程

1. 修改 `plugins/hy0210/skills/<skill>/` 內的檔案
2. 同步提高 `plugins/hy0210/.claude-plugin/plugin.json` 與 `.claude-plugin/marketplace.json` 的 `version`
3. commit 並 push，已開啟自動更新的環境會在下次啟動時取得新版

## 結構

```
.claude-plugin/marketplace.json
plugins/hy0210/
├── .claude-plugin/plugin.json
└── skills/<skill>/SKILL.md
```
