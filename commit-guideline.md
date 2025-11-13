# Commit 提交規範 (Commit Guidelines)

為建立清晰、可讀的 Git 提交歷史，並為自動化變更日誌 (Changelog) 的生成奠定基礎，本專案所有 Git Commit 訊息都應遵循 [Conventional Commits](https://www.conventionalcommits.org/) 規範。

## 基本格式

Commit 訊息應遵循以下結構：

```
<type>[optional scope]: <description>
```

## Type (類型)

`type` 必須是以下之一：

- **feat**: 新增功能 (feature)。
- **fix**: 修復 bug。
- **docs**: 只修改文件 (documentation)。
- **style**: 不影響程式碼運行的變動 (空格、格式等)。
- **refactor**: 重構程式碼，既不是新增功能，也不是修復 bug。
- **test**: 新增或修改現有的測試。
- **chore**: 建置流程、輔助工具的變動。

## 範例

- **修復 bug**:
  ```
  fix: correct user login validation logic
  ```

- **新增功能**:
  ```
  feat(api): add endpoint for user profile retrieval
  ```

- **標示重大變更 (Breaking Change)**:
  在 `type` 或 `footer` 加上 `!` 或 `BREAKING CHANGE:`。
  ```
  feat!: remove deprecated `getUser` endpoint
  ```
