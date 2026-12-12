# 拾光淬煉 TIME & TEMPER

依照提供的品牌首頁參考圖製作的響應式咖啡品牌形象網站。使用原生 HTML、CSS、JavaScript，無需安裝 Node.js 或其他套件。

## 專案結構

```text
.
├── index.html          # 首頁內容與區塊結構
├── styles.css          # 深咖啡／香檳金視覺、桌機與手機版排版
├── script.js           # 手機導覽、購物車數量示意與提示訊息
├── assets/             # 從提供的參考圖裁切整理的網站圖片
└── .nojekyll           # GitHub Pages 靜態網站設定
```

## 本機預覽

下載並解壓縮後，直接以瀏覽器開啟 `index.html` 即可。

## 上傳 GitHub 並公開網站（GitHub Pages）

1. 登入 GitHub，按右上角 **+** → **New repository**。
2. 輸入 Repository name，例如 `time-temper`，選擇 **Public**，按 **Create repository**。
3. 在新建的 Repository 頁面選 **Add file** → **Upload files**。
4. 將本專案內的 `index.html`、`styles.css`、`script.js`、`README.md`、`.nojekyll` 與整個 `assets` 資料夾上傳。請上傳檔案本身，不要只上傳 ZIP。
5. 按 **Commit changes**。
6. 進入 Repository 的 **Settings** → **Pages**。
7. 在 **Build and deployment** 選 **Deploy from a branch**；Branch 選 `main`，資料夾選 `/ (root)`，按 **Save**。
8. 等待 GitHub Pages 部署完成，回到 Pages 頁面即可看到網站網址，通常格式為 `https://你的GitHub帳號.github.io/time-temper/`。

## 修改內容

- 網站文字與區塊：編輯 `index.html`。
- 顏色、字體、版面與手機版：編輯 `styles.css`。
- 導覽列與購物車互動：編輯 `script.js`。
- 圖片：替換 `assets/` 中對應圖片，並保留檔名，或同步修改 `index.html` 的圖片路徑。

## 功能範圍提醒

目前是可部署的靜態形象網站。購物車為前端互動示意，尚未連接商品資料庫、會員、庫存、訂單後台或金流。參考圖中的門市地址、電話、營業時間與商品名稱目前作為版面示意，正式公開前請確認並替換成實際營運資料。Google Fonts 需要網路連線才能載入指定字體。
