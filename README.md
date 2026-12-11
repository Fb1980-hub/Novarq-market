# NOVARQ MARKET — pre-launch website

Static website for NOVARQ MARKET (international marketplace project, pre-launch). Hosted on GitHub Pages and Cloudflare. Backend: Firebase (Authentication + Firestore, Spark plan).

## Files

- `index.html` — public website (single file, 22 languages, RTL support; terms, privacy and FAQ in AR, FR, EN, IT, ES, DE).
- `seller.html` — seller area (6 languages: AR, FR, EN, IT, ES, DE): add products, see own products and order summaries.
- `admin.html` — admin panel (AR, FR, EN, IT): review sellers, moderate products, manage order requests. Access restricted to the admin account by Firestore rules.
- Firestore security rules are configured in the Firebase console (not stored in this repository).

## Current features

- Storefront with 22 product categories, example products with EUR/USD prices (indicative conversion).
- Sign up / log in (Firebase Authentication) with country-code phone input, profile and settings, email verification, password reset.
- Seller application form (stored in Firestore with status `pending`), reviewed by the admin.
- Approved sellers add products (name, price, category, description, photo). Products are published only after admin approval and appear on the home page.
- Product detail window and order request form for logged-in visitors. No online payment: the admin contacts the buyer to confirm price, delivery and payment.
- Seller order summary (product, quantity, city and country, status). Buyer contact details are visible to the admin only.
- Admin panel: approve/reject sellers and products, follow and update order requests, delete test data.
- Support form (sends a message by email via EmailJS, with an automatic reply to the visitor), FAQ, terms and privacy policy (pre-launch templates).
- Chat assistant (ready-made answers in AR, FR, EN, IT); unanswered questions are forwarded by email to the team.
- Email notification to the team for each new order, plus an automatic confirmation email to the buyer (EmailJS free plan, 200 emails/month; each order or message uses 2).
- QR codes for the official contact emails.
- Payment methods shown as "Coming soon".

## Not implemented yet

- Online payment, cart, invoices.
- Real shipping and tracking.
- Document upload for seller verification (documents are requested by email).

## Security notes

- Firebase web configuration in the page is public by design. Access is protected by Firebase Authentication and Firestore security rules.
- Admin access requires the verified admin email. Never share passwords or private keys.
- Terms and privacy texts are templates and must be reviewed by a professional before commercial launch.

This is a pre-launch project, not yet a registered company or an operating marketplace.
