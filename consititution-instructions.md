# Project Constitution

This document provides clear development guidelines for AI collaborators (e.g., GitHub Copilot) to ensure code quality, consistency, and project structure alignment. All development work must strictly adhere to this document and other related guidelines.

## 1. Environment & Package Management

- **Virtual Environment**:
    - The project uses `poetry` with `uv` for package management.
    - **All** development, testing, installation, and execution operations must be performed within the `.venv` virtual environment managed by Poetry.
    - For installing new packages during development or testing, use the unified command `poetry add/remove {package}`.

- **Commands**:
    - Frequently used commands, such as starting services or running tests, should be defined in `[tool.poetry.scripts]` in `pyproject.toml` to simplify workflows.

## 2. Code Style & Quality

- **Formatting & Linting**:
    - The project uses `black` for unified code formatting.
    - `ruff` is used for code linting and import sorting.

- **Detailed Configuration**:
    - For specific tool settings (e.g., configurations in `pyproject.toml`) and usage instructions, refer to the [Programming Guidelines](program-guidelines.md).

## 3. Related Guidelines

Before starting development, please thoroughly review all related guidelines:

- [Package & Tooling Guidelines](pkg-guideline.md)
  - Defines the technical packages and recommended implementations for the project.
- [Programming Guidelines](program-guidelines.md)
  - Specifies code style, formatting, and quality check tools.
- [Testing Guidelines](test-guidelines.md)
  - Explains testing frameworks, structures, and mocking standards.
- [Deployment Guidelines](deploy-guidelines.md)
  - Includes Dockerfile best practices and environment setup.
- [Commit Guidelines](commit-guideline.md)
  - Defines the format and conventions for Git commit messages.