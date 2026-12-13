<div align="center">

<img src="assets/banner.svg" alt="StatSigCalculator" width="100%"/>

</div>
<div align="center">

[![線上試用 Live Demo](https://img.shields.io/badge/線上試用-Live_Demo-0d4f5e?style=for-the-badge&logo=githubpages&logoColor=white)](https://tewei02.github.io/StatSigCalculator/)

</div>
**Language:** [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-%E4%B8%AD%E6%96%87%E7%89%88-blue?style=flat-square)](README.md) [![English](https://img.shields.io/badge/English-English-blue?style=flat-square)](README.en.md)

# StatSigCalculator

An A/B test statistical significance and sample size calculator. Enter your baseline conversion rate, minimum detectable effect (MDE), significance level, and statistical power, and instantly get the minimum sample size your experiment needs, no more guessing.

## Live Demo

<https://tewei02.github.io/StatSigCalculator/>

## Features

- **Sample size calculation** from baseline conversion rate, minimum detectable effect (MDE), significance level (alpha), and statistical power.
- **Real-time results** that update instantly as you adjust the sliders.
- **Plain-language interpretation** of what the numbers mean for your experiment.
- **Responsive design** for desktop and mobile.
- **Installable PWA**: add to home screen and use offline. The calculator is fully client-side, so no data ever leaves the device.

## Statistical Parameters

| Parameter | Description | Typical Value |
|-----------|-------------|---------------|
| Alpha (α) | Type I error rate, probability of a false positive | 0.05 |
| Power (1-β) | Probability of detecting a true effect | 0.80 |
| Baseline Rate | Current conversion rate | e.g. 10% |
| MDE | Minimum detectable effect (absolute lift) | e.g. 2% |

## Quick Start

Open the live demo above. Local development needs Node.js 18+ and TypeScript 5.x:

```bash
git clone https://github.com/TeWei02/StatSigCalculator.git
cd StatSigCalculator
npm install
npm run dev
```

Build and preview for production:

```bash
npm run build
npm run preview
```

## Deployment

Every push to `main` triggers `.github/workflows/pages.yml`, which builds the app with Vite and publishes the `dist/` output to GitHub Pages. The Vite `base` is set to `/StatSigCalculator/` to match the repository name; the manifest and service worker use relative paths so they keep working under that sub-path.

## Project Structure

```
StatSigCalculator/
├── src/
│   ├── App.tsx          # Main application logic
│   ├── main.tsx         # Entry point and service worker registration
│   └── index.css        # Global styles
├── public/
│   ├── icons/           # PWA and favicon assets (192/512/apple-touch/32)
│   ├── favicon.svg
│   ├── manifest.json    # Web app manifest
│   └── sw.js            # Offline-first service worker
├── .github/workflows/
│   ├── ci.yml           # Lint and build check
│   └── pages.yml        # Build and deploy to GitHub Pages
├── docs/                # Documentation
├── assets/              # README banner and assets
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

## Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | React 19 + TypeScript 5 |
| Build | Vite 7 |
| Styling | Tailwind CSS 4 |
| Processing | PostCSS + Autoprefixer |
| Delivery | GitHub Pages + Service Worker (offline shell) |

## License

MIT License. See [LICENSE](LICENSE).
