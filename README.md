# 車城國小｜AI教材專區

GitHub Pages 網站，整理「落山風的資訊網站 › 車城國小AI教材專區」的教材，供協作平台嵌入。

## 新增一筆教材
只改 `materials.json` 的 `items`，加一筆：

```json
{ "id": "m015", "cat": "exam", "title": "教材名稱", "source": "作者或網站", "type": "網站",
  "url": "https://…", "desc": "一句話說明", "added": "YYYY-MM-DD" }
```

- `cat` 用 `categories` 裡的 id：own / gemini / hub / exam / sped / sites（各校網站專區）
- `added` 填上架日期；網站「最新新增」會自動列出日期最新的那一批，卡片標 NEW
- 可加 `extra: { "label": "…", "url": "…" }` 放第二個連結（操作影片、程式網址）
- 網址待補或暫不上架：加 `"hidden": true`（資料保留，網站不顯示）；補好後刪掉這行就重新上架
- 每次更新：改 `version`、`updated`，在 `changelog` 加一行（新增 `added`、修改 `changed`、隱藏 `hidden`、移除 `removed` 並寫原因）

車城國小資訊老師徐吉德整理製作@2026
