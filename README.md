<div align="center">

<img src="assets/banner.svg" alt="StatSigCalculator" width="100%"/>

</div>
<div align="center">

[![線上試用 Live Demo](https://img.shields.io/badge/線上試用-Live_Demo-0d4f5e?style=for-the-badge&logo=githubpages&logoColor=white)](https://tewei02.github.io/StatSigCalculator/)

</div>
**Language:** [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-%E4%B8%AD%E6%96%87%E7%89%88-blue?style=flat-square)](README.md) [![English](https://img.shields.io/badge/English-English-blue?style=flat-square)](README.en.md)

# StatSigCalculator

A/B Test 統計顯著性與樣本數計算器：輸入基準轉換率、最小可偵測效應（MDE）、顯著水準與統計檢定力，即時算出實驗需要的最小樣本數，不用再靠猜。

## 線上試用

<https://tewei02.github.io/StatSigCalculator/>

## 功能特色

- **樣本數計算**：依基準轉換率、最小可偵測效應（MDE）、顯著水準（alpha）與統計檢定力（power）計算所需樣本數。
- **即時結果**：拖動滑桿調整參數，結果立即更新。
- **白話解讀**：用淺白文字說明數字對你的實驗代表什麼。
- **響應式設計**：桌面與手機皆可使用。
- **可安裝 PWA**：加到主畫面後離線可用；計算完全在瀏覽器端進行，資料不會離開裝置。

## 統計參數

| 參數 | 說明 | 典型值 |
|------|------|--------|
| Alpha (α) | 第一型錯誤率，偽陽性的機率 | 0.05 |
| Power (1-β) | 偵測到真實效應的機率 | 0.80 |
| 基準轉換率 | 目前的轉換率 | 例如 10% |
| MDE | 最小可偵測效應（絕對提升） | 例如 2% |

## 快速開始

線上版直接開啟上方連結。本機開發需要 Node.js 18+ 與 TypeScript 5.x：

```bash
git clone https://github.com/TeWei02/StatSigCalculator.git
cd StatSigCalculator
npm install
npm run dev
```

正式版建置與預覽：

```bash
npm run build
npm run preview
```

## 部署

每次推送到 `main` 會觸發 `.github/workflows/pages.yml`，以 Vite 建置後將 `dist/` 發布到 GitHub Pages。Vite 的 `base` 設為 `/StatSigCalculator/` 以符合倉庫名稱；manifest 與 service worker 使用相對路徑，在該子路徑下仍可正常運作。

## 專案結構

```
StatSigCalculator/
├── src/
│   ├── App.tsx          # 主應用邏輯
│   ├── main.tsx         # 入口與 service worker 註冊
│   └── index.css        # 全域樣式
├── public/
│   ├── icons/           # PWA 與 favicon 素材（192/512/apple-touch/32）
│   ├── favicon.svg
│   ├── manifest.json    # Web app manifest
│   └── sw.js            # 離線優先 service worker
├── .github/workflows/
│   ├── ci.yml           # Lint 與建置檢查
│   └── pages.yml        # 建置並部署到 GitHub Pages
├── docs/                # 文件
├── assets/              # README 橫幅等素材
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js
├── postcss.config.js
├── LICENSE
├── README.md
└── README.en.md
```

## 技術棧

| 層級 | 技術 |
|------|------|
| 框架 | React 19 + TypeScript 5 |
| 建置 | Vite 7 |
| 樣式 | Tailwind CSS 4 |
| 處理 | PostCSS + Autoprefixer |
| 交付 | GitHub Pages + Service Worker（離線外殼） |

## 授權

MIT License，詳見 [LICENSE](LICENSE)。
