# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 常用指令

```bash
# 開發模式（熱重載）
npm run start:dev

# 建置
npm run build

# 執行單元測試
npm run test

# 執行單一測試檔案
npx jest src/app.controller.spec.ts

# 執行 E2E 測試
npm run test:e2e

# 測試覆蓋率報告
npm run test:cov

# Lint 並自動修正
npm run lint
```

## 架構概覽

這是一個標準 NestJS 專案，採用模組化架構：

- **Module**：功能的邊界單元，透過 `@Module()` 宣告依賴關係（controllers、providers、imports）
- **Controller**：處理 HTTP 請求路由，呼叫 Service 取得結果
- **Service**：業務邏輯所在，透過依賴注入（DI）提供給 Controller 使用

新增功能時，NestJS CLI 可快速產生對應檔案：

```bash
nest generate module <name>
nest generate controller <name>
nest generate service <name>
```

原始碼根目錄為 `src/`，編譯輸出至 `dist/`（每次 build 會自動清除）。
