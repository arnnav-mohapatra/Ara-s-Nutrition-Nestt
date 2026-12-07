# Ara's Nutrition Nest

A responsive single-page record-keeping workspace for product catalogue, customers, orders and inventory, with an additional Business Suite.

## Files
- `index.html` — main application UI and existing catalogue/order/customer/inventory workflows.
- `business-suite.js` — invoices, payment tracking, customer statements, stock dispatch posting, product variant register, Excel export, JSON backup and optional Supabase sync.
- `supabase/schema.sql` — private per-user cloud data table and row-level security policies.

## Run locally
Open `index.html` in a modern browser, or serve this folder using a local static web server. The core records are stored in browser localStorage. Browser-local records do not automatically move between devices or browsers.

## Enable Supabase
1. Create a Supabase project.
2. Open SQL Editor and run `supabase/schema.sql`.
3. In `index.html`, find `window.AraNestConfig` and set:
   - `supabaseUrl` to the project's URL.
   - `supabaseAnonKey` to the project's public anon key.
4. Open Business suite → Connect cloud account.

Never put a Supabase `service_role` key in client-side code. Cloud sync currently stores one JSON snapshot per authenticated user. Keep regular JSON backups; this is not a multi-user conflict-resolution or accounting audit system.

## Important operational notes
- The variant register stores flavour/pack-size metadata separately; the original order line editor has not yet been changed to select variants.
- Stock deduction is explicit: use **Post stock** only after dispatch. The app checks available inventory and prevents duplicate posting for the same order.
- Excel export loads the SheetJS library from a CDN and therefore requires internet access.
- Invoice/statement print views use the browser print dialog; choose Save as PDF if required. Confirm business and tax details with an appropriate professional before using invoices for formal tax accounting.
- Product names, photos, pack sizes and prices should be verified against current authorised Herbalife India materials. This starter project does not claim to be a complete official catalogue.
- A browser cannot force a display to refresh at 120 Hz. The UI uses short, transform-based transitions and honours reduced-motion preferences; actual refresh behaviour depends on the display and browser.

## Privacy
The app contains customer and transaction records. Use a private deployment, protect access to the browser/device, and do not publish real customer records or credentials in this repository.
