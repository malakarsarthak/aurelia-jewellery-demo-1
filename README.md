# AURELIA Fine Jewellery — Vercel Demo (Version 3)

Frontend-only client presentation website by Kreative Studio.

## Pages
- `/` — Homepage, collections and product catalogue.
- `/product.html?id=demo-1` — Individual product detail page. Product IDs: `demo-1` through `demo-8`.
- `/checkout.html` — Demo checkout with customer/address fields, cart summary, shipping and a simulated order confirmation.

## Deploy / update
1. Upload the contents of this folder to the existing GitHub repository `aurelia-jewellery-demo`, replacing the previous files when prompted.
2. Commit the changes to the `main` branch.
3. Vercel should automatically create a new deployment from the connected GitHub repository. Keep Root Directory set to `aurelia-vercel-site` if the repository contains this folder.

## Demo limitations
- Product catalogue, descriptions, prices and customer reviews are sample presentation content.
- Cart and wishlist are stored in the visitor's browser using localStorage.
- Checkout is a visual interaction only. The confirmation is simulated. No payment is processed, no order is sent to a store, and customer details are not transmitted or saved to a backend.
- Replace the sample email and WhatsApp number before sharing with a real client.
