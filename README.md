# Vườn Sớm — Fresh Market

Fresh agricultural produce e-commerce web application built for **COMP1802 — Web Design** using **Angular 21** and **Bootstrap 5**, featuring 12 products, 6 curated combos, per-account carts, checkout with Vietnam two-tier administrative addresses, and local account management.

- **Repository:** https://github.com/remyvnkhiemtruong/vuon-som-fresh-market
- **Live Demo:** https://remyvnkhiemtruong.github.io/vuon-som-fresh-market/
- **Tech Stack:** Angular 21, Bootstrap 5, JavaScript, Node.js 22.12+, Playwright
- **Author:** Truong Minh Khiem (`RemyVN`)

---

## Features

- **Product & Combo Discovery:** Accent-insensitive search by name, category, or origin; price/origin filters and sorting persisted in URL query parameters.
- **Cart & Checkout:** Per-item quantities (1–50), selectable checkout items, automatic shipping fee calculation (25,000 ₫ up to 250,000 ₫; free above 250,000 ₫), and two-tier Vietnamese administrative address selector (34 provincial units and 3,321 commune/ward units, including 2026 administrative updates).
- **Local Accounts & Recovery:** Demo login/profile management, saved address book, order history snapshots, and versioned `localStorage` persistence under the `comp1802:organic:` prefix with crash-safe cart merge and address migration.

---

## Directory Structure

```text
vuon-som-fresh-market/
├── index.html, products.html, combos.html, product.html   # Storefront & catalog templates
├── cart.html, checkout.html, order-success.html           # Cart & order flow templates
├── account.html, login.html, register.html, change-password.html
├── about.html, contact.html, feedback.html
├── src/                                                   # Angular components (app.mjs, product-grid.html)
├── js/                                                    # Catalog data, state/migration, storefront & address logic
├── data/                                                  # Source administrative division JSON data
├── scripts/, tests/, docs/                                # Build/check utilities, tests & handover docs
└── css/, images/, fonts/                                  # Styles and local assets
```

---

## Getting Started

Requires **Node.js 22.12+**.

```bash
git clone https://github.com/remyvnkhiemtruong/vuon-som-fresh-market.git
cd vuon-som-fresh-market
npm install
npm start
```

Open `http://127.0.0.1:8000`. Run `npm run build` to generate the static bundle in `dist/`.

---

## Testing & Administrative Data Updates

```bash
npm test
node scripts/build-administrative-data.cjs --check
npm run test:browser
```

- `test:browser` runs Chrome checks across 320–2560 px viewports and saves screenshots to `docs/screenshots/`.
- After updating source JSON files in `data/`, rebuild and validate with:
  ```bash
  node scripts/build-administrative-data.cjs
  node scripts/build-administrative-data.cjs --check
  ```

---

## Deployment & Limitations

Deployed to GitHub Pages (`dist/`) via GitHub Actions using relative `.html` paths compatible with `/vuon-som-fresh-market/`.

- All data is stored locally in browser `localStorage` (no backend, real payment processing, or cross-device sync). Do not enter real passwords or sensitive personal information.
- Image attributions and asset licenses are documented in [images/SOURCES.md](images/SOURCES.md). See [LICENSE](LICENSE) for code license details.
