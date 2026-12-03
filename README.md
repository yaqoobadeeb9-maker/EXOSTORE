# EXOSTORE starter store

A responsive, dark-luxury storefront prototype with a browser-local demo admin, product CRUD, inventory counts, COD checkout flow, order status management, SEO starter tags, and PWA install files.

## Run locally
You can open `index.html` directly for the storefront demo. For PWA/service-worker testing, serve the folder over HTTPS or localhost:
- Python: `python -m http.server 8000`
- Open http://localhost:8000

## Demo admin
Click **Admin** in the header. Demo PIN: `1234`.

## Important before real launch
This is a front-end prototype, NOT a production commerce backend:
- Products, carts, orders and settings are saved only in the current browser's localStorage.
- The demo PIN is public and is not secure authentication.
- Orders are not sent to you or stored centrally; no customer receives an actual confirmation.
- No payment gateway, shipping/courier integration, tax calculation, or WhatsApp API is connected.
- Replace sample products/images, confirm supplier rights and product accuracy, and add real policies/contact details.
- Do not collect real customer information until a secure backend, HTTPS, authentication, backups and privacy controls are implemented.

## Production architecture recommendation
For a real Pakistan store, use a managed WooCommerce hosting plan or a properly secured full-stack deployment. Use:
- WooCommerce + WordPress for managed product/order admin and SEO plugins; or
- Next.js/React + Supabase with server-side order creation, row-level security, admin authentication, storage and transactional email.
Use a real domain and configure DNS/HTTPS. A custom domain is generally not free.
For COD, integrate a courier after confirming account eligibility, pickup coverage, COD remittance and return charges. Examples to evaluate in Pakistan include TCS, Leopards, PostEx and Trax; verify current terms directly.
For app discovery in Google Play, package the PWA or build a native wrapper and register a Play Console developer account. PWA installability does not automatically publish the app in Play Store.

## SEO launch checklist
1. Replace `YOUR-DOMAIN.example` in canonical URL, robots.txt and sitemap.xml.
2. Add a unique title/meta description for every category and product page.
3. Create real product URLs and server-rendered product content for reliable indexing.
4. Connect Google Search Console and submit `/sitemap.xml`.
5. Add verified business details, shipping/returns/privacy policies and contact page.
6. Validate Product structured data and Core Web Vitals.
7. Compress original product photos and use accurate alt text.
