# 2027 Calendar｜Macro · Markets · Lunar · Holidays

## GitHub Pages 部署
1. 將整個 `2027 calendar` 資料夾拖入你現有 GitHub repository。
2. 確認 `index.html`、`calendar.css`、`calendar.js`、`calendar-data.json` 在資料夾根目錄。
3. 在 GitHub repository 的 Settings → Pages，選擇 Deploy from a branch，選 main（或你的預設分支）及 `/ (root)`。
4. 網址格式通常是 `https://你的帳號.github.io/你的repository/2027%20calendar/`。若 repository 本身就是 `username.github.io`，網址會略有不同。

## 每月照片替換（所有訪客共用）
到 `photos/` 資料夾，使用固定檔名替換圖片：january.jpg 至 december.jpg。提交 GitHub 後，所有裝置都會看到更新。建議 16:5 橫向圖片，JPG 格式。

網頁內「更換本月照片」按鈕可作本機預覽，照片只儲存在該瀏覽器 localStorage，不會自動上傳 GitHub，也不會同步其他裝置。要公開更新，請把照片檔案放進 `photos/` 並提交。

## 資料
- `calendar-data.json`：使用者提供的 2027 CSV（365 日），包含公曆、星期、農曆、節氣、香港假期、中國大陸假期及調休。
- FED、BOJ、ECB 會議日期：按官方 2027 日程整理；會議日程可能修訂，請查看頁面官方連結。
- 香港及中國大陸假期日程以 CSV 為來源，政府最終公告可能有修訂。

## 相片示範
`photos/december.jpg` 使用本次提供的雪人雪球照片。其餘月份可以逐張上傳。


## v2 修正
- 已加入 `calendar-data.js`，支援直接以本機 `file://` 開啟 `index.html`，不再依賴本機 fetch JSON。
- 照片預設完整顯示，背景以模糊延伸填滿橫幅；可切換橫幅裁切並調整上下焦點。
- 本機選擇照片仍只儲存在目前瀏覽器；要同步至 GitHub，需替換 `photos/` 中相應月份圖片。


## 本機更換照片（V3）

- 支援 JPG/JPEG、PNG、WebP。
- 選取後自動縮放至最長邊不超過 1800×1100 範圍，並壓縮。
- PNG 可勾選「保留透明」；取消後會轉成 JPG（透明區域以月曆紙色填充）。
- 「左右」及「上下」滑桿可調整橫幅裁切時的主體位置。
- 顯示原圖與處理後容量、輸出格式及尺寸。
- 使用瀏覽器 IndexedDB 儲存每月照片，比 localStorage 更適合存放圖片；資料只留在該瀏覽器／裝置，不會自動上傳 GitHub。
