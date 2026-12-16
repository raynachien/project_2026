# project_2026 — 學習歷程筆記展示與個人履歷 SPA

收錄 2026 年秋季至冬季前端切版、JavaScript API 串接、Bootstrap 表格、表單互動、CRUD 系統、Vue.js 練習、Flask 代辦事項與個人履歷 SPA 的 GitHub Pages 學習歷程專案。

- 線上展示首頁：[https://raynachien.github.io/project_2026/](https://raynachien.github.io/project_2026/)
- 個人履歷主檔：`20261110-SPA.html`

## 技術堆疊

- **前端標記與樣式**：HTML5、CSS3（CSS 變數、Flexbox、Grid、玻璃擬態、RWD）、Bootstrap
- **前端互動與框架**：JavaScript (ES6+)、Vue.js、`WOW.js`、`Animate.css`、`counterup2`
- **後端與外部整合**：Flask（Python 相關練習）、Font Awesome、Google Maps Embed、政府 OpenData 資源

## 環境需求

- **靜態頁面預覽**：現代瀏覽器（Chrome、Edge、Safari、Firefox）及本機靜態伺服器（如 VS Code Live Server）
- **Flask 練習（`todos - 代辦事項(Flask)`）**：Python 3.x、`pip` 與 Flask 套件環境（若涉及後端 API 路由，建議搭配本機或測試伺服器啟動）
- **版本控管與部署**：Git、GitHub / GitHub Pages

## 安裝與執行

1. 下載或 Clone 儲存庫至本機：

   ```bash
   git clone https://github.com/raynachien/project_2026.git
   cd project_2026
   ```

2. 啟動靜態首頁與履歷頁：
   - 使用 VS Code Live Server 或任意靜態伺服器開啟 `index.html` 與 `20261110-SPA.html`（避免直接以 `file://` 開啟時遇到部分外部資源或跨來源限制）。
3. 執行 Flask 代辦事項練習（若該子專案包含於 repo 中）：
   - 進入對應資料夾安裝相依套件並啟動 Flask 開發伺服器，再依頁面設定確認前端請求位址。

## 使用方式

- 從 `index.html`（線上首頁）瀏覽全部 16 項課程與專題練習紀錄，依日期快速切換至各練習頁。
- 在 `20261110-SPA.html` 中透過上方導覽列跳轉至履歷各區塊，或開啟註冊／登入 Modal 檢視介面互動。
- 若修改既有練習檔名或新增課程作業，請同步更新 `index.html` 連結與本檔案的收錄清單。

## 頁面區塊結構

### 1. 學習歷程首頁（`index.html`）

- 標題區：學習歷程筆記展示
- 練習清單（依更新時間排序）：
  - `2026/09/23` HTML與CSS排版練習
  - `2026/09/29` JavaScript語法練習 - OpenData地方美食資料
  - `2026/10/01` Bootstrap練習 - OpenData地方美食資料
  - `2026/10/06` BS-table練習 - OpenData地方美食資料
  - `2026/10/06` ch6. Bootstrap 切版
  - `2026/10/08` BS切版 - OpenData地方美食資料
  - `2026/10/08` ch7. flex
  - `2026/10/13` 時間軸 (Timeline) 練習
  - `2026/10/15` ch8. Forms表單
  - `2026/10/15` 表單排版練習 (JS)
  - `2026/11/10` SPA - 個人履歷排版練習
  - `2026/11/26` CH8-表單-CRUD練習 企業級 ERP 產品管理系統
  - `2026/12/09` Vue - 入門練習
  - `2026/12/09` Vuejs 練習 - 麥當勞點餐系統
  - `2026/12/10` todos - 代辦事項
  - `2026/12/16` todos - 代辦事項(Flask)

### 2. 個人履歷 SPA（`20261110-SPA.html`）

- `#s01` 社群連結列、`#s02` 導覽列與註冊／登入 Modal、`#s03` 幻燈片輪播
- `#s04` 業務戰績看板、`#s06` 關於我、`#s05` 工作理念與特質、`#s08` 學經歷介紹、`#s15` 置中時間軸
- `#s12` 專長及技能、`#s13` 專業認證、`#s14` 專業培訓
- `#s07` 精選作品集、`#s09` 聯絡表單與 Google Maps、`#s10` 未來願景與職涯發展、`#s11` 頁尾

## 專案目錄

```text
project_2026/
├── index.html                                         # 學習歷程筆記展示首頁
├── 20260923-AI-1-2 AI RWD-2 套用CSS.html              # HTML 與 CSS 排版練習
├── 20260929-javascript-travel food-AI美化.html        # JS 語法練習 - OpenData 地方美食
├── 20261001-BS-1.html                                 # Bootstrap 練習 - OpenData 地方美食
├── 20261006-BS-table.html                             # BS-table 練習 - OpenData 地方美食
├── 20261006-ch6-bootstrap 切版.html                   # ch6. Bootstrap 切版
├── 20261008-ex1.html                                  # BS 切版 - OpenData 地方美食
├── 20261008-ch7-flex.html                             # ch7. flex   
├── 20261013-ch7-flex-ex01.html                        # 時間軸 (Timeline) 練習
├── 20261015-ch8-forms.html                            # ch8. Forms表單
├── 20261015-ch8-forms-ex01-AI.html                    # 表單排版練習 (JS)
├── 20261110-SPA.html                                  # SPA - 個人履歷排版練習
├── 20261126-ch8-forms-CRUD-home.html                  # CH8-表單-CRUD練習 企業級 ERP 產品管理系統
├── 20261209-Vuejs.html                                # Vue - 入門練習
├── 20261209-Vuejs-ex01-AI.html                        # Vuejs 練習 - 麥當勞點餐系統
├── 20261210-Vuejs-todos.html                          # todos - 代辦事項
├── 20261210-Vuejs-todos-use-member.html               # todos - 代辦事項(Flask)
├── CSS/
│   ├── bootstrap.min.css
│   ├── all.min.css
│   └── 20260924.css
├── js/
│   ├── bootstrap.bundle.min.js
│   └── wow.min.js
├── images/
│   ├── rooftop-8 AI.jpg
│   ├── AIPic-1.jpg
│   ├── cowork.jpg
│   ├── Gemini_Generated_Image_vhq1tavhq1tavhq1.jpg
│   └── cat.avif
└── README.md
```

## 授權條款

本專案為個人學習歷程與作品展示用途；部分頁面版權標示為 `© 2026 Rayna's Portfolio. All Rights Reserved.`。


## 專業技能成長

### 總覽指標

| 面向 | 涵蓋技術數 | 階段熟練度 | 量化進度 | 主要驗證場景 |
| :--- | :---: | :--- | :--- | :--- |
| 前端標記、版面與視覺 | 5 | 進階應用 | `◆ ◆ ◆ ◆ ◇` (4.5/5) | RWD 切版、Flexbox／Grid、玻璃擬態、設計規範轉譯 |
| 前端框架與互動套件 | 5 | 實作整合 | `◆ ◆ ◆ ◆ ◇` (4/5) | ES6+ 邏輯、Vue.js 互動、Modal、滾動動畫與計數器 |
| 後端框架與語言 | 3 | 入門至整合 | `◆ ◆ ◆ ◇ ◇` (3.5/5) | Python 腳本、Flask 代辦事項、Laravel MVC 訓練 |
| 外部資源與服務串接 | 3 | 實作應用 | `◆ ◆ ◆ ◆ ◇` (4/5) | 政府 OpenData API 串接、地圖嵌入與圖示系統整合 |

### 前端技能明細

| 技術／工具 | 應用範疇 | 階段熟練度 | 量化進度 | 具體產出／能力指標 |
| :--- | :--- | :--- | :--- | :--- |
| HTML5 | 網頁結構 | 核心基礎 | `★ ★ ★ ★ ☆` (90%) | 語意化標記、表單欄位與多區塊 SPA 骨架 |
| CSS3（變數／Flex／Grid／玻璃擬態／RWD） | 視覺與排版 | 核心主力 | `★ ★ ★ ★ ☆` (90%) | 自訂主題變數、響應式網格、時間軸與視覺特效 |
| Bootstrap | UI 框架 | 熟練應用 | `★ ★ ★ ★ ☆` (85%) | 卡片流、表格組件（BS-table）、Navbar 與 Modal |
| JavaScript (ES6+) | 互動邏輯 | 實作應用 | `★ ★ ★ ★ ☆` (80%) | DOM 操作、非同步資料渲染、表單驗證與事件控管 |
| Vue.js | 前端框架 | 進階學習 | `★ ★ ★ ☆ ☆` (70%) | 入門元件練習與互動應用（如點餐系統／代辦清單） |
| WOW.js / Animate.css / counterup2 | 動畫與特效 | 套件整合 | `★ ★ ★ ★ ☆` (80%) | 視差／進場動畫與 IntersectionObserver 計數觸發 |
| Figma | 介面設計 | 設計協作 | `★ ★ ★ ☆ ☆` (75%) | 介面版型規劃、色彩與間距規範轉譯為前端樣式 |

### 後端與外部整合明細

| 技術／資源 | 應用範疇 | 階段熟練度 | 量化進度 | 具體產出／能力指標 |
| :--- | :--- | :--- | :--- | :--- |
| Python | 程式基礎 | 基礎開發 | `★ ★ ★ ☆ ☆` (70%) | 資料處理、腳本撰寫與後端練習基礎 |
| Flask | 後端微框架 | 實作練習 | `★ ★ ★ ☆ ☆` (70%) | 代辦事項（Todos）應用路由與請求處理 |
| Laravel | 後端 MVC 框架 | 課程訓練 | `★ ★ ★ ☆ ☆` (65%) | MVC 架構、路由與視圖開發訓練 |
| Font Awesome | 圖示資源 | 元件整合 | `★ ★ ★ ★ ☆` (90%) | 圖示系統統一與互動按鈕視覺標示 |
| Google Maps Embed | 地圖服務 | 服務嵌入 | `★ ★ ★ ★ ☆` (80%) | 聯絡區塊地圖整合與響應式容器配置 |
| 政府 OpenData 資源 | 開放資料 API | 資料串接 | `★ ★ ★ ★ ☆` (80%) | 開放資料擷取、篩選與前端列表／表格呈現 |


