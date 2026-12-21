# 台灣即時氣象 GIS 互動地圖 (Taiwan Weather GIS)

## 🌐 線上作品展示 (Live Demo)

🔗 **即時展示網址**：[https://0921-temp.vercel.app](https://0921-temp.vercel.app)

![台灣氣象地圖預覽](demo.jpg)

---

## 🚀 專案簡介 (Overview)

本專案採用 **Next.js (App Router)**、**React-Leaflet** 與 **Tailwind CSS** 開發，整合**交通部中央氣象署 (CWA) 開放資料平臺 API**，提供全台各縣市 36 小時天氣預報與氣象觀測資料的視覺化 GIS 地圖平台。

### ✨ 主要功能特色
- 🗺️ **GIS 互動地圖**：全螢幕互動地圖，支援平移、縮放與免費 OpenStreetMap / 衛星底圖切換。
- 📍 **即時天氣大頭針**：標記全台 22 縣市即時天氣現象 (Wx)、溫度範圍與降雨機率。
- 📊 **36 小時天氣預報**：點擊各縣市大頭針可展開詳細的 36 小時時段預報抽屜。
- ⚡ **SSR 相容性優化**：透過 Next.js Dynamic Client-only Import 解決 Leaflet 地圖在伺服端渲染問題。
- 🛡️ **API 快取與降級機制**：伺服端智慧快取減輕 CWA API 請求負擔，並提供韌性備援機制。

---

## 🛠️ 技術堆疊 (Tech Stack)

- **前端框架**：Next.js 14 (App Router) + React 18 + TypeScript
- **地圖套件**：Leaflet + React-Leaflet
- **UI 與樣式**：Tailwind CSS + Lucide Icons + Glassmorphism 現代科技感設計
- **資料來源**：中央氣象署 (CWA) `F-C0032-001`、`O-A0003-001` 開放資料 API

---

## 💻 本地端快速啟動 (Getting Started)

### 1. 複製專案與安裝依賴

```bash
git clone https://github.com/meimei1000103-dotcom/0921Temp.git
cd 0921Temp
npm install
```

### 2. 設定環境變數

建立 `.env.local` 檔案並填入氣象署 API 授權碼：

```env
CWA_API_KEY=your_cwa_api_key_here
```

### 3. 啟動開發伺服器

```bash
npm run dev
```

開啟瀏覽器前往 [http://localhost:3000](http://localhost:3000) 即可檢視應用程式。

---

## 🔐 HW3 靜態安全審查 (Security Review)

針對本專案（`main` @ `cc89819`）進行**唯讀靜態安全審查**：Semgrep（426 條規則）、npm audit 與人工程式碼審查，對照 OWASP Top 10（2021）。本次**不修改程式碼、不做網路測試**，未實際執行的項目標示為 NOT TESTED。

📄 完整報告：[lab-notes/security-scan-report.md](lab-notes/security-scan-report.md)

![HW3 靜態安全審查資訊圖](lab-notes/HW3-scan-infographic.png)

| ID | 等級 | 問題 | CWE／OWASP | 信心 |
|---|---|---|---|---|
| F-01 | 高 | CWA API 金鑰寫死在公開 repo | CWE-798／A07 | 高 |
| F-09 | 高 | 相依套件已知漏洞（next 等 4 個套件） | CWE-1395／A06 | 中 |
| F-03 | 中 | 網站與 API 沒有存取控管 | CWE-284／A01 | 高 |
| F-05 | 中 | 外部資料缺值補假數值、無範圍驗證 | CWE-20／A04 | 高 |
| F-06 | 中 | 備援假資料標示為成功 | CWE-754／A04 | 高 |
| F-04 | 低 | 地圖 HTML 未跳脫外部字串（XSS） | CWE-79／A03 | 中 |
| F-02 | 低 | 未設定 HTTP 安全標頭 | CWE-693／A05 | 中 |
| F-07 | 低 | `?refresh=true` 無頻率限制與逾時 | CWE-770／A04 | 低 |
| F-08 | 低 | 錯誤日誌輸出完整物件 | CWE-532／A09 | 低 |

不適用：SQL Injection、資料庫安全（無資料庫）、CSRF（只有 GET、不改狀態）、SSRF（對外網址寫死）。

> 最嚴重的 F-01 是人工審查發現的，Semgrep 沒有告警：工具沒有告警，不代表沒有風險。

---

## 📝 授權說明 (License)

This project is open-source. Feel free to use and adapt it as needed.
