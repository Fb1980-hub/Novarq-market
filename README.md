# NOVARQ MARKET — pre-launch website

Static website for NOVARQ MARKET (international marketplace project, pre-launch). Hosted on GitHub Pages and Cloudflare.

## Files

- `index.html` — public website (single file, 22 languages, RTL support).
- `admin.html` — admin panel to review seller applications (access restricted to the admin account by Firestore rules).

## Current features

- Storefront with 22 product categories, example products with EUR/USD prices (indicative conversion).
- Sign up / log in (Firebase Authentication), profile and settings, email verification, password reset.
- Seller application form (stored in Firestore with status `pending`).
- Admin panel: approve, reject or reset seller applications.
- Support form (opens the visitor's email app), FAQ, terms and privacy policy (pre-launch templates).
- QR codes for the official contact emails.
- Payment methods shown as "Coming soon".

## Not implemented yet

- Cart, checkout, payments, orders and invoices.
- Product listing by sellers, seller dashboard, document upload.
- Real shipping and tracking.

## Security notes

- Firebase web configuration in the page is public by design. Access is protected by Firebase Authentication and Firestore security rules.
- Admin access requires the verified admin email. Never share passwords or private keys.
- Terms and privacy texts are templates and must be reviewed by a professional before commercial launch.

This is a pre-launch project, not yet a registered company or an operating marketplace.
