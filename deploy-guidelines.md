# 部署規範 (Deployment Guidelines)

本文件定義了應用程式的部署標準。所有部署腳本（如 Dockerfile）和 CI/CD 流程都應遵循以下規範。

## 1. 核心原則 (Core Principles)

- **容器化優先**: 所有應用程式都應以 Docker 容器的形式進行部署，以確保環境一致性。
- **安全第一**: 最小化攻擊面，絕不將敏感資訊寫入映像中。
- **效率**: 映像應盡可能小，建置速度應盡可能快。

## 2. Dockerfile 最佳實踐 (Dockerfile Best Practices)

- **基礎映像 (Base Image)**:
    - 應選用 `python:<version>-slim` 作為基礎映像，以大幅減少映像體積。

- **多階段建置 (Multi-stage Builds)**:
    - **必須**使用多階段建置。一個階段用於安裝依賴和建置專案，另一個階段僅複製必要的產出物到一個乾淨的 `slim` 映像中。這能有效減少最終映像的大小。

- **安全性 (Security)**:
    - **建立非 root 使用者**: 容器內的應用程式**禁止**以 `root` 權限執行。應建立一個專用的非 root 使用者。
      ```Dockerfile
      RUN groupadd -r appgroup && useradd -r -g appgroup appuser
      USER appuser
      ```
    - **最小化內容**: 只複製應用程式執行所需的檔案到最終映像中，避免包含原始碼、建置工具或暫存檔。

- **使用 `.dockerignore`**:
    - 專案根目錄下**必須**包含 `.dockerignore` 檔案。
    - 應排除 `.git`, `.venv`, `__pycache__`, `*.pyc`, `*.md`, `dist/`, `build/` 等不應包含在映像中的檔案和目錄。

- **健康檢查 (Health Checks)**:
    - 建議在 Dockerfile 中加入 `HEALTHCHECK` 指令，讓容器引擎能監控應用程式的健康狀態。

## 3. 設定與密鑰管理 (Configuration & Secrets)

- **環境變數**:
    - 所有環境相關的設定（如資料庫連線、外部服務 URL）和密鑰（API Keys, Passwords）**必須**透過環境變數或 Secrets Management 工具（如 HashiCorp Vault, AWS Secrets Manager）注入。
    - **嚴禁**將任何敏感資訊硬編碼 (hard-code) 在程式碼、Dockerfile 或版本控制的任何檔案中。