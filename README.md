# 北大三峽校區議會首頁

本專案是國立臺北大學三峽校區學生議會首頁：一個單頁 HTML，內含網站圖示連結與 schema.org 結構化資料。它衍生自 [ntpusu/open-parliament](https://github.com/ntpusu/open-parliament) 中與網站圖示相關的部分。

## 緣起

三峽校區學生議會的主要內容放在 [ntpusp/Parliamentspage](https://github.com/ntpusp/Parliamentspage)（議事服務系統）。因此 `ntpusp.github.io` 的首頁不需要承載內容，只需要做三件事：

1. 以 schema.org `WebSite` 與 `Organization` 結構化資料，讓搜尋引擎辨識網站名稱與發布單位。
2. 提供完整的圖示連結（favicon、Apple Touch Icon、Web App Manifest），供搜尋結果與裝置主畫面使用。
3. 使用者介面提供兩個連結：議事服務系統，以及[自治會官網對應頁面](https://ntpusu.ntpu.edu.tw/s/ntpuscs)。

原專案使用 Nuxt 與 Cloudflare Pages；新首頁為靜態單頁、部署於 GitHub Pages，不需要建置流程，因此原專案的 `nuxt.config.ts` 圖示設定與由 Nitro 動態產生 manifest 的路由，已改寫為 `index.html` 的 `<head>` 標籤與靜態的 `site.webmanifest`。所以，本專案的 Git 歷史是以 `git filter-repo` 自 open-parliament 抽出，僅保留與圖示、站台常數及授權相關的檔案，故 commit 的雜湊值與原專案不同（作者、時間還是一樣）。

## 檔案說明

| 檔案                                                               | 用途                                                                |
| ------------------------------------------------------------------ | ------------------------------------------------------------------- |
| `index.html`                                                       | 單頁首頁，含圖示連結、JSON-LD 與兩個外部連結                        |
| `favicon.ico`、`favicon.svg`                                       | 瀏覽器分頁圖示；ICO 供不支援 SVG 的瀏覽器使用，SVG 可隨深色主題調色 |
| `android-chrome-*.png`、`apple-touch-icon.png`、`site.webmanifest` | Android 與 Apple 裝置圖示，以及 Web App Manifest                    |
| `ntpuscs-logo.svg`、`ntpuscs-logo-dark.svg`                        | 學生議會標誌的淺色與深色版本                                        |

## 無障礙

本頁以 WCAG 2.2 AAA 為目標設計（不宣稱已符合），並依臺灣無障礙網頁規範加入定位點。

- **結構**：使用 `<header>`、`<main>`、`<footer>` 地標；定位點 `:::` 分別為上方功能區塊（`U`）、主要內容區塊（`C`）、下方功能區塊（`B`），並設有快速鍵。快速鍵的組合鍵因瀏覽器而異：Windows Chrome／Edge 為 `Alt`，Windows Firefox 為 `Alt+Shift`，macOS 為 `Control+Option`。另有「跳到主要內容」連結，鍵盤取得焦點時才顯示。
- **色彩**：以 `light-dark()` 跟隨系統的亮色／暗色設定；一般文字對比 ≥ 7:1，邊框與焦點外框 ≥ 3:1。各色碼的對比數值寫在 `index.html` 的 CSS 註解，修改配色後請重新驗證。不支援 `light-dark()` 的舊瀏覽器會退回亮色。
- **互動**：連結一律有底線、焦點外框 3px、點擊範圍 ≥ 44px，且皆在同一分頁開啟。
- **內容**：`<html lang="zh-Hant-TW">`、英文名稱標註 `lang="en"`、行高 1.75、行寬上限 40em、不使用兩端對齊。標誌為裝飾性圖片（`alt=""`），名稱已由標題提供。
- **已知限制**：本頁沒有亮暗模式切換鈕，只依系統偏好；連結目的網站的無障礙不在本專案控制範圍；頁尾的版權文字未標示年份。

## 給議會（或你們用的 AI）：使用前須修改

- 若網址已非 `https://ntpusp.github.io/`，必須修改 `index.html` 中的 `canonical` 與 JSON-LD 內所有網址。
- 網站名稱（`國立臺北大學三峽校區學生議會`）出現在 `<title>`、`og:site_name`、JSON-LD 與 `site.webmanifest`，修改時須四處一致。
- 如需公開聯絡信箱，請於 JSON-LD 的 `Organization` 自行加入 `email`。
- `Parliamentspage` 與首頁共用網域，但兩者的 `<head>` 各自獨立，圖示須分別設定（可援引此處的檔案）。

## 驗證

- 本機預覽：`npx serve .`
- 無障礙：以 axe-core 檢查，tags 為 `wcag2a`、`wcag2aa`、`wcag2aaa`、`wcag21a`、`wcag21aa`、`wcag22aa`、`best-practice`，亮色與暗色各跑一次；另需人工檢查鍵盤操作與焦點。
- 結構化資料：建議以 [Schema Markup Validator](https://validator.schema.org/) 檢查上線後的網址。
- 搜尋引擎是否採用網站名稱與圖示，由其自行決定，我們沒辦法控制，通常需要數日到數週重新抓取。

## 授權

本專案衍生自 [ntpusu/open-parliament](https://github.com/ntpusu/open-parliament)，依 [MIT License](LICENSE) 發布。歡迎各學生自治組織改作。
