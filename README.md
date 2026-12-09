# 高中化學課堂互動教學系統（多章節目錄）

本網站部署於 GitHub Pages，供課堂投影與互動授課直接使用。

## 目錄結構

- `index.html`：多章節總目錄首頁（支援淺色 / 深色投影模式與大字檢視）
- `ch02/index.html`：第二章 電化學（v4.2，已上線）
- `ch03/index.html`：第三章 液態與溶液（v2.8，已上線）

## 如何新增其他章節

1. 在儲存庫根目錄建立對應章節資料夾（例如 `ch01/`、`ch02/`、`ch04/`），並將該章節的互動教學 HTML 檔案命名為 `index.html` 放入資料夾中（例如 `ch01/index.html`）。
2. 編輯根目錄的 `index.html`，在程式碼最下方的 `CHAPTERS` 清單中，將對應章節的 `ready: false` 改為 `ready: true`（或新增一筆章節設定）。
3. 儲存並提交（Commit）變更後，約 1 分鐘內 GitHub Pages 即會自動更新生效。
