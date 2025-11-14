# 發佈說明

## 發佈前檢查清單

- [ ] 確保所有測試通過
- [ ] 更新 CHANGELOG.md
- [ ] 更新 package.json 版本號
- [ ] 確保 README.md 文檔完整
- [ ] 檢查 .gitignore 是否正確

## 發佈步驟

### 1. 登入 npm

```bash
npm login
```

輸入您的 npm 帳號、密碼和郵箱。

### 2. 確保代碼已構建

```bash
npm run build
```

### 3. 測試發佈（可選）

使用 `--dry-run` 測試發佈流程，不會實際發佈：

```bash
npm publish --dry-run
```

### 4. 發佈到 npm

```bash
npm publish --access public
```

因為這是 scoped package (`@funtuantw/...`)，需要使用 `--access public` 參數。

### 5. 驗證發佈

訪問 npm 頁面確認發佈成功：
https://www.npmjs.com/package/@funtuantw/dify-external-knowledge-mcp

### 6. 建立 Git Tag

```bash
git tag v1.0.0
git push origin v1.0.0
```

### 7. 在 GitHub 建立 Release

前往 GitHub repository 的 Releases 頁面，建立新的 release。

## 更新版本

使用 npm version 命令自動更新版本號：

```bash
# Patch release (1.0.0 -> 1.0.1)
npm version patch

# Minor release (1.0.0 -> 1.1.0)
npm version minor

# Major release (1.0.0 -> 2.0.0)
npm version major
```

這會自動：
1. 更新 package.json 中的版本號
2. 建立 git commit
3. 建立 git tag

然後：

```bash
git push && git push --tags
npm publish --access public
```

## 注意事項

- 發佈後無法撤銷或刪除特定版本
- 請確保版本號符合 [Semantic Versioning](https://semver.org/)
- 發佈前請仔細檢查 `files` 欄位，確保包含所有必要的文件
- 敏感資訊不應包含在發佈的包中
