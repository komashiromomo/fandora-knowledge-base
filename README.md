# Fandora Knowledge Base

Fandora 團隊的共享知識庫，用於集中管理團隊內部的技術文件、開發規範、學習筆記與最佳實踐。

## 這個知識庫是做什麼的

- **技術文件** — 記錄專案架構、API 規格、系統設計等技術資訊
- **開發規範** — 統一團隊的 coding style、Git workflow、code review 流程
- **學習筆記** — 分享技術學習心得、讀書筆記、會議摘要
- **最佳實踐** — 彙整團隊在開發過程中累積的經驗與解決方案

## 安裝與使用

### 1. Clone 這個 Repo

```bash
git clone https://github.com/komashiromomo/fandora-knowledge-base.git
cd fandora-knowledge-base
```

### 2. 開始使用

直接瀏覽各資料夾中的 Markdown 文件即可。建議使用支援 Markdown 預覽的編輯器（如 VS Code）來閱讀。

### 3. 新增或編輯文件

```bash
# 建立新的分支
git checkout -b docs/your-topic

# 編輯完成後提交
git add .
git commit -m "docs: 新增 your-topic 相關文件"

# 推送並建立 Pull Request
git push -u origin docs/your-topic
```

然後到 GitHub 上建立 Pull Request，經過團隊 review 後合併。

## 資料夾結構

```
fandora-knowledge-base/
├── README.md          # 本文件
├── docs/              # 技術文件
├── guides/            # 開發規範與指南
└── notes/             # 學習筆記與會議記錄
```

## 貢獻方式

1. Fork 或建立新分支
2. 新增 / 修改文件（使用 Markdown 格式）
3. 提交 Pull Request
4. 經過至少一位團隊成員 review 後合併
