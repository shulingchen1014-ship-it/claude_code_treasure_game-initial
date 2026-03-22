# 部署到 Vercel / Deploy to Vercel

將此專案部署到 Vercel 平台，依序執行以下步驟：

## 步驟 1：確認環境

檢查是否已安裝 Vercel CLI：
```bash
vercel --version
```

若尚未安裝，請先安裝：
```bash
npm install -g vercel
```

## 步驟 2：建置專案

執行正式版本建置，確認沒有錯誤：
```bash
npm run build
```

確認 `build/` 目錄已產生。

## 步驟 3：登入 Vercel

若尚未登入：
```bash
vercel login
```

## 步驟 4：部署

### 預覽部署（Preview）
```bash
vercel
```

### 正式部署（Production）
```bash
vercel --prod
```

## 步驟 5：設定（第一次部署時）

Vercel CLI 會詢問以下設定，建議回答如下：

| 問題 | 建議回答 |
|------|----------|
| Set up and deploy? | `Y` |
| Which scope? | 選擇你的帳號 |
| Link to existing project? | `N`（第一次）|
| Project name | `claude-code-treasure-game`（或自訂）|
| In which directory is your code located? | `./`（目前目錄）|
| Want to modify these settings? | `N` |

Vercel 會自動偵測此為 Vite 專案，並使用以下設定：
- **Build Command:** `npm run build`
- **Output Directory:** `build`
- **Install Command:** `npm install`

## 完成後

部署完成後，Vercel 會提供：
- **Preview URL**：預覽網址（每次部署都會產生新的）
- **Production URL**：正式網址（`--prod` 時才會更新）

如需查看部署狀態：
```bash
vercel ls
```
