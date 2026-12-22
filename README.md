# 📸 iPhoto | 個人攝影空間

> 用照片記錄心情感受

一個輕量級、無需建置流程（No-Build）、**零額外 AI 與付費 API 費用**的單頁應用程式（SPA）個人攝影藝廊。
基於原生 ES Module + React 18 + `htm` 與 Firebase 構建，支援瀏覽器端免費壓縮與縮圖、本地快取省配額、EXIF 自動讀取、免 API Key 多圖層足跡地圖與時間軸日曆檢視。

🔗 **[線上展示 (Demo)](https://gavintux.github.io/yi/linkcphoto.html)**

---

## ✨ 功能特色

* **極速無編譯架構 (No-Build & Zero-Babel)**：全站僅需單一 HTML 檔案，使用瀏覽器原生 `<script type="module">` 搭配極輕量 `htm`（約 600 bytes），徹底移除肥大的 Babel Standalone，開頁更流暢。
* **省錢配額優化（0 額外 AI / API 費用）**：
  * **純瀏覽器端免費壓縮與縮圖**：上傳時先由原檔讀取 EXIF，再透過 Canvas 自動產生高畫質 WebP/JPEG 主圖（長邊 1920px）與 480px 輕量縮圖，節省約 **85%～95%** Firebase Storage 空間與下載流量，並自動附加 1 年期 `Cache-Control`。
  * **Firestore 本地 TTL 快取**：採用一次性 `getDocs` 搭配 `localStorage` 10 分鐘快取取代高耗能的常駐監聽，期間內重整或回訪 **0 次 Firestore Read**（並提供一鍵手動同步按鈕）。
  * **刪除同步清理雲端圖檔**：刪除照片紀錄時自動清除對應的 Firebase Storage 主圖與縮圖，不留孤兒檔案。
* **企業級免費安全驗證**：
  * 全面移除前端明文密碼與 `localStorage` 偽裝登入，改用 **Firebase Authentication（Email/Password，免費方案即完全免費）**。
  * 附帶生產級 [firestore.rules.example](./firestore.rules.example) 與 [storage.rules.example](./storage.rules.example) 安全規則範本（零額外規則讀取成本、防 XSS、防目錄列舉、防寫入灌水）。
* **智慧 EXIF 與免費定位（按需載入）**：僅在管理員選擇照片時才載入 `exif-js`，自動擷取相機、鏡頭、快門、光圈、ISO、EV、海拔、溫氣壓與 GPS，並透過免費 OpenStreetMap Nominatim 反查中文地點。
* **多元瀏覽模式**：
  * 🖼️ **瀑布流畫廊**：RWD 響應式佈局、支援 `OR` 與 `-排除` 布林搜尋、常用標籤篩選，燈箱支援鍵盤 `ESC` 與左右鍵切換。
  * 🗺️ **免 API Key 足跡地圖**：點擊地圖時才按需載入 Leaflet + MarkerCluster，內建 5 種**完全免費無浮水印**圖層（標準 OSM、地形 OpenTopoMap、簡約白 Esri Light、深色 CSS Dark、衛星 Esri Imagery）。
  * 📅 **日曆視圖**：支援年/月快速跳轉與本地時區今日標記。
* **分享與下載**：支援自動加浮水印下載、一鍵複製 Obsidian Markdown 圖片語法、分享至 Facebook / LINE / Instagram。

---

## 🛠 技術架構

* **Frontend**: React 18 + `htm`（原生 ES Module，無需 Babel / Webpack / Vite）
* **Styling**: Tailwind CSS（via CDN）
* **Backend / Database**: Google Firebase（Firestore + Storage + Authentication）
* **Authentication**: Firebase Auth Email/Password（管理員）＋ 公開唯讀（訪客免登入）
* **Maps**: Leaflet.js + MarkerCluster（按需載入）& OpenStreetMap / OpenTopoMap / Esri 免 Key 圖資
* **Utilities**: `exif-js@2.3.0`（按需載入）、Lucide React、瀏覽器原生 Canvas API

---

## 🚀 安裝與詳細設定指南

由於本專案為單一 HTML 架構，您不需要執行 `npm install` 或任何編譯指令。請依照以下步驟設定 Firebase 後端服務。

### 步驟 1：取得程式碼

Clone 本專案或直接下載 `iphoto.html`：

```bash
git clone https://github.com/gavintux/iPhoto.git
```

### 步驟 2：建立 Firebase 專案並取得設定

1. 前往 [Firebase Console](https://console.firebase.google.com/) 並登入 Google 帳號。
2. 點擊 **「新增專案」**，輸入名稱並建立。
3. 進入專案首頁，點擊 **Web 圖示 (`</>`)**，輸入應用程式暱稱（不需勾選 Firebase Hosting），點擊 **「註冊應用程式」**。
4. 複製畫面上的 `firebaseConfig` 物件內容備用。

### 步驟 3：啟用 Firebase 服務與安全規則（⚠️ 關鍵步驟）

1. **啟用 Authentication（電子郵件/密碼）**
   * 左側選單：**建構 > Authentication > 開始使用**。
   * 在 **Sign-in method（登入方式）** 啟用 **電子郵件/密碼（Email/Password）**。
   * 切換至 **Users（使用者）** 分頁，點擊 **新增使用者** 建立您的管理員 Email 與密碼，並複製該帳號的 **User UID**。
   * （選做）於 **Settings > Authorized domains** 加入您的部署網域（如 `yourname.github.io`）。

2. **啟用 Firestore Database 並部署安全規則**
   * 左側選單：**建構 > Firestore Database > 建立資料庫**，位置建議選擇 `asia-east1`（台灣），以 **正式環境模式（Production mode）** 建立。
   * 打開本專案中的 [firestore.rules.example](./firestore.rules.example)，將 `REPLACE_WITH_YOUR_ADMIN_UID` 替換為您的管理員 **User UID**。
   * 複製內容貼至 **Firestore Database > Rules** 並點擊 **Publish（發佈）**。

3. **啟用 Storage 並部署安全規則**
   * 左側選單：**建構 > Storage > 開始使用**，以 **正式環境模式** 建立。
   * 打開本專案中的 [storage.rules.example](./storage.rules.example)，將 `REPLACE_WITH_YOUR_ADMIN_UID` 替換為您的管理員 **User UID**。
   * 複製內容貼至 **Storage > Rules** 並點擊 **Publish（發佈）**。

### 步驟 4：設定 `iphoto.html`

使用文字編輯器打開 `iphoto.html`，找到頂部的 `SITE_CONFIG` 區塊，填入您的網站資訊與步驟 2 取得的 Firebase 設定：

```javascript
const SITE_CONFIG = {
    // 1. 網站基本資訊與 SEO
    seo: {
        title: "iPhoto",
        siteName: "您的相簿名稱",
        description: "我的個人攝影空間...",
        keywords: "攝影, 旅行, 相簿",
        author: "您的名字",
        logoImage: "https://您的Logo圖片網址（可留空）",
        logoLink: "https://您的個人網站",
        portalLink: "https://您的入口網站"
    },

    // 3. Firebase 設定（填入步驟 2 取得的資訊）
    firebase: {
        apiKey: "您的_API_KEY",
        authDomain: "您的專案ID.firebaseapp.com",
        projectId: "您的專案ID",
        storageBucket: "您的專案ID.firebasestorage.app",
        messagingSenderId: "您的_SENDER_ID",
        appId: "您的_APP_ID",
        measurementId: "您的_MEASUREMENT_ID"
    },

    // 4. 系統與省錢快取設定
    system: {
        collectionName: 'iphotos_v1',
        adminEmails: [],           // 選填：限制管理員 Email 白名單（真正權限由 Rules 的 UID 控制）
        itemsPerPage: 12,
        cacheTTLMinutes: 10,       // 本地快取分鐘數（期間重整 0 次 Firestore Read）
        maxFetchLimit: 500,        // 單次讀取上限保護
        imageOptimization: {
            enabledByDefault: true, // 上傳自動壓縮（WebP/JPEG + 480px 縮圖）
            maxDimension: 1920,
            quality: 0.85,
            thumbMaxDimension: 480,
            thumbQuality: 0.78,
            maxUploadFileSizeMB: 25
        }
    }
};
```

> ⚠️ **安全提醒**：請勿將已填入真實 UID 的 `.rules` 檔上傳至公開 GitHub Pages 根目錄，只需保留範本或貼到 Firebase Console 即可；同時建議在 Google Cloud Console 為 Web API Key 設定 HTTP Referrer 白名單。

### 步驟 5：部署

將修改後的 `iphoto.html`（可依需求重新命名為 `index.html`）上傳至 **GitHub Pages**、**Cloudflare Pages**、**Vercel**、**Netlify** 或任何靜態網頁空間即可使用。

---

## 📖 使用說明

### 登入管理員模式

1. 點擊網頁左上角的 **鎖頭圖示 (🔒)**。
2. 輸入您在 Firebase Authentication 建立的 **管理員 Email 與密碼**。
3. 登入成功後，右上角會出現 **「新增」** 按鈕，每張照片卡片與燈箱也會顯示編輯與刪除按鈕。

### 上傳照片

1. 點擊 **「新增」** 按鈕進入上傳頁面。
2. 選擇照片檔案（系統會自動按需載入 EXIF 並反查免費 OSM 地點資訊）。
3. 預設開啟 **「免費瀏覽器端壓縮最佳化」**，會自動壓縮主圖並產生縮圖以節省 85%～95% 空間與流量（若想保留原檔亦可取消勾選）。
4. 填寫標籤與拍攝/欣賞心得後，點擊 **「發佈照片」**。

---

## 📂 專案結構

```text
/
├── iphoto.html              # 核心單檔應用（原生 ES Module + React 18 + htm）
├── firestore.rules.example  # Firestore 生產級安全規則範本（零額外讀取費用）
├── storage.rules.example    # Storage 生產級安全規則範本（防目錄列舉與 SVG XSS）
└── README.md                # 說明與部署文件
```

---

## 🤝 貢獻指南

歡迎任何形式的貢獻！如果您有好的想法：

1. Fork 本專案
2. 創建您的 Feature Branch (`git checkout -b feature/AmazingFeature`)
3. 提交您的變更 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 開啟 Pull Request

## 📄 授權聲明

本專案採用 MIT License 授權。

## 📮 聯絡與贊助 (Support)

如果您喜歡這個專案，歡迎透過以下方式聯繫作者或給予支持：

* **作者**: Linkc
* **個人網站**: [Linkc Portal](https://gavintux.github.io/yi/)
* **Blog**: [Linkc's Blog](https://2blog.ilc.edu.tw/linkc/)

<a href="https://www.buymeacoffee.com/gavintux" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" style="height: 60px !important;width: 217px !important;" ></a>
