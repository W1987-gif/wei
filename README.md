# 拾光淬煉 TIME & TEMPER

這是依照提供的品牌首頁參考圖製作的響應式咖啡品牌形象網站。

## 專案檔案

所有網站檔案都放在同一層資料夾：

- `index.html`：首頁內容與區塊結構
- `styles.css`：深咖啡／香檳金視覺、桌機與手機版排版
- `script.js`：手機導覽、購物車數量示意與提示訊息
- `hero.jpg`、`store-interior.jpg`、`store-front.jpg`：首頁及門市圖片
- 其他 `.jpg`：咖啡與商品圖片
- `favicon.svg`：網站圖示

## 本機預覽

解壓縮後，直接以瀏覽器開啟 `index.html` 即可預覽。

## 部署到 GitHub Pages

1. 在 GitHub 開啟你的 repository。
2. 選擇 **Add file → Upload files**。
3. 解壓縮本 ZIP，進入 `time-temper-restored` 資料夾（或解壓後的資料夾）。
4. 將裡面的所有檔案一次全選上傳；請確認 `index.html`、`styles.css`、`script.js` 和所有圖片都在 repository 根目錄，不要只上傳 ZIP，也不要再多包一層資料夾。
5. 按 **Commit changes**。
6. 進入 **Settings → Pages**，選 **Deploy from a branch**。
7. Branch 選 `main`，資料夾選 `/ (root)`，按 **Save**。
8. 等待部署完成，GitHub Pages 會顯示網站網址。

## 修改內容

- 網站文字與區塊：編輯 `index.html`。
- 顏色、字體、版面與手機版：編輯 `styles.css`。
- 導覽列與購物車互動：編輯 `script.js`。
- 圖片：替換對應 `.jpg`，保留檔名即可。

## 功能範圍提醒

目前是靜態形象網站。購物車為前端互動示意，尚未連接商品資料庫、會員、庫存、訂單後台或金流。門市地址、電話、營業時間與商品資訊是版面示意，正式公開前請確認並替換成實際營運資料。Google Fonts 需要網路連線才能載入指定字體。
