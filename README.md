# PolySun Bag Closing Thread website (English)

A free, static English website dedicated to the Industrial Bag Closing Thread range of JIANGYIN POLYSUN CO., LTD, based on www.polysunthread.com. Plain HTML / CSS / JavaScript, no build step, works with GitHub Pages out of the box.

Live site: https://polysunyang.github.io/bagclosingthread/
Repository: https://github.com/PolysunYang/bagclosingthread

## Pages
- `index.html` — Home (hero slider, key specs, featured products, applications, about)
- `products.html` — 22 bag closing thread products with count filters and keyword search
- `product.html?id=...` — Product detail (technical specs, applications, related products)
- `applications.html` — Applications and technical advantages
- `about.html` — About us
- `contact.html` — Inquiry form (opens the visitor's mail app)

All product data lives in `PRODUCTS` inside `js/products-data.js`; the catalog, dropdown, detail pages and `sitemap.xml` are driven by it.

## Deploy to GitHub Pages (free)
This repository is configured for GitHub Pages: `main` branch, `/ (root)`.
1. Push changes to `main`.
2. In **Settings → Pages**, set **Source = Deploy from a branch**, branch = `main`, folder = `/ (root)`.
3. Wait 1–2 minutes; the site is live at `https://polysunyang.github.io/bagclosingthread/`.

## Notes
- Product photos are stored locally in `images/` (22 product images + `logo.jpg`), with the original site as fallback.
- SEO: canonical URLs, Open Graph / Twitter cards, Organization/WebSite/Product JSON-LD, `sitemap.xml` (27 URLs) and `robots.txt`.
- The contact form uses `mailto:` — it opens the visitor's email app instead of sending from a server.
- Content and images are based on www.polysunthread.com; make sure you own or have permission to use them before publishing.
