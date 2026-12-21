# HW3 靜態安全審查報告：台灣即時氣象 GIS 互動地圖

| 項目 | 內容 |
|---|---|
| 審查對象 | `meimei1000103-dotcom/0921Temp`，分支 `main`，commit `cc89819`（本報告的行號皆以此版本為準） |
| 技術框架 | Next.js 14.2.35（App Router）、React 18、TypeScript、Leaflet / React-Leaflet、Tailwind CSS；部署於 Vercel |
| 審查方式 | **唯讀靜態分析**：Semgrep、npm audit、人工程式碼審查。未修改原始碼，未對任何網站做網路測試 |
| 工具版本 | Semgrep 1.188.0；規則取自官方 semgrep-rules（commit `8eb1ac1`，2026-12-05）：`typescript`、`javascript`、`generic/secrets`，共 426 條；npm audit（2026-12-07 執行，`--package-lock-only`） |
| 授權 | 本專案為作者本人所有 |
| 姓名／學號／日期 | ＿＿＿＿＿＿　／　＿＿＿＿＿＿　／　2026-12-__ |

> 本報告不寫出任何真實金鑰，引用處一律以 `CWA-55FD…(已遮蔽)` 表示。

---

## 1. Executive Summary（摘要）

這是一個唯讀的天氣地圖網站。沒有資料庫、沒有使用者帳號，也沒有寫入功能，所以 SQL Injection、CSRF、身分驗證繞過等常見高風險類型在本專案**不適用**。主要風險集中在兩處：**機密管理**和**第三方套件**。

最嚴重的問題是 **F-01：氣象署 API 金鑰寫死在程式碼中**。repo 是公開的，金鑰從 2026-09-21（commit `a2e1500`）起就留在 git 歷史，任何人都能取得並使用。**這一項 Semgrep 的 secrets 規則沒有偵測到，是人工審查發現的。**第二是 **F-09：Next.js 14.2.35 有已知漏洞**，npm audit 評為 critical。不過多數公告針對本專案沒用到的功能，是否真的能被利用**尚未驗證（NOT TESTED）**。

| 等級 | 數量 | Finding |
|---|---|---|
| 高 | 2 | F-01、F-09 |
| 中 | 3 | F-03、F-05、F-06 |
| 低 | 4 | F-02、F-04、F-07、F-08 |
| 合計 | **9** | |

**最優先行動：** 到氣象署平台撤銷 F-01 的金鑰並重新申請，新金鑰只放在 Vercel 環境變數裡。這一步不用改程式碼，而且只有撤銷才能消除 git 歷史裡的外洩。

---

## 2. 第一階段：系統理解

### 2.1 專案目錄

| 路徑 | 用途 |
|---|---|
| `src/app/page.tsx` | 首頁（Client Component），呼叫 `/api/weather` |
| `src/app/api/weather/route.ts` | 唯一的後端 API（GET），向氣象署抓資料、整理後回傳，含記憶體快取與備援資料 |
| `src/components/WeatherMap.tsx` | Leaflet 地圖，用 HTML 字串產生縣市與測站標記 |
| `src/components/*` | 其他 UI 元件（Header、WeatherDrawer、MapWrapper 等） |
| `next.config.mjs` | Next.js 設定（`images.domains`） |
| `.gitignore` | 已排除 `.env`、`.env*.local`、`*.env` |

### 2.2 架構與資料流

```mermaid
flowchart LR
  U["使用者瀏覽器<br/>（不受信任）"] -->|"GET / 、GET /api/weather?refresh=true"| V["Vercel<br/>Next.js 14"]
  subgraph V["Vercel（伺服器端，受信任）"]
    P["page.tsx"]
    API["route.ts<br/>記憶體快取 10 分鐘<br/>金鑰寫死（F-01）"]
  end
  API -->|"HTTPS + Authorization=金鑰"| CWA[("氣象署開放資料<br/>F-C0032-001 / O-A0003-001<br/>（外部服務）")]
  CWA -->|"JSON（外部資料）"| API
  API -->|"JSON"| P
  P -->|"HTML 字串"| MAP["Leaflet divIcon<br/>（F-04）"]
  MAP --> U
```

### 2.3 系統組成清單

| 類別 | 內容 |
|---|---|
| **API** | `GET /api/weather`，選用參數 `refresh=true`；只有這一支 API |
| **資料庫** | **無**（只有伺服器記憶體快取 `cachedWeatherData`） |
| **外部服務** | 氣象署 F-C0032-001（36 小時預報）、O-A0003-001（測站觀測）；OpenStreetMap／衛星地圖圖磚 |
| **信任邊界** | ① 使用者 → 伺服器　② 氣象署回應 → 伺服器　③ 伺服器資料 → 瀏覽器端 HTML |
| **使用者輸入** | 只有查詢參數 `refresh`；沒有表單、上傳、登入或 Cookie |
| **敏感資料** | 氣象署 API 金鑰（`CWA_API_KEY`）；沒有個人資料 |
| **管理功能** | 無 |

---

## 3. 第二階段：安全掃描覆蓋範圍

### 3.1 指定檢查項目

| 檢查項目 | 結果 | 說明 |
|---|---|---|
| SQL Injection | **不適用** | 沒有資料庫，也沒有組 SQL 的程式碼 |
| XSS | 發現 | F-04 |
| CSRF | **不適用** | 只有 GET，不改變任何狀態，沒有 Cookie 或登入狀態 |
| SSRF | **不適用** | 對外網址寫死在程式碼（route.ts 40–41 行），使用者輸入不會進入網址 |
| 身分驗證與存取控制 | 發現 | F-03 |
| API Key／Token 管理 | 發現 | F-01 |
| 輸入驗證 | 發現 | F-05 |
| Rate Limiting／資源耗盡 | 發現 | F-07（信心低） |
| 錯誤處理與日誌 | 發現 | F-06、F-08 |
| 資料庫安全 | **不適用** | 沒有資料庫 |
| 第三方套件 | 發現 | F-09 |
| 部署設定 | 發現 | F-02；Vercel 專案設定 **NOT TESTED** |
| 商業邏輯 | 發現 | F-06（假資料冒充即時資料） |

### 3.2 OWASP Top 10（2021）對照

| OWASP | 結果 |
|---|---|
| A01 Broken Access Control | F-03 |
| A02 Cryptographic Failures | 未發現（對外連線皆為 HTTPS；沒有儲存機密資料） |
| A03 Injection | F-04（XSS）；SQLi 不適用 |
| A04 Insecure Design | F-05、F-06、F-07 |
| A05 Security Misconfiguration | F-02 |
| A06 Vulnerable and Outdated Components | F-09 |
| A07 Identification and Authentication Failures | F-01（CWE-798 屬於此類） |
| A08 Software and Data Integrity Failures | 未發現 |
| A09 Security Logging and Monitoring Failures | F-08 |
| A10 SSRF | 不適用 |

### 3.3 工具結果與判讀

**Semgrep：7 筆**
| 規則 | 位置 | 判讀 |
|---|---|---|
| `html-in-template-string` | WeatherMap.tsx 104、131 行 | **成立**，歸入 F-04 |
| `react-props-spreading` | MapWrapper.tsx 35 行 | **誤報**：傳給的是自訂元件，不是原生 HTML 元素 |
| `jsx-not-internationalized` ×4 | page.tsx、Header.tsx、WeatherDrawer.tsx | **誤報**：這是多語系建議，不是資安問題 |

**npm audit：4 個套件**（1 critical、2 high、1 moderate），歸入 F-09。

**人工審查：** F-01、F-02、F-03、F-05、F-06、F-07、F-08。

---

## 4. 第三階段：完整漏洞清單

---

### F-01　API 金鑰寫死在原始碼（公開 repo）

| 欄位 | 內容 |
|---|---|
| **風險等級** | 高 |
| **分類** | CWE-798 Use of Hard-coded Credentials；OWASP A07:2021 |
| **位置** | `src/app/api/weather/route.ts` 35–36 行 |
| **來源** | 人工審查（Semgrep `generic/secrets` 未偵測到） |
| **信心程度** | **高**：已在原始碼和 git 歷史確認 |

**原始碼證據**
```ts
35  const apiKey =
36    process.env.CWA_API_KEY || "CWA-55FD…(已遮蔽)";
```
`git log -S` 顯示，金鑰最早在 commit `a2e1500`（2026-09-21）加入，到 `cc89819` 仍然存在。

**影響與成立條件**
- 成立條件：repo 為 Public（已確認），任何人都能讀到原始碼和歷史。
- 影響：他人可以用這組金鑰呼叫氣象署 API，消耗額度，使用紀錄也會算在作者名下，可能導致金鑰被停權，網站也就拿不到資料。另外，環境變數沒設定時，程式會自動退回使用這組金鑰，部署時不容易發現設定錯誤。

**修補建議**
1. 到氣象署開放資料平台**撤銷這組金鑰並重新申請**。這是唯一能處理 git 歷史外洩的方法。
2. 程式只從環境變數讀取，沒有設定就回傳錯誤：
```ts
const apiKey = process.env.CWA_API_KEY;
if (!apiKey) {
  console.error("[weather] CWA_API_KEY is not configured");
  return NextResponse.json(
    { success: false, error: "伺服器設定錯誤" },
    { status: 500 }
  );
}
```
3. 新增只含佔位字的 `.env.example`；新金鑰只設在 Vercel 的 Environment Variables。

**驗證方法**
- `grep -rnE "CWA-[0-9A-F]{8}" src`：應該沒有結果。
- 用舊金鑰呼叫氣象署 API，應該回傳授權失敗。這一步請在氣象署平台上確認，**不要**把舊金鑰貼到任何工具。
- 拿掉 `CWA_API_KEY` 後啟動，`/api/weather` 應回 500。

---

### F-02　沒有設定 HTTP 安全標頭

| 欄位 | 內容 |
|---|---|
| **風險等級** | 低 |
| **分類** | CWE-693 Protection Mechanism Failure（點擊劫持另見 CWE-1021）；OWASP A05:2021 |
| **位置** | `next.config.mjs` 1–9 行（整個檔案） |
| **來源** | 人工審查 |
| **信心程度** | **中**：設定檔確實沒有 `headers()`；Vercel 正式站實際回傳的標頭 **NOT TESTED** |

**原始碼證據**
```js
const nextConfig = {
  reactStrictMode: true,
  images: {
    domains: ["opendata.cwa.gov.tw", "www.cwa.gov.tw"],
  },
};
```
沒有 `headers()` 設定，所以沒有 Content-Security-Policy、X-Frame-Options、X-Content-Type-Options、Referrer-Policy。

**影響與成立條件**
- 沒有 CSP，一旦出現 XSS（F-04），就少了一層阻擋。
- 沒有 X-Frame-Options，網站可能被嵌進別人的頁面做點擊劫持。本站沒有可點擊的敏感操作，實際影響很低。

**修補建議**
```js
const nextConfig = {
  reactStrictMode: true,
  images: { domains: ["opendata.cwa.gov.tw", "www.cwa.gov.tw"] },
  async headers() {
    return [{
      source: "/(.*)",
      headers: [
        { key: "X-Frame-Options", value: "DENY" },
        { key: "X-Content-Type-Options", value: "nosniff" },
        { key: "Referrer-Policy", value: "strict-origin-when-cross-origin" },
      ],
    }];
  },
};
```
CSP 會影響地圖圖磚和 Leaflet 的行內樣式，必須另外測試後再加。

**驗證方法**：`curl -sI https://0921-temp.vercel.app/` 檢查回應標頭。**NOT TESTED**（屬於對正式站的網路請求，本階段未執行）。

---

### F-03　網站與 API 沒有存取控管

| 欄位 | 內容 |
|---|---|
| **風險等級** | 中（依作業要求評定；若網站本來就預期公開，可降為低） |
| **分類** | CWE-284 Improper Access Control；OWASP A01:2021 |
| **位置** | 整個專案：沒有 `src/middleware.ts`，`route.ts` 19–21 行的 `GET` 也沒有任何身分檢查 |
| **來源** | 人工審查 |
| **信心程度** | **高**：已確認專案內沒有任何驗證機制 |

**原始碼證據**
```ts
19  export async function GET(request: Request) {
20    const { searchParams } = new URL(request.url);
21    const forceRefresh = searchParams.get("refresh") === "true";
```
函式一開始就直接處理請求，沒有檢查身分。

**影響與成立條件**
- 任何人都能使用網站，也能直接呼叫 `/api/weather`，等於免費使用作者的氣象署額度（與 F-07 相關）。
- 天氣資料本身是公開資料，所以不會洩漏機密。

**修補建議**：新增 `src/middleware.ts`，對整站（含 API）做登入檢查，帳密放在環境變數；未設定帳密時拒絕存取（fail closed）。
```ts
export function middleware(req: NextRequest) {
  const user = process.env.SITE_USERNAME, pass = process.env.SITE_PASSWORD;
  if (!user || !pass) return new NextResponse("未設定", { status: 503 });
  const auth = req.headers.get("authorization") ?? "";
  const [u, p] = atob(auth.replace(/^Basic /, "")).split(":");
  if (u === user && p === pass) return NextResponse.next();
  return new NextResponse("需要登入", {
    status: 401,
    headers: { "WWW-Authenticate": 'Basic realm="weather"' },
  });
}
```
實作時帳密比對要用固定時間比較。

**驗證方法**：未登入、密碼錯誤時應回 401，正確帳密回 200。**NOT TESTED**（本階段未修改程式碼）。

---

### F-04　地圖標記以 HTML 字串插入外部資料（XSS 風險）

| 欄位 | 內容 |
|---|---|
| **風險等級** | 低 |
| **分類** | CWE-79 Cross-site Scripting；OWASP A03:2021 |
| **位置** | `src/components/WeatherMap.tsx` 104–114 行（變數在 108–109 行）、131–136 行（變數在 134 行） |
| **來源** | Semgrep `html-in-template-string` ×2，人工確認 |
| **信心程度** | **中**：危險寫法確定存在；但實際被利用必須先竄改上游資料，這點無法驗證 |

**原始碼證據**
```ts
104  const html = `
...
108    <span class="pin-city">${county.name.replace("臺", "台")}</span>
109    <span class="pin-wx" title="${wx}">${wx}</span>
...
116  return L.divIcon({ html, ... });

131  const html = `
...
134    <span ...>${station.stationName}</span>
```
`L.divIcon({ html })` 會把字串當成 HTML 放進頁面。這裡繞過了 React 原本的自動跳脫。

**影響與成立條件**
- 成立條件：氣象署回傳的縣市名、天氣描述或測站名含有 HTML 或腳本。資料是透過 HTTPS 從政府 API 取得，發生機率很低。
- 影響：一旦成立，就能在使用者瀏覽器執行任意腳本。

**修補建議**
```ts
const escapeHtml = (v: unknown) => String(v ?? "")
  .replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;")
  .replace(/"/g, "&quot;").replace(/'/g, "&#39;");

<span class="pin-city">${escapeHtml(county.name.replace("臺", "台"))}</span>
<span class="pin-wx" title="${escapeHtml(wx)}">${escapeHtml(wx)}</span>
<span ...>${escapeHtml(station.stationName)}</span>
```

**驗證方法**：寫單元測試，確認 `escapeHtml('<img src=x onerror="alert(1)">')` 輸出被跳脫的字串；再用含 `<b>` 的假資料渲染地圖，標籤應以文字顯示。**NOT TESTED**。

---

### F-05　外部資料缺值時以假數值補上，且沒有範圍驗證

| 欄位 | 內容 |
|---|---|
| **風險等級** | 中 |
| **分類** | CWE-20 Improper Input Validation；OWASP A04:2021 |
| **位置** | `src/app/api/weather/route.ts` 165–172 行；統計計算 80–83 行 |
| **來源** | 人工審查 |
| **信心程度** | **高**：已確認程式邏輯 |

**原始碼證據**
```ts
169  rainProb: popEl?.time?.[i]?.parameter?.parameterName || "0",
170  minTemp: minTEl?.time?.[i]?.parameter?.parameterName || "22",
171  maxTemp: maxTEl?.time?.[i]?.parameter?.parameterName || "28",
...
80   const maxT = parseFloat(c.currentForecast.maxTemp) || 28;
81   const minT = parseFloat(c.currentForecast.minTemp) || 22;
```

**影響與成立條件**
- 成立條件：氣象署回應缺少欄位或格式改變。
- 影響：網站會顯示「22–28°C、降雨 0%」這種**編造的數值**，使用者無從分辨。另外，超出範圍的值（例如降雨機率 150、最低溫高於最高溫）都不會被擋下。

**修補建議**：移除假預設值，新增驗證函式，不合格的時段直接丟棄。
```ts
function validPeriod(p) {
  const min = Number(p.minTemp), max = Number(p.maxTemp), pop = Number(p.rainProb);
  return [min, max, pop].every(Number.isFinite)
    && min >= -20 && max <= 50 && max >= min
    && pop >= 0 && pop <= 100
    && Date.parse(p.endTime) > Date.parse(p.startTime);
}
```

**驗證方法**：以固定測試資料做邊界測試，例如降雨機率 0、100 應接受，101 應拒絕；最低溫大於最高溫應拒絕；"22abc" 應拒絕；缺欄位應拒絕。**NOT TESTED**。

---

### F-06　備援假資料被標示為成功的即時資料

| 欄位 | 內容 |
|---|---|
| **風險等級** | 中 |
| **分類** | CWE-754 Improper Check for Unusual or Exceptional Conditions；OWASP A04:2021 |
| **位置** | `src/app/api/weather/route.ts` 67–70、98–99、121–135 行 |
| **來源** | 人工審查 |
| **信心程度** | **高**：已確認程式邏輯 |

**原始碼證據**
```ts
68   if (countyList.length === 0) {
69     countyList = generateFallbackCounties();
70   }
...
99     success: true,          // 即使 69 行用了備援資料
...
122  const fallbackCounties = generateFallbackCounties();
124    success: true,
135    error: "CWA API temporarily unavailable, served resilient fallback data.",
```

**影響與成立條件**
- 成立條件：氣象署 API 失敗、逾時，或金鑰失效（例如 F-01 的金鑰被撤銷，但 Vercel 沒設新金鑰）。
- 影響：使用者看到的是程式產生的假天氣，卻顯示成正常資料。走 68–70 行這條路時，回應連 `error` 說明都沒有。從前端 `page.tsx` 39–40 行看，回應會直接拿來顯示，沒有任何提示。這是商業邏輯層面的資料完整性問題。

**修補建議**：使用備援資料時回傳 `success: false` 和說明文字，前端顯示「目前為示意資料」。
```ts
const usedFallback = countyList.length === 0;
if (usedFallback) countyList = generateFallbackCounties();
const payload = {
  success: !usedFallback,
  ...(usedFallback && { error: "目前無法取得即時資料，顯示的是示意資料。" }),
  // ...
};
// page.tsx
if (json.error) setError(json.error);
```

**驗證方法**：在本機不設定（或設錯）金鑰後呼叫 API，應回 `success: false`，且畫面出現提示。**NOT TESTED**。

---

### F-07　`?refresh=true` 可跳過記憶體快取，且對外請求沒有逾時

| 欄位 | 內容 |
|---|---|
| **風險等級** | 低 |
| **分類** | CWE-770 Allocation of Resources Without Limits or Throttling；OWASP A04:2021 |
| **位置** | `src/app/api/weather/route.ts` 21、24–28、43–46 行 |
| **來源** | 人工審查 |
| **信心程度** | **低**：見下方成立條件 |

**原始碼證據**
```ts
21   const forceRefresh = searchParams.get("refresh") === "true";
24   if (!forceRefresh && cachedWeatherData && now - cachedWeatherData.timestamp < CACHE_TTL_MS) {
...
44     fetch(forecastUrl, { next: { revalidate: 600 } }),
45     fetch(stationUrl, { next: { revalidate: 600 } }),
```

**影響與成立條件**
- `refresh=true` 會跳過 16–17 行的記憶體快取，而且沒有任何頻率限制。
- **但** 44–45 行的 `fetch` 設了 `revalidate: 600`，Next.js 的資料快取可能仍會在 10 分鐘內重用回應，所以實際打到氣象署的次數**可能很少**。這點依賴 Next.js 和 Vercel 的快取行為，本階段**沒有驗證**，因此信心低。
- 對外 `fetch` 沒有設逾時；氣象署回應緩慢時，請求會一直佔住伺服器資源。

**修補建議**：限制強制刷新的最短間隔，並加上逾時。
```ts
const MIN_REFRESH_MS = 60_000;
const forceRefresh = searchParams.get("refresh") === "true"
  && (!cachedWeatherData || now - cachedWeatherData.timestamp >= MIN_REFRESH_MS);
fetch(url, { next: { revalidate: 600 }, signal: AbortSignal.timeout(10_000) });
```

**驗證方法**：在本機加上請求計數（或看氣象署平台的使用量），連續呼叫 `?refresh=true` 數次，觀察實際對外請求數。**NOT TESTED**。

---

### F-08　錯誤日誌輸出完整錯誤物件

| 欄位 | 內容 |
|---|---|
| **風險等級** | 低 |
| **分類** | CWE-532 Insertion of Sensitive Information into Log File；OWASP A09:2021 |
| **位置** | `src/app/api/weather/route.ts` 119 行 |
| **來源** | 人工審查 |
| **信心程度** | **低**：錯誤物件是否包含帶金鑰的網址，要看執行時的錯誤內容 |

**原始碼證據**
```ts
118  } catch (error: any) {
119    console.error("CWA API Error:", error);
```

**影響與成立條件**
- 成立條件：拋出的錯誤（或它的 `cause`）裡含有請求網址。網址的查詢參數帶有金鑰（40–41 行）。
- 影響：金鑰可能被寫進 Vercel 的日誌，看得到日誌的人就能取得金鑰。

**修補建議**
```ts
} catch (error: unknown) {
  console.error("[weather] CWA fetch failed:",
    error instanceof Error ? error.name : "UnknownError");
```

**驗證方法**：模擬網路錯誤（例如指向不存在的主機），檢查日誌是否出現 `Authorization=`。**NOT TESTED**。

---

### F-09　相依套件有已知漏洞

| 欄位 | 內容 |
|---|---|
| **風險等級** | 高（npm audit 評為 critical；實際可利用性未驗證） |
| **分類** | CWE-1395 Dependency on Vulnerable Third-Party Component；OWASP A06:2021 |
| **位置** | `package.json`（`"next": "^14.2.23"`）、`package-lock.json`（安裝版本 next 14.2.35） |
| **來源** | npm audit（2026-12-07） |
| **信心程度** | 版本受影響：**高**；本站實際可被利用：**低**（NOT TESTED） |

**工具證據**（npm audit 原始輸出摘要）
| 套件 | 受影響範圍 | 嚴重度 | 修補方式 |
|---|---|---|---|
| next | <=16.3.0-preview.10 | critical | 需升級到 16.5.0（大版本更新） |
| postcss（next 內建） | <=8.5.22 | high | 隨 next 升級 |
| source-map-js | 1.0.0 - 1.2.1 | high | `npm audit fix` |
| postcss-selector-parser | <6.1.5 | moderate | `npm audit fix` |

next 的公告共 26 則，完整清單見 `npm-audit-before.txt`。其中**有一部分**針對本專案沒有使用的功能：Server Actions（`grep "use server"` 無結果）、Middleware（專案沒有 middleware.ts）、Pages Router i18n、`next/image` 元件（`grep "next/image"` 無結果）。但 `next.config.mjs` 設定了 `images.domains`，所以 Image Optimization 端點仍可能存在，相關公告（例如 GHSA-2464-fhr4-w9xw、GHSA-2xp9-vwfh-vxw4、GHSA-h64f-5h5j-jqjh）是否適用**沒有驗證**。

**影響與成立條件**：依各公告而定。專案部署在 Vercel，部分公告針對自架環境，例如 GHSA-p293-qw3h-jr36 只影響 Windows 主機。

**修補建議**
1. 先執行 `npm audit fix`，處理不破壞相容性的 source-map-js、postcss-selector-parser。
2. 如果沒用到圖片最佳化，刪掉 `images.domains` 以縮小攻擊面。
3. 規劃升級到 Next.js 16。這是大版本更新，要確認 react-leaflet 等套件相容，並重新測試整站。

**驗證方法**：修補後重跑 `npm audit`，比較前後數量；逐則確認剩下的公告是否適用本站。**NOT TESTED**。

---

## 5. 修補優先順序

| 順序 | Finding | 理由 | 需改程式碼 |
|---|---|---|---|
| 1 | **F-01** | 金鑰已公開三個月；撤銷金鑰不用改程式就能消除風險 | 撤銷：不用；移除寫死金鑰：要 |
| 2 | F-09 | critical 等級；`npm audit fix` 成本低 | 要（套件） |
| 3 | F-06 | 使用者會把假資料當真；撤銷金鑰後最容易觸發 | 要 |
| 4 | F-05 | 與 F-06 同一區塊，可以一起修 | 要 |
| 5 | F-03 | 作業指定的檢查重點 | 要 |
| 6 | F-08 | 改一行，避免金鑰進日誌 | 要 |
| 7 | F-04、F-02 | 縱深防禦 | 要 |
| 8 | F-07 | 先驗證實際影響，再決定要不要修 | 視驗證結果 |

---

## 6. 尚未測試的項目（NOT TESTED）

| 項目 | 原因 |
|---|---|
| 所有 Finding 的修補驗證 | 本階段只做唯讀分析，沒有修改程式碼 |
| Vercel 正式站實際回傳的 HTTP 標頭（F-02） | 需要對正式站發送請求，本階段未做網路測試 |
| `?refresh=true` 實際打到氣象署的次數（F-07） | 需要執行網站並觀察；與 Next.js 資料快取行為有關 |
| 錯誤日誌是否真的含有金鑰（F-08） | 需要實際觸發錯誤並檢查日誌 |
| Next.js 公告在本站的實際可利用性（F-09） | 需要逐則分析並在測試環境重現 |
| F-01 金鑰目前是否仍然有效 | 不應拿外洩的金鑰去測試；請在氣象署平台確認 |
| Vercel 專案設定（環境變數、存取保護、Preview 部署權限） | 本次只檢查程式碼，沒有登入 Vercel 後台 |
| 動態掃描（DAST），例如 OWASP ZAP | 不在本階段範圍 |
| 完整 git 歷史的機密掃描（gitleaks、trufflehog 等工具） | 本次只用 `git log -S` 搜尋已知金鑰，其他機密可能漏掉 |
| npm audit 結果是否有新公告 | 掃描在 2026-12-07 執行，交作業前建議重跑一次 |

---

## 7. 限制與反思

- **工具沒有告警，不代表沒有風險。** 最嚴重的 F-01 是人工審查發現的，Semgrep 的 secrets 規則沒有抓到。
- Semgrep 主要比對寫法，看不懂商業邏輯，F-05、F-06 這類資料完整性問題只能靠人工判讀。
- 本報告所有行號都以 commit `cc89819` 為準；程式碼更新後行號可能改變。
- 標示「信心低」的項目（F-07、F-08，以及 F-09 的可利用性），需要實際執行網站才能確認。
- AI（Claude）協助執行掃描和整理結果；每一筆 Finding 的程式碼和行號都已對照原始碼。

## 附錄：重現指令

```bash
git clone https://github.com/meimei1000103-dotcom/0921Temp.git && cd 0921Temp
git checkout cc89819
git clone --depth 1 https://github.com/semgrep/semgrep-rules.git ../rules
semgrep --metrics=off --config ../rules/typescript --config ../rules/javascript \
        --config ../rules/generic/secrets .
npm audit --package-lock-only
grep -rnE "CWA-[0-9A-F]{8}" src
git log --format='%h %ad %s' --date=short -S "CWA-55FD"   # 找出金鑰加入的 commit
```
