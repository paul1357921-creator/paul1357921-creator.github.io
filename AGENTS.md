# church-site 對外公開站規則

## 這是什麼

水底寮教會對外資料站，公開在 https://paul1357921-creator.github.io/ 。
**commit／push 後全世界看得到，而且會被 Google 收錄。**

⚠️ 這是獨立 Git repo，母資料夾 `~/Agent/yino-agent/AGENTS.md` 的規則
在這裡**不會**自動載入。本檔就是這個資料夾的全部規矩。

## 發布前硬閘門

- 不得放：內部討論、未公開的教會文件、個資與聯絡方式、奉獻資料、
  未經同意的人物影像（尤其孩童正面入鏡）。
- 新增任何內容前先確認：**它原本就是要給外人看的素材嗎？**
  不確定就先問 Yino，不要自己判斷。
- push 前列出本次變更檔清單與公開內容摘要，取得 Yino 當下授權才推。

## Git 邊界

- repo：`paul1357921-creator/paul1357921-creator.github.io`
- 帳號：**paul1357921-creator**（推之前先 `gh auth switch`）
- 這個資料夾已被母 repo gitignore，**單獨 push，不要跟母 repo 一起收**。
- 禁止 `git add -A`／`git add .`。

## 驗證

推之前檢查：連結有沒有斷、頁面顯示正常、全文再掃一次個資與內部字眼。
