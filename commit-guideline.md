# Commit Guidelines

To establish a clear and readable Git commit history and provide a solid foundation for generating automated changelogs, all Git commit messages in this project must follow the [Conventional Commits](https://www.conventionalcommits.org/) specification.

## Basic Format

Commit messages must follow the structure below:

```
<type>[optional scope]: <description>
```

## Type

The `type` must be one of the following:

- **feat**: Adds a new feature.
- **fix**: Fixes a bug.
- **docs**: Documentation-only changes.
- **style**: Changes that do not affect the code's behavior (e.g., formatting, whitespace).
- **refactor**: Code changes that neither add a feature nor fix a bug.
- **test**: Adds or modifies existing tests.
- **chore**: Changes to build processes, auxiliary tools, or libraries.

## Examples

- **Bug Fix**:
  ```
  fix: correct user login validation logic
  ```

- **New Feature**:
  ```
  feat(api): add endpoint for user profile retrieval
  ```

- **Breaking Change**:
  Indicate breaking changes by adding `!` to the `type` or including `BREAKING CHANGE:` in the footer.
  ```
  feat!: remove deprecated `getUser` endpoint
  ```
