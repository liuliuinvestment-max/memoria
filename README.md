# Memoria — 類似 Anki 的間隔重複記憶卡 (PWA)

這是一個專門為手機體驗打造的 **PWA (Progressive Web App)** 記憶卡應用程式，完整實現了 **SM-2 間隔重複演算法 (Spaced Repetition Algorithm)**，支援完全離線學習、手機本機資料儲存、卡片與牌組管理、複習統計與 3D 翻牌互動。

---

## 🌟 核心特色

1. **原汁原味 Anki 核心 SM-2 演算法**：
   - 翻牌後提供四級回憶評分：**Again (重來)**、**Hard (困難)**、**Good (良好)**、**Easy (簡單)**。
   - 動態計算並展示下次複習預估時間（如：10 分鐘、1 天、3 天、5 天）。
   - 自動更新 Ease Factor（難度因子）與間隔天數。
2. **手機 PWA 原生級體驗**：
   - 支援安裝為獨立 App（無瀏覽器網址列、全螢幕運作）。
   - 觸覺震動回饋（翻牌與評分時震動，手感絕佳）。
   - 支援 iOS Safe Area 與底部手勢條避讓。
3. **完全支援離線使用**：
   - 內建 `sw.js` (Service Worker)，斷網或飛航模式下依然能秒開學習。
   - 所有資料保存在手機端 LocalStorage，無伺服器隱私洩漏疑慮。
4. **牌組與卡片管理**：
   - 自訂多個牌組（如：多益英文、日文會話、專業考科）。
   - 支援快速 CSV / 純文字批量匯入（正面, 背面）。
   - 完整 JSON 一鍵備份與還原。
5. **電腦鍵盤快捷鍵**：
   - `Space`：顯示答案 / 翻面。
   - `1` / `2` / `3` / `4`：分別對應 Again / Hard / Good / Easy 評分。

---

## 📲 如何安裝到手機上？

因為 PWA 規範要求必須在 **HTTPS 網址** 下才能觸發手機安裝，以下推薦最簡單的 **2 種免費 1 分鐘上線方法**：

### 方法一：使用 Vercel / Netlify（最快，免終端機）
1. 解壓縮下載的 `memoria-anki-pwa.zip`。
2. 前往 [Netlify Drop](https://app.netlify.com/drop)（免註冊或免費註冊）。
3. 將整個資料夾拖曳進去，即可立刻獲得一個專屬的 HTTPS 網址（例如 `https://your-memoria.netlify.app`）。
4. 用手機瀏覽器打開該網址即可安裝！

### 方法二：使用 GitHub Pages（完全免費、永久存放）
1. 在 GitHub 建立一個公開倉庫（如 `my-anki-pwa`）。
2. 將本專案中的所有檔案（`index.html`, `manifest.json`, `sw.js`, `icons/`）上傳至倉庫。
3. 進入倉庫的 **Settings** ➔ **Pages**，將 Branch 選為 `main` / `root` 並儲存。
4. 幾秒後即可獲得 `https://<你的帳號>.github.io/my-anki-pwa/`。

---

## 📱 手機端安裝步驟

### 🍎 iPhone / iPad (iOS Safari)
1. 用 Safari 開啟你的網址。
2. 點擊螢幕下方的「**分享**」圖示（帶箭頭的方框）。
3. 往下滑動，點選「**加入主畫面** (Add to Home Screen)」。
4. 點擊右上角「**新增**」，手機桌面就會出現專屬的 Memoria App 圖標！

### 🤖 Android (Google Chrome)
1. 用 Chrome 開啟你的網址。
2. 頁面頂部會自動彈出「**安裝到手機主畫面**」橫幅，直接點擊「立即安裝」；
   或點擊右上角三點選單 ➔ 選擇「**安裝應用程式**」或「**加到主畫面**」。
3. 確認後即可在手機桌面獨立啟動。
