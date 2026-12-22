# claude-skills 專案規則

## Commit 與 Push

- 不擅自 commit。
- 使用者要求 commit and push 時，直接執行 commit 與 push，不再詢問確認。
- 目前在 `main` 時，先開 feature 分支再 commit；`main` 受 hook 保護，直接 commit 會被擋。
- push 後直接用 `mesh:create-pr` 開 PR，不再詢問確認。

## 版號

每次更新 plugin 內容後，同步調整以下兩處的 `"version"`，兩處版號保持一致：

- `.claude-plugin/marketplace.json` 中對應 plugin 的 `version`
- `plugins/<plugin>/.claude-plugin/plugin.json` 的 `version`

依 semver 調整：新增 skill 或流程升 minor，修正既有內容升 patch。
