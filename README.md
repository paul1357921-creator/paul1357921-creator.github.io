# 水底寮教會 · 線上資料站

台灣基督長老教會水底寮教會（屏東枋寮）的對外公開資料站，
給會友與社區居民用手機、平板、電腦直接開啟閱讀。

**網址：** https://paul1357921-creator.github.io/

## 結構

```
index.html          總覽首頁
assets/             共用樣式（bulletin.css）
bulletin/           歷次禮拜週報（index.html 為列表頁）
training/           培訓與講座資料
notes/              研經筆記
```

## 新增一份資料

1. 把 HTML 放進對應資料夾（`bulletin/` 用 `YYYY-MM-DD-主題.html` 命名）
2. 到該資料夾的 `index.html` 加一列連結
3. `git add . && git commit && git push`，約一分鐘後上線

週報 HTML 若要套用既有版型，`<head>` 裡加：
`<link rel="stylesheet" href="../assets/bulletin.css">`

## 注意

- **這是公開站台**，推上來的東西全世界都看得到，Google 也會收錄。
  內部討論、同工評估、個資性質的文件不要放。
- GitHub 帳號：`paul1357921-creator`（推送前先 `gh auth switch`）
- 本地正本：`~/Agent/yino-agent/church-site`（母 repo 已 gitignore）
