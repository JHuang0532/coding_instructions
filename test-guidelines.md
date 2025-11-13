# Testing Guidelines

This document aims to establish clear and consistent testing standards for the project to ensure code quality, facilitate CI/CD integration, and enable all developers (including AI) to follow the same practices.

## 1. Core Tooling & Principles

- **Testing Framework**: `pytest`
    - The project uniformly uses `pytest` as the testing framework.

- **Test Coverage**: `pytest-cov`
    - **Must** use `pytest-cov` to monitor test coverage.
    - Configuration should be set in `pyproject.toml`, and reasonable coverage targets (e.g., 80%) should be pursued.
    - **Recommended `pyproject.toml` Configuration**:
      ```toml
      [tool.pytest.ini_options]
      minversion = "6.0"
      addopts = "-ra -q"
      testpaths = [
          "tests",
      ]

      [tool.coverage.run]
      source = ["your_project_name"] # Replace "your_project_name" with your project name
      omit = ["*/__main__.py", "*/tests/*", "*/config/*"]

      [tool.coverage.report]
      fail_under = 80 # Set CI/CD to fail if coverage is below 80%
      show_missing = true
      ```

## 2. Test Structure & Naming

- **Directory Structure**:
    - All test code must be placed under the `tests/` directory at the root level.
    - Static resources required for testing (e.g., configuration files, input data) should be placed under the `tests/data/` directory.

- **Naming Conventions**:
    - Test files must follow the `test_*.py` naming format.
    - Test functions must start with `test_`, e.g., `def test_user_creation():`.

## 3. Writing Good Tests

- **Arrange-Act-Assert (AAA) Pattern**:
    - Every test function **should** follow the AAA pattern for clarity and readability.
      ```python
      def test_some_feature():
          # Arrange: Prepare objects, set up environment, and input data
          input_data = ...
          expected_output = ...

          # Act: Execute the code being tested
          result = my_function(input_data)

          # Assert: Verify the result matches expectations
          assert result == expected_output
      ```

- **Test Independence**:
    - Each test must be independent and executable in isolation.
    - **Strictly Prohibited**: Dependencies or assumptions about the execution order between tests.

- **Resource Cleanup**:
    - Any temporary files or states generated during testing should be cleaned up at the end of the test (e.g., using `fixture` `yield` or `tmp_path`).

## 4. Handling Dependencies

- **Using Fixtures**:
    - For reusable test settings (e.g., database connections, object instances), prefer using `pytest`'s `fixtures`.
    - Fixtures help simplify setup (Arrange) and improve code reusability.

- **Mocking**:
    - In **unit tests**, all calls to external services (e.g., HTTP API, database, file system) **must** be mocked.
    - Recommended to use `unittest.mock` (Python built-in) combined with `pytest`.
    - **Example**:
      ```python
      from unittest.mock import patch

      def test_user_fetches_data_from_api():
          # Arrange
          mock_api_response = {"id": 1, "name": "Test User"}
          
          # Act
          with patch("your_project.services.api.get") as mock_get:
              mock_get.return_value.json.return_value = mock_api_response
              
              user = get_user_from_api(1) # Assume this function internally calls api.get

          # Assert
          assert user.name == "Test User"
          mock_get.assert_called_once_with("/users/1")
      ```