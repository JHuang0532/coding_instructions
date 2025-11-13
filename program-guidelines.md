# 程式設計規範 (Programming Guidelines)

本文件提供程式撰寫、風格、型別定義的統一規範，旨在提升程式碼的一致性、可讀性，並利用自動化工具確保品質。

## 1. 程式碼風格與品質 (Code Style & Quality)

為確保風格一致，我們強制使用以下工具。所有提交的程式碼都**必須**通過這些工具的檢查。

- **程式碼格式化 (Formatter)**: `black`
    - 專案統一使用 `black` 進行程式碼格式化。
    - 應在 `pyproject.toml` 中設定，以確保所有開發者使用相同規則。

- **Linter 與導入排序**: `ruff`
    - 使用 `ruff` 進行快速的程式碼 linting 和 import 排序。
    - `ruff` 的設定應寫在 `pyproject.toml` 中，並建議至少啟用 `pycodestyle (E, W)` 和 `Pyflakes (F)` 規則。

- **建議的 `pyproject.toml` 設定**:
  ```toml
  [tool.black]
  line-length = 88
  target-version = ['py311'] # 根據你的專案 Python 版本調整

  [tool.ruff]
  line-length = 88
  select = ["F", "I", "S"] # E/W: pycodestyle, F: Pyflakes, I: isort
  ignore = ["E501"]

  [tool.ruff.isort]
  known_first_party = ["your_project_name"] # 將 "your_project_name" 換成你的專案名稱
  ```

## 2. 型別提示與資料結構 (Type Hinting & Data Structures)

- **靜態型別檢查 (Static Type Checking)**: `mypy`
    - 所有新程式碼都**必須**包含完整的型別提示。
    - 使用 `mypy` 進行靜態型別檢查。
    - **建議的 `pyproject.toml` 設定**:
      ```toml
      [tool.mypy]
      python_version = "3.11" # 根據你的專案 Python 版本調整
      warn_return_any = true
      ignore_missing_imports = true
      # 為了更嚴格的檢查，可以考慮啟用以下設定
      # disallow_untyped_defs = true
      # disallow_any_unimported = true
      ```

- **資料結構定義**:
    - 當定義固定結構的字典時，應優先使用 `typing.TypedDict`。
    - 當資料結構需要驗證、轉換或有複雜邏輯時，應使用 `pydantic.BaseModel`。

## 3. 函式與模組設計 (Function & Module Design)

- **語言**:
    - 所有程式碼、變數命名、註解和 docstrings **必須**使用**英文**撰寫。

- **函式簽章 (Function Signatures)**:
    - 所有公開 (public) 的函式和方法都**必須**包含完整的參數型別和返回型別註記。

- **文件字串 (Docstrings)**:
    - 簡單的函式應至少包含一行英文 docstring 說明其功能。
      ```python
      def add(a: int, b: int) -> int:
          """Adds two integers together."""
          return a + b
      ```
    - 對於具有複雜參數、可能引發異常或行為較複雜的函式，建議採用 **Google 風格**的 docstring。
