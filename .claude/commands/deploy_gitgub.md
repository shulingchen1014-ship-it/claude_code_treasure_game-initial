# 部署到 GitHub / Deploy to GitHub

將此專案推送到 GitHub，依序執行以下步驟：

## 步驟 1：確認環境

檢查是否已安裝 Git：
```bash
git --version
```

檢查是否已安裝 GitHub CLI（gh）：
```bash
gh --version
```

若尚未安裝 GitHub CLI，請至 https://cli.github.com/ 下載安裝。

## 步驟 2：確認 Git 狀態

```bash
git status
```

若尚未初始化 git repo：
```bash
git init
git add .
git commit -m "Initial commit"
```

若已有變更需提交：
```bash
git add .
git commit -m "Update project"
```

## 步驟 3：登入 GitHub

若尚未登入 GitHub CLI：
```bash
gh auth login
```

選擇：
- `GitHub.com`
- `HTTPS`
- 以瀏覽器驗證登入

## 步驟 4：建立 GitHub Repository 並推送

### 建立新的 repo 並推送（第一次）
```bash
gh repo create claude-code-treasure-game --public --source=. --remote=origin --push
```

### 若 repo 已存在，直接推送
```bash
git push -u origin main
```

## 步驟 5：確認

```bash
gh repo view --web
```

這會在瀏覽器中開啟你的 GitHub repository。

## 完成後

GitHub 會提供：
- **Repository URL**：`https://github.com/<你的帳號>/claude-code-treasure-game`

如需查看遠端設定：
```bash
git remote -v
```
