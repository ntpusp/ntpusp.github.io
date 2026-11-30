# 北大三峽校區議會首頁（範本）

本專案是國立臺北大學三峽校區學生議會首頁的最小可用範本：一個單頁 HTML，內含網站圖示連結與 schema.org 結構化資料。它衍生自 [ntpusu/open-parliament](https://github.com/ntpusu/open-parliament) 中與網站圖示相關的部分，旨在作為協助三峽校區學生議會建立 [ntpuscs/ntpuscs.github.io](https://github.com/ntpuscs/ntpuscs.github.io) 的基礎。

## 緣起

三峽校區學生議會的主要內容放在 [ntpuscs/Parliamentspage](https://github.com/ntpuscs/Parliamentspage)（議事服務系統）。因此 `ntpuscs.github.io` 的首頁不需要承載內容，只需要做三件事：

1. 以 schema.org `WebSite` 與 `Organization` 結構化資料，讓搜尋引擎辨識網站名稱與發布單位。
2. 提供完整的圖示連結（favicon、Apple Touch Icon、Web App Manifest），供搜尋結果與裝置主畫面使用。
3. 使用者介面提供兩個連結：議事服務系統，以及[學生議會官方網頁](https://ntpusu.ntpu.edu.tw/s/ntpuscs)。

原專案使用 Nuxt 與 Cloudflare Pages；新首頁為靜態單頁、部署於 GitHub Pages，不需要建置流程，因此原專案的 `nuxt.config.ts` 圖示設定與由 Nitro 動態產生 manifest 的路由，已改寫為 `index.html` 的 `<head>` 標籤與靜態的 `site.webmanifest`。所以，本專案的 Git 歷史是以 `git filter-repo` 自 open-parliament 抽出，僅保留與圖示、站台常數及授權相關的檔案，故 commit 的雜湊值與原專案不同（作者、時間還是一樣）。

## 檔案說明

| 檔案 | 用途 |
|---|---|
| `index.html` | 單頁首頁，含圖示連結、JSON-LD 與兩個外部連結 |
| `favicon.ico`、`favicon.svg` | 瀏覽器分頁圖示；ICO 供不支援 SVG 的瀏覽器使用，SVG 可隨深色主題調色 |
| `android-chrome-*.png`、`apple-touch-icon.png`、`site.webmanifest` | Android 與 Apple 裝置圖示，以及 Web App Manifest |
| `ntpuscs-logo.svg`、`ntpuscs-logo-dark.svg` | 學生議會標誌的淺色與深色版本 |

## 給議會（或你們用的 AI）：使用前須修改

- 若網址已非 `https://ntpuscs.github.io/`，必須修改 `index.html` 中的 `canonical` 與 JSON-LD 內所有網址。
- 網站名稱（`國立臺北大學三峽校區學生議會`）出現在 `<title>`、`og:site_name`、JSON-LD 與 `site.webmanifest`，修改時須四處一致。
- 如需公開聯絡信箱，請於 JSON-LD 的 `Organization` 自行加入 `email`。
- `Parliamentspage` 與首頁共用網域，但兩者的 `<head>` 各自獨立，圖示須分別設定（可援引此處的檔案）。

## 驗證

- 本機預覽：`npx serve .`
- 結構化資料：建議以 [Schema Markup Validator](https://validator.schema.org/) 檢查上線後的網址。
- 搜尋引擎是否採用網站名稱與圖示，由其自行決定，我們沒辦法控制，通常需要數日到數週重新抓取。

## 授權

本專案衍生自 [ntpusu/open-parliament](https://github.com/ntpusu/open-parliament)，依 [MIT License](LICENSE) 發布。歡迎各學生自治組織改作。