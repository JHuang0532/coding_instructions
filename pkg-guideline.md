# Package & Tooling Guidelines

This document aims to standardize the selection of technical packages for specific functionalities in the project and provide recommended best practices.

## 1. Web Framework

- **Recommended Package**: `FastAPI`
- **Core Implementation**:
    - Use the `lifespan` event handler to manage the application's startup and shutdown lifecycle.
    - **Example**:
      ```python
      from contextlib import asynccontextmanager
      from fastapi import FastAPI
      import logging

      # Assume loguru is configured elsewhere
      logger = logging.getLogger("uvicorn.access")

      @asynccontextmanager
      async def lifespan(app: FastAPI):
          # Code to execute during application startup
          logger.info("Application startup...")
          # --- Add database connections, initializations, etc. here ---
          yield
          # Code to execute during application shutdown
          # --- Add resource cleanup, connection closures, etc. here ---
          logger.info("Application shutdown...")

      app = FastAPI(lifespan=lifespan)
      ```

## 2. Logging

- **Recommended Package**: `Loguru`
- **Core Implementation**:
    - Establish a central configuration file or module to manage Loguru settings, ensuring consistent logging behavior across the project.
    - The configuration should include log format, file rotation, and retention policies.
    - **Recommended Configuration Example**:
      ```python
      # in a central config file, e.g., config/logging.py
      import sys
      from loguru import logger

      def setup_logging():
          """
          Configures the Loguru logger for the application.
          Removes default handlers and adds a new one with specified format and policies.
          """
          logger.remove() # Remove default handler to avoid duplicate output
          
          # Main log file
          logger.add(
              "logs/{time:YYYYMMDD}.log",
              level="DEBUG",  # Record DEBUG and above levels
              format="{time:YYYY-MM-DD HH:mm:ss.SSS} | {level: <8} | {name}:{function}:{line} - {message}",
              rotation="2 MB",
              retention="7 days",
              enqueue=True,   # Enable asynchronous logging to avoid blocking
              backtrace=True,
              diagnose=True,
          )
````