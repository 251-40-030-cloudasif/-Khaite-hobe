# প্রচুর খাইতে হবে — Food & Grocery

A bilingual (Bangla/English) food and grocery website prototype focused on Bangladesh.

## Website files

- `index.html` — complete responsive website with HTML, CSS and JavaScript, including food and grocery listings, search, filtering, favorites, cart and demo checkout.
- `.nojekyll` — makes the repository safe for static GitHub Pages hosting.

The complete current website was sourced from the existing Vercel project `prochur-khaite-hobe`:
https://prochur-khaite-hobe.vercel.app/

All site code is inside `index.html`. No separate local image, stylesheet, font or JavaScript files are required. Product photography is loaded from public Wikimedia Commons and Unsplash image URLs; Google Fonts are also loaded externally, so these external resources require internet access.

## Publish with GitHub Pages

1. Open this repository's **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then click **Save**.
4. The expected GitHub Pages URL is: https://251-40-030-cloudasif.github.io/-Khaite-hobe/

No npm install, environment variables or build command is required.

## Important: demo checkout

The current checkout is explicitly marked **DEMO ONLY**. It does **not** process payments or send real customer orders to a restaurant, courier or server. Cart and favorites are stored locally in the browser. A backend and payment/order-processing integration would be required before offering real paid orders.

## Local preview

Serve the repository from a local static web server (for example `python -m http.server 8000`) and open http://localhost:8000/.
