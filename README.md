# The Dog Meme Collective — Business Dashboard

A lightweight, single-file business dashboard for tracking products, margins, orders, social posts, expenses, and designs across Etsy and Shopify.

Built with plain HTML, CSS, and JavaScript — no framework, no server, no dependencies. Runs entirely in the browser and saves data locally.

---

## Live dashboard

👉 [View dashboard](https://yourusername.github.io/dmc-dashboard)

*(Replace with your actual GitHub Pages URL after publishing)*

---

## Features

- **Products & margins** — all 20 active products with real-time margin calculations, color-coded health indicators, and recommended price adjustments targeting 40%+ margin
- **Orders** — log sales by product and channel (Etsy or Shopify), auto-calculates revenue, cost, and profit per sale
- **Social posts** — track content across Facebook, Instagram, TikTok, and Pinterest with engagement metrics
- **Expenses** — monthly subscription tracker with running total and annual projection
- **Designs** — log new designs with creation tool, series, status, and Google Drive links
- **localStorage** — all data you enter saves automatically in your browser and persists between visits

---

## How to update product data

Product prices and costs are stored directly in the HTML file. When you change prices in Shopify or Printify, update the dashboard to match:

1. Open `index.html` in any text editor
2. Find the `const PRODUCTS = [` array near the bottom of the file (inside the `<script>` tag)
3. Locate the product you want to update — each product looks like this:

```js
{id:'p1', title:'VIP Frenchie Treat Club T-Shirt', series:'VIP', price:27.99, base:7.95, ship:4.99, img:'...'},
```

4. Update the relevant fields:
   - `price` — your selling price on Etsy/Shopify
   - `base` — Printify base cost (find this in Printify → My Products → Variants)
   - `ship` — estimated Printify shipping cost
5. Save the file
6. Commit and push to GitHub — the live dashboard updates automatically

### Adding a new product

Copy any existing product line, give it a new unique `id` (e.g. `p21`), and update all fields:

```js
{id:'p21', title:'Your New Product', series:'VIP', price:24.99, base:7.95, ship:4.99, img:'https://your-image-url.jpg'},
```

---

## Series codes

| Code | Series |
|------|--------|
| `VIP` | VIP Treat Club (dog meme designs) |
| `FS` | Full Send (motocross designs) |
| `—` | Unbranded / other |

---

## Margin guide

| Margin | Status | Action |
|--------|--------|--------|
| 40%+ | 🟢 Healthy | No change needed |
| 25–40% | 🟡 Acceptable | Consider raising price slightly |
| Under 25% | 🔴 Needs fix | Raise price or find cheaper print provider |

The dashboard calculates margins using:
- **Etsy fees**: 6.5% transaction fee + 3% payment processing + $0.20 listing fee per sale
- **Shopify fees**: 5% transaction fee + 3% payment processing

Switch between channels using the dropdown on the Products tab to see how margins differ.

---

## Data persistence

All orders, expenses, social posts, and designs are saved in your browser's `localStorage` under the key prefix `dmc_v1_`. This means:

- ✅ Data persists between browser sessions
- ✅ Data survives page refreshes and computer restarts
- ⚠️ Data is browser-specific — it won't sync between devices
- ⚠️ Clearing browser data/cache will erase it

**Tip:** Export important data periodically by copying it from the dashboard into your Google Sheet tracker.

---

## Platform connections

| Platform | Connection | Notes |
|----------|-----------|-------|
| Shopify | Manual sync | Update `PRODUCTS` array when prices change |
| Etsy | Manual log | Log orders in the Orders tab |
| Printify | Manual | Update `base` cost in `PRODUCTS` array |
| Facebook | Manual log | Track posts in Social tab |
| Instagram | Manual log | Track posts in Social tab |
| TikTok | Manual log | Track posts in Social tab |

---

## Publishing to GitHub Pages

1. Create a new public GitHub repository (e.g. `dmc-dashboard`)
2. Upload `index.html` to the repository root
3. Go to **Settings → Pages**
4. Under **Source**, select **Deploy from a branch**
5. Select **main** branch → **/ (root)** → click **Save**
6. Wait 1–2 minutes, then visit `https://yourusername.github.io/dmc-dashboard`

---

## File structure

```
dmc-dashboard/
├── index.html    ← the entire dashboard (HTML + CSS + JS in one file)
└── README.md     ← this file
```

---

## Tech stack

- Plain HTML5, CSS3, JavaScript (ES6+)
- [Google Fonts](https://fonts.google.com) — Inter + Space Grotesk
- No frameworks, no build tools, no dependencies
- Works offline after first load

---

*The Dog Meme Collective · Built with Claude*
