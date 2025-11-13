# 測試規範 (Testing Guidelines)

本文件旨在為專案建立一套清晰、一致的測試標準，以確保程式碼品質、方便 CI/CD 整合，並讓所有開發者（包括 AI）遵循相同的實踐。

## 1. 核心工具與原則 (Core Tooling & Principles)

- **測試框架**: `pytest`
    - 專案統一使用 `pytest` 作為測試框架。

- **測試覆蓋率 (Test Coverage)**: `pytest-cov`
    - **必須**使用 `pytest-cov` 來監控測試覆蓋率。
    - 應在 `pyproject.toml` 中設定，並追求合理的覆蓋率目標（例如，80%）。
    - **建議的 `pyproject.toml` 設定**:
      ```toml
      [tool.pytest.ini_options]
      minversion = "6.0"
      addopts = "-ra -q"
      testpaths = [
          "tests",
      ]

      [tool.coverage.run]
      source = ["your_project_name"] # 將 "your_project_name" 換成你的專案名稱
      omit = ["*/__main__.py", "*/tests/*", "*/config/*"]

      [tool.coverage.report]
      fail_under = 80 # 設定覆蓋率未達 80% 時，CI/CD 應失敗
      show_missing = true
      ```

## 2. 測試結構與命名 (Test Structure & Naming)

- **目錄結構**:
    - 所有測試程式碼都必須放在根目錄的 `tests/` 資料夾下。
    - 測試所需的靜態資源（例如，測試用的設定檔、輸入資料）應放在 `tests/data/` 目錄下。

- **命名慣例**:
    - 測試檔案的命名必須遵循 `test_*.py` 格式。
    - 測試函式的命名必須以 `test_` 開頭，例如 `def test_user_creation():`。

## 3. 撰寫優質測試 (Writing Good Tests)

- **Arrange-Act-Assert (AAA) 模式**:
    - 每個測試函式都**應該**遵循 AAA 模式，使結構清晰易讀。
      ```python
      def test_some_feature():
          # Arrange: 準備物件、設定環境和輸入資料
          input_data = ...
          expected_output = ...

          # Act: 執行被測試的程式碼
          result = my_function(input_data)

          # Assert: 驗證結果是否符合預期
          assert result == expected_output
      ```

- **測試獨立性 (Test Independence)**:
    - 每個測試都必須是獨立的、可單獨執行的。
    - **嚴禁**測試之間存在依賴關係或執行順序假設。

- **資源清理**:
    - 測試過程中若產生任何暫存檔案或狀態，應在測試結束時（例如使用 `fixture` 的 `yield` 或 `tmp_path`）進行清理。

## 4. 處理依賴與外部服務 (Handling Dependencies)

- **使用 Fixtures**:
    - 對於可重複使用的測試設定（如資料庫連線、物件實例），應優先使用 `pytest` 的 `fixtures`。
    - Fixtures 有助於簡化設定（Arrange）階段，並提高測試程式碼的重用性。

- **模擬 (Mocking)**:
    - 在**單元測試 (Unit Tests)** 中，所有對外部服務的呼叫（如 HTTP API、資料庫、檔案系統）都**必須**被模擬 (Mock)。
    - 建議使用 `unittest.mock`（Python 內建）搭配 `pytest`。
    - **範例**:
      ```python
      from unittest.mock import patch

      def test_user_fetches_data_from_api():
          # Arrange
          mock_api_response = {"id": 1, "name": "Test User"}
          
          # Act
          with patch("your_project.services.api.get") as mock_get:
              mock_get.return_value.json.return_value = mock_api_response
              
              user = get_user_from_api(1) # 假設此函式內部呼叫了 api.get

          # Assert
          assert user.name == "Test User"
          mock_get.assert_called_once_with("/users/1")
      ```