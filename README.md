# PDF 工具箱 (PWA)

純前端的 PDF 處理 PWA，所有運算都在瀏覽器本機完成，**檔案不會上傳**。可安裝為桌面／手機 App，安裝後完全離線可用。

## 功能

- **載入 PDF**：點擊或拖放，可一次載入多個檔案
- **擷取頁面**：選取頁面後匯出 —— 選 1 頁＝擷單頁，選多頁＝擷多頁
- **頁碼範圍選取**：輸入 `1-5, 8, 11-13` 一鍵選取指定頁面
- **刪除頁面**：移除選取的頁面
- **旋轉頁面**：選取頁面左轉／右轉 90°
- **文字浮水印**：可設定文字、字級、角度、顏色、透明度，套用至選取或全部頁面；支援中文（以 canvas 渲染後嵌入圖片，故任意字元皆可）
- **分割成多檔**：可「每 N 頁一檔」「每頁一檔」或「以選取頁為起點分段」，所有檔案打包成單一 ZIP 下載
- **合併 PDF**：再載入其他 PDF，會一起併入工作區（縮圖上有來源檔名標籤）
- **重新排序**：直接拖曳縮圖調整頁面順序
- **匯出全部**：輸出目前所有頁面（含排序、旋轉與浮水印）

## 執行方式

因使用 ES module 與 Service Worker，需透過 HTTP 提供（不能用 `file://` 直接開啟）：

```bash
# 任一靜態伺服器皆可，例如：
python -m http.server 8765
```

接著瀏覽 <http://localhost:8765>。在支援的瀏覽器（Chrome/Edge）會出現「安裝」按鈕，安裝後即可離線使用。

> 部署到任何靜態主機（GitHub Pages、Netlify…）即可上線；建議使用 HTTPS 以啟用 PWA 安裝與 Service Worker。

## 技術

- [pdf-lib](https://pdf-lib.js.org/) — 頁面擷取／刪除／旋轉／合併／浮水印與輸出
- [pdf.js](https://mozilla.github.io/pdf.js/) — 縮圖預覽渲染
- 浮水印以瀏覽器 canvas 渲染文字成 PNG 再嵌入，支援中文等任意字元，無需額外字型檔
- 分割輸出的 ZIP 由內建的最小化 ZIP 封裝器（store，不壓縮）產生，無額外相依
- 函式庫已內建於 `vendor/`，由 Service Worker (`sw.js`) 預先快取，確保離線可用

> 改版檔案後，請記得更新 `sw.js` 中的 `CACHE` 版本號，使用者才會取得新版（Service Worker 為快取優先）。

## 檔案結構

```
index.html      介面結構
styles.css      樣式（深／淺色自動切換）
app.js          主邏輯（載入、渲染、編輯、匯出、PWA）
manifest.json   PWA 設定
sw.js           Service Worker（離線快取；改版時請更新 CACHE 版本號）
icons/icon.svg  App 圖示
vendor/         pdf-lib 與 pdf.js
```
