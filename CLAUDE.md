# CLAUDE.md

<!-- 此檔案提供 Claude Code 在處理此專案時的指引說明 -->
This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands
<!-- 常用指令 -->

```bash
npm install       # 安裝相依套件 / Install dependencies
npm run dev       # 啟動開發伺服器於 http://localhost:3000（自動開啟瀏覽器）/ Start dev server at http://localhost:3000 (auto-opens browser)
npm run build     # 建置正式版本（輸出至 ./build/）/ Build for production (outputs to ./build/)
```

<!-- 此專案未設定測試執行器或程式碼檢查工具 -->
There is no test runner or linter configured.

## Architecture
<!-- 專案架構說明 -->

<!-- 單一元件遊戲：所有遊戲邏輯集中於 src/App.tsx -->
**Single-component game** — all game logic lives in `src/App.tsx`. The `Box` interface (`{ id, isOpen, hasTreasure }`) is the core data model. Game state is three boxes with one randomly assigned treasure; clicking a box calls `openBox()`, which updates score (+100 treasure / -50 skeleton) and checks end conditions (treasure found OR all boxes opened).
<!-- Box 介面為核心資料模型；遊戲狀態為三個箱子，隨機一個有寶藏；點擊箱子呼叫 openBox()，更新分數（寶藏 +100 / 骷髏 -50），並判斷結束條件 -->

<!-- 動畫效果使用 Framer Motion -->
**Animations** use Framer Motion (`motion/react`) — chests animate with 3D Y-axis rotation on open, and scale on hover/tap.
<!-- 箱子開啟時有 3D Y 軸旋轉動畫，滑鼠懸停與點擊時有縮放效果 -->

**Assets:**
<!-- 靜態資源 -->
- Images: `src/assets/` — closed chest, opened-treasure chest, opened-skeleton chest, key icons
  <!-- 圖片：關閉的箱子、開啟含寶藏的箱子、開啟含骷髏的箱子、鑰匙圖示 -->
- Sounds: `src/audios/` — `chest_open.mp3` (treasure) and `chest_open_with_evil_laugh.mp3` (skeleton); played via `new Audio(...).play()` inside `openBox()` when a chest is clicked

<!-- UI 元件說明 -->
**UI components:** `src/components/ui/` contains ~48 shadcn/ui components (Radix UI primitives). Only `Button` is currently used by the game. `src/components/figma/ImageWithFallback.tsx` is a helper for image rendering with fallback support.
<!-- 內含約 48 個 shadcn/ui 元件（基於 Radix UI），目前遊戲只使用 Button；ImageWithFallback 為圖片渲染輔助元件，支援備援圖片 -->

<!-- 樣式說明 -->
**Styling:** Tailwind CSS v4 utility classes throughout. CSS variables and theming (including dark mode) are defined in `src/styles/globals.css`. The compiled Tailwind bundle is `src/index.css`.
<!-- 全面使用 Tailwind CSS v4；CSS 變數與主題（含深色模式）定義於 src/styles/globals.css；編譯後的 Tailwind 為 src/index.css -->

<!-- 自訂指令說明 -->
**Custom commands** can be added under `.claude/commands/` (e.g., `deploy_vercel.md`, `deploy_github_page.md`) and become available as slash commands after restarting Claude Code.
<!-- 可在 .claude/commands/ 目錄下新增自訂指令檔（如部署腳本），重啟 Claude Code 後即可作為斜線指令使用 -->
