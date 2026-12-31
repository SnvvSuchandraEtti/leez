<p align="center">
  <img src="assets/hero-banner.svg" alt="Leez — Team Peer-to-Peer Rental Marketplace" width="100%" />
</p>

<p align="center">
  <strong>Team Full-Stack Rental Marketplace · Flutter + Node.js/Express + MongoDB</strong><br />
  <sub>
    <a href="#what-it-is">What It Is</a> ·
    <a href="#brand--onboarding-visuals-repo-assets">Visuals</a> ·
    <a href="#backend-design-diagram">Diagram</a> ·
    <a href="#what-it-does-api-matrix">API Matrix</a> ·
    <a href="#how-it-works">How It Works</a> ·
    <a href="#run-locally">Run Locally</a>
  </sub>
</p>

---

## What It Is

**Leez** is a collaborative team-built peer-to-peer rental marketplace (project deck: [`Leez_Team_38.pptx`](Leez_Team_38.pptx)). Customers browse, favorite, book, and review rental items while vendors manage inventory, handle booking requests, and track active/completed rentals and revenue through a dedicated **Express + MongoDB** REST API.

## Brand & Onboarding Visuals (Repo Assets)

| Leez Mark | Onboarding 1 | Onboarding 2 | Onboarding 3 | Onboarding 4 |
| :---: | :---: | :---: | :---: | :---: |
| <img src="assets/logo/leez_logo.png" alt="Leez Logo" width="100" /> | <img src="assets/onboard/onb_1.png" alt="Onboarding screen 1" width="110" /> | <img src="assets/onboard/onb_2.png" alt="Onboarding screen 2" width="110" /> | <img src="assets/onboard/onb_3.jpeg" alt="Onboarding screen 3" width="110" /> | <img src="assets/onboard/onb_4.jpeg" alt="Onboarding screen 4" width="110" /> |

## Backend Design Diagram

![Leez Backend Design Diagram](Backend/LEEZ_Backend_Design_Diagram.png)

## What It Has

- **Multi-Platform Flutter Client (`lib/`):** Runners for `android/`, `ios/`, `web/`, `windows/`, `linux/`, and `macos/`.
- **Express Backend (`Backend/index.js`):** 8 modular routers, 8 domain controllers, and 10 Mongoose schemas (`bookings`, `categories`, `customers`, `favorites`, `otp`, `products`, `product_specificatioins`, `reviews`, `specifications`, `vendors`).
- **Utilities:** Mail delivery helper (`Backend/src/utils/mail.js`) and media upload helper (`Backend/src/utils/storage.js`).
- **Team Presentation:** [`Leez_Team_38.pptx`](Leez_Team_38.pptx) documenting product concept and team architecture.

## What It Does (API Matrix)

All routers mount on port `5001`:

| Base Path | Method | Endpoints | Purpose |
| :--- | :---: | :--- | :--- |
| `/api/customer` | `POST` | `/signup`, `/login`, `/verify-otp`, `/create-account`, `/get-update-otp`, `/update-profile` | OTP onboarding & profile photo update |
| `/api/customer` | `GET` | `/get-customer-details/:id` | Customer profile retrieval |
| `/api/vendor` | `POST` | `/signup`, `/login`, `/verify-otp`, `/create-account` | Vendor onboarding & OTP auth |
| `/api/vendor` | `GET` | `/get-vendor-products` | Vendor-owned product listings |
| `/api/category` | `POST` | `/create-category` | Rental category creation |
| `/api/specifications` | `POST` | `/add-specification` | Item specification metadata |
| `/api/products` | `POST` | `/add-product` | Listing creation (up to 10 images) |
| `/api/products` | `GET` | `/products-by-category/:categoryId`, `/all-products`, `/get-product-by-id` | Catalog browsing & item detail |
| `/api/favorites` | `POST` / `GET` | `/add-to-favorite`, `/remove-from-favorite`, `/get-all-favorites` | Saved wishlist management |
| `/api/bookings` | `POST` | `/book`, `/accept`, `/start`, `/cancel/user`, `/cancel/vendor`, `/return` | Full rental state machine |
| `/api/bookings` | `GET` | `/customer-bookings/:customerId`, `/vendor-bookings/:vendorId`, `/rentals-count/:vendorId`, `/requests-count/:vendorId`, `/active-rentals/:vendorId`, `/completed-rentals/:vendorId`, `/confirmed-rentals/:vendorId`, `/pending-rentals/:vendorId`, `/total-revenue/:vendorId` | Booking history & vendor analytics |
| `/api/review` | `POST` / `GET` | `/give-review` (up to 6 images), `/get-reviews/:productId`, `/get-rating/:productId` | Verified reviews & ratings |

## How It Works

```mermaid
flowchart LR
    App["Flutter App\n(Customer & Vendor Flows)"] -->|HTTP JSON :5001| API["Express API\n(Backend/index.js)"]
    API --> OTP["OTP Auth\n(customer / vendor)"]
    API --> Catalog["Products, Categories\n& Specifications"]
    API --> State["Booking Lifecycle\nbook -> accept -> start -> return"]
    API --> Social["Favorites & Reviews"]
    OTP --> DB[(MongoDB)]
    Catalog --> DB
    State --> DB
    Social --> DB
```

## Run Locally

```bash
# 1. Start the Express + MongoDB backend
cd Backend
npm install
# Create Backend/.env with MONGO_DB_URL (plus any mail/storage vars referenced in src/utils/)
node index.js

# 2. Launch the Flutter client
cd ..
flutter pub get
flutter run
```

## Known Notes

- `Backend/index.js` includes a keep-alive `fetch` interval targeting the team's Render deployment URL; disable it when developing purely offline.
- Original repository snapshot is preserved under git tag `original-before-upgrade`.
