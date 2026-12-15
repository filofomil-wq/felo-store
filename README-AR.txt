# Felo Store — free static storefront

## What's included
- Responsive Arabic storefront.
- Category navigation, product search, sort by price.
- Shopping cart with quantity controls.
- WhatsApp order handoff to +20 102 059 0879.
- Product catalogue loaded from `products.csv`.
- Brand/product visual assets in `assets/`.

## Add and update products
Open `products.csv` in Google Sheets or Excel, add one row per product, then download/export it as CSV and replace the site's `products.csv` file when publishing updates.

Columns:
- `id`: unique product ID (e.g. fs001)
- `code`: product code shown to customers (e.g. FS001)
- `name`: product name
- `category`: one of the category IDs below
- `price`: numeric price in EGP, digits only
- `description`: short details
- `image`: path to the product photo, e.g. assets/fs001.jpg
- `status`: `active` to show, `hidden` to hide without deleting

Allowed categories:
skirts, tracksuits, pants, skirt-sets, pants-sets, dresses, abayas, tops, jackets

Put product photos in the `assets` folder and use the relative path in the `image` column. Keep prices as numbers without currency symbols.

## Free publishing (GitHub Pages)
1. Create/sign in to a GitHub account.
2. Create a new public repository named `felo-store`.
3. Upload the contents of this folder to the repository root (index.html, products.csv, assets folder).
4. In repository Settings → Pages, choose Deploy from a branch → `main` → `/ (root)` → Save.
5. GitHub will provide the public website URL after deployment.

No paid domain or monthly hosting subscription is required for the static site. A public GitHub repository means the site files are publicly viewable.

## Important limitations
- This is a static storefront. Orders are sent to WhatsApp; there is no online payment gateway, stock reservation, customer database, or admin login.
- Product changes are made in the CSV, then the updated CSV and any new photos are uploaded to the website repository.
- The current catalogue starts empty intentionally. Add verified product prices/photos before launch.
