# Deployment Guidelines

This document defines the deployment standards for the application. All deployment scripts (e.g., Dockerfile) and CI/CD processes must adhere to the following guidelines.

## 1. Core Principles

- **Containerization Priority**: All applications must be deployed in Docker containers to ensure environment consistency.
- **Security First**: Minimize attack surfaces and never hardcode sensitive information into images.
- **Efficiency**: Images should be as small as possible, and build times should be minimized.

## 2. Dockerfile Best Practices

- **Base Image**:
    - Use `python:<version>-slim` as the base image to significantly reduce image size.

- **Multi-stage Builds**:
    - **Must** use multi-stage builds. One stage is for installing dependencies and building the project, while another stage copies only the necessary artifacts into a clean `slim` image. This effectively reduces the final image size.

- **Security**:
    - **Establish Non-root User**: Applications inside the container **must not** run as `root`. Create a dedicated non-root user.
      ```Dockerfile
      RUN groupadd -r appgroup && useradd -r -g appgroup appuser
      USER appuser
      ```
    - **Minimize Content**: Only copy files required for application execution into the final image, avoiding inclusion of source code, build tools, or temporary files.

- **Use `.dockerignore`**:
    - The project root **must** include a `.dockerignore` file.
    - Exclude `.git`, `.venv`, `__pycache__`, `*.pyc`, `*.md`, `dist/`, `build/`, and other unnecessary files and directories from the image.

- **Health Checks**:
    - It is recommended to include `HEALTHCHECK` instructions in the Dockerfile to allow the container engine to monitor the application's health status.

## 3. Configuration & Secrets Management

- **Environment Variables**:
    - All environment-related configurations (e.g., database connections, external service URLs) and secrets (e.g., API keys, passwords) **must** be injected via environment variables or secrets management tools (e.g., HashiCorp Vault, AWS Secrets Manager).
    - **Strictly Prohibited**: Hardcoding any sensitive information in the source code, Dockerfile, or version-controlled files.