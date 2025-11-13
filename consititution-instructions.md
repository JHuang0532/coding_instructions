# 專案核心準則 (Project Constitution)

本文件為 AI 協作者（例如 GitHub Copilot）提供明確的開發準則，以確保程式碼品質、風格和專案結構的一致性。所有開發工作都應嚴格遵守本文件及其他相關規範。

## 1. 環境與套件管理 (Environment & Package Management)

- **虛擬環境**:
    - 專案使用 `poetry` 搭配 `uv` 進行套件管理。
    - **所有**開發、測試、安裝與執行等操作，都必須在由 Poetry 管理的 `.venv` 虛擬環境中進行。
    - 於開發、測試中安裝的新套件，都統一用 `poetry add/remove {package}` 指令統一添加管理。

- **指令稿**:
    - 應在 `pyproject.toml` 的 `[tool.poetry.scripts]` 中定義常用指令，例如啟動服務、執行測試等，以簡化工作流程。

## 2. 程式碼風格與品質 (Code Style & Quality)

- **格式化與 Linting**:
    - 本專案使用 `black` 進行統一的程式碼格式化。
    - 使用 `ruff` 進行程式碼 Linting 和導入排序。

- **詳細設定**:
    - 所有相關工具的具體設定（例如 `pyproject.toml` 中的配置）和使用說明，請參閱 [程式設計規範 (program-guidelines.md)](program-guidelines.md)。

## 3. 相關規範文件 (Related Guidelines)

在開始開發前，請務必詳閱以下所有相關規範：

- [套件與工具規範 (pkg-guideline.md)](pkg-guideline.md)
  - 規範專案應選用的技術套件與建議實踐。
- [程式設計規範 (program-guidelines.md)](program-guidelines.md)
  - 定義程式碼風格、格式化與品質檢查工具。
- [測試規範 (test-guidelines.md)](test-guidelines.md)
  - 說明測試框架、結構與 Mocking 的標準。
- [部署規範 (deploy-guidelines.md)](deploy-guidelines.md)
  - 包含 Dockerfile 最佳實踐與環境設定。
- [Commit 提交規範 (commit-guideline.md)](commit-guideline.md)
  - 定義 Git Commit 訊息的格式與慣例。