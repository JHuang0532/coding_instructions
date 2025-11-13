# Programming Guidelines

This document provides unified guidelines for code writing, style, and type definitions, aiming to improve code consistency, readability, and ensure quality through automation tools.

## 1. Code Style & Quality

To ensure style consistency, we mandate the use of the following tools. All submitted code **must** pass these tool checks.

- **Code Formatter**: `black`
    - The project uniformly uses `black` for code formatting.
    - Configuration should be set in `pyproject.toml` to ensure all developers use the same rules.

- **Linter & Import Sorting**: `ruff`
    - Use `ruff` for fast code linting and import sorting.
    - `ruff` configuration should be written in `pyproject.toml`, and it is recommended to enable at least `pycodestyle (E, W)` and `Pyflakes (F)` rules.

- **Recommended `pyproject.toml` Configuration**:
  ```toml
  [tool.black]
  line-length = 88
  target-version = ['py311'] # Adjust according to your project's Python version

  [tool.ruff]
  line-length = 88
  select = ["F", "I", "S"] # E/W: pycodestyle, F: Pyflakes, I: isort
  ignore = ["E501"]

  [tool.ruff.isort]
  known_first_party = ["your_project_name"] # Replace "your_project_name" with your project name
  ```

## 2. Type Hinting & Data Structures

- **Static Type Checking**: `mypy`
    - All new code **must** include complete type hints.
    - Use `mypy` for static type checking.
    - **Recommended `pyproject.toml` Configuration**:
      ```toml
      [tool.mypy]
      python_version = "3.11" # Adjust according to your project's Python version
      warn_return_any = true
      ignore_missing_imports = true
      # For stricter checking, consider enabling the following settings
      # disallow_untyped_defs = true
      # disallow_any_unimported = true
      ```

- **Data Structure Definition**:
    - When defining dictionaries with fixed structure, prefer using `typing.TypedDict`.
    - When data structures require validation, conversion, or have complex logic, use `pydantic.BaseModel`.

## 3. Function & Module Design

- **Language**:
    - All code, variable naming, comments, and docstrings **must** be written in **English**.

- **Function Signatures**:
    - All public functions and methods **must** include complete parameter types and return type annotations.

- **Docstrings**:
    - Simple functions should at least include a one-line English docstring describing their functionality.
      ```python
      def add(a: int, b: int) -> int:
          """Adds two integers together."""
          return a + b
      ```
    - For functions with complex parameters, potential exceptions, or complex behavior, it is recommended to use **Google-style** docstrings.
