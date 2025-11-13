# 套件與工具選用規範 (Package & Tooling Guidelines)

本文件旨在規範專案中針對特定功能所應選用的技術套件，並提供建議的最佳實踐。

## 1. Web 框架 (Web Framework)

- **選用套件**: `FastAPI`
- **核心實踐**:
    - 應使用 `lifespan` 事件處理器來管理應用程式的啟動與關閉邏輯。
    - **範例**:
      ```python
      from contextlib import asynccontextmanager
      from fastapi import FastAPI
      import logging

      # 假設 loguru 已在其他模組中設定好
      logger = logging.getLogger("uvicorn.access")

      @asynccontextmanager
      async def lifespan(app: FastAPI):
          # 應用程式啟動時執行的程式碼
          logger.info("Application startup...")
          # --- 在此處加入資料庫連線、初始化快取等邏輯 ---
          yield
          # 應用程式關閉時執行的程式碼
          # --- 在此處加入資源釋放、連線關閉等邏輯 ---
          logger.info("Application shutdown...")

      app = FastAPI(lifespan=lifespan)
      ```

## 2. 日誌 (Logging)

- **選用套件**: `Loguru`
- **核心實踐**:
    - 應建立一個中央設定檔或模組來統一管理 Loguru 的設定，確保全專案日誌行為一致。
    - 設定應包含日誌格式、檔案輪替 (rotation) 和保留 (retention) 策略。
    - **建議設定範例**:
      ```python
      # in a central config file, e.g., config/logging.py
      import sys
      from loguru import logger

      def setup_logging():
          """
          Configures the Loguru logger for the application.
          Removes default handlers and adds a new one with specified format and policies.
          """
          logger.remove() # 移除預設 handler，避免重複輸出
          
          # 主日誌，記錄到檔案
          logger.add(
              "logs/{time:YYYYMMDD}.log",
              level="DEBUG",  # 記錄 DEBUG 及以上級別
              format="{time:YYYY-MM-DD HH:mm:ss.SSS} | {level: <8} | {name}:{function}:{line} - {message}",
              rotation="2 MB",
              retention="7 days",
              enqueue=True,   # 讓日誌寫入非同步，避免阻塞
              backtrace=True,
              diagnose=True,
              encoding="utf-8"
          )
          
          logger.info("Logger configured successfully.")

      # 在應用程式啟動時呼叫 setup_logging()
      ```

## 3. 資料庫 ORM (Database ORM)

- **選用套件**: `Peewee`
- **核心實踐**:
    - 使用 `DatabaseProxy` 來延遲資料庫的初始化，直到連線資訊被載入。
    - **嚴禁**將資料庫連線資訊硬編碼，應從環境變數讀取。
    - **建議設定範例**:
      ```python
      import os
      from peewee import Model, PostgresqlDatabase, DatabaseProxy

      # 1. 使用 DatabaseProxy 作為一個 placeholder
      database_proxy = DatabaseProxy()

      class BaseModel(Model):
          class Meta:
              database = database_proxy

      # 2. 在應用程式啟動時，從環境變數讀取設定並初始化
      def initialize_database():
          """
          Initializes the database connection using environment variables.
          """
          db_name = os.environ.get("DB_NAME")
          db_user = os.environ.get("DB_USER")
          db_pass = os.environ.get("DB_PASS")
          db_host = os.environ.get("DB_HOST", "localhost")
          db_port = int(os.environ.get("DB_PORT", 5432))

          if not all([db_name, db_user, db_pass]):
              raise ValueError("Missing database connection environment variables.")

          db = PostgresqlDatabase(
              db_name,
              user=db_user,
              password=db_pass,
              host=db_host,
              port=db_port
          )
          database_proxy.initialize(db)
          
      # 3. 在 FastAPI 的 lifespan 或應用程式啟動時呼叫
      # initialize_database()
      # 之後，所有繼承自 BaseModel 的模型即可正常使用
      ```