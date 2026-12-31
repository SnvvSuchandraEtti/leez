# Leez — Peer-to-Peer Rental Marketplace

**Type:** Team Full-Stack App (Flutter + Node.js/Express + MongoDB)

Leez is a team-built peer-to-peer rental marketplace (project deck included: [`Leez_Team_38.pptx`](Leez_Team_38.pptx)) allowing customers to discover, favorite, book, and review rental items while vendors manage listings, requests, and rental status lifecycles.

## Backend Design Diagram

![Leez Backend Design Diagram](Backend/LEEZ_Backend_Design_Diagram.png)

## System Architecture

```mermaid
flowchart LR
    Client["Flutter App\n(lib/, android/, ios/, web/)"] -->|HTTP JSON /api/*| Express["Express API\n(Backend/index.js :5001)"]
    Express --> Auth["Customer & Vendor\nOTP Auth"]
    Express --> Catalog["Products, Categories\n& Specifications"]
    Express --> Bookings["Booking Lifecycle\n& Vendor Analytics"]
    Express --> Social["Favorites & Reviews"]
    Auth --> Mongo[(MongoDB)]
    Catalog --> Mongo
    Bookings --> Mongo
    Social --> Mongo
```

## REST API Reference (`Backend/index.js` + `Backend/src/routers/`)

All routes are mounted on port `5001`:

| Base Path | Method | Endpoint | Purpose |
| :--- | :---: | :--- | :--- |
| `/api/customer` | `POST` | `/signup`, `/login`, `/verify-otp`, `/create-account`, `/get-update-otp`, `/update-profile` | Customer onboarding, OTP verification, profile image upload |
| `/api/customer` | `GET` | `/get-customer-details/:id` | Fetch customer profile details |
| `/api/vendor` | `POST` | `/signup`, `/login`, `/verify-otp`, `/create-account` | Vendor onboarding & OTP auth |
| `/api/vendor` | `GET` | `/get-vendor-products` | Fetch listings owned by a vendor |
| `/api/category` | `POST` | `/create-category` | Create a rental item category |
| `/api/specifications` | `POST` | `/add-specification` | Define item specification metadata |
| `/api/products` | `POST` | `/add-product` | Add listing (up to 10 uploaded images) |
| `/api/products` | `GET` | `/products-by-category/:categoryId`, `/all-products`, `/get-product-by-id` | Browse and inspect listings |
| `/api/favorites` | `POST` | `/add-to-favorite`, `/remove-from-favorite` | Manage saved items |
| `/api/favorites` | `GET` | `/get-all-favorites` | Retrieve favorited products |
| `/api/bookings` | `POST` | `/book`, `/accept`, `/start`, `/cancel/user`, `/cancel/vendor`, `/return` | Full rental lifecycle transitions |
| `/api/bookings` | `GET` | `/customer-bookings/:customerId`, `/vendor-bookings/:vendorId` | User & vendor booking lists |
| `/api/bookings` | `GET` | `/rentals-count/:vendorId`, `/requests-count/:vendorId`, `/active-rentals/:vendorId`, `/completed-rentals/:vendorId`, `/confirmed-rentals/:vendorId`, `/pending-rentals/:vendorId`, `/total-revenue/:vendorId` | Vendor rental metrics |
| `/api/review` | `POST` | `/give-review` | Submit review with up to 6 uploaded images |
| `/api/review` | `GET` | `/get-reviews/:productId`, `/get-rating/:productId` | Read reviews and aggregate ratings |

## Data Models (`Backend/src/models/`)

`bookings.model.js`, `categories.model.js`, `customers.model.js`, `favorites.model.js`, `otp.model.js`, `products.model.js`, `product_specificatioins.model.js`, `reviews.model.js`, `specifications.model.js`, `vendors.model.js`.

## Tech Stack

- **Mobile / Client:** Flutter & Dart (`pubspec.yaml`, multi-platform `android/`, `ios/`, `web/`, `windows/`, `linux/`, `macos/`)
- **Backend:** Node.js, Express, CORS, dotenv, Multer/Storage (`Backend/src/utils/storage.js`), Mail (`Backend/src/utils/mail.js`)
- **Database:** MongoDB via Mongoose (`MONGO_DB_URL`)

## Project Structure

```text
leez/
├── Backend/
│   ├── index.js                         # Express entrypoint (port 5001)
│   ├── config/connection.js             # MongoDB connection
│   ├── LEEZ_Backend_Design_Diagram.png  # Original backend diagram
│   └── src/
│       ├── controllers/                 # 8 domain controllers
│       ├── models/                      # 10 Mongoose models
│       ├── routers/                     # 8 Express routers
│       └── utils/                       # mail.js & storage.js helpers
├── lib/                                 # Flutter application source
├── assets/                              # App icons, fonts, media
├── test/                                # Flutter test directory
├── Leez_Team_38.pptx                    # Team presentation deck
└── pubspec.yaml                         # Flutter manifest
```

## Setup & Running Locally

### 1. Backend

```bash
cd Backend
npm install
# Create Backend/.env with MONGO_DB_URL (plus mail/storage env vars used in src/utils/)
node index.js
```

### 2. Flutter Client

```bash
flutter pub get
flutter run
```

## Known Notes & Team Credit

- Developed as a collaborative team project (`Leez_Team_38.pptx`).
- `Backend/index.js` includes a keep-alive `fetch` interval for the team's Render deployment URL; comment it out if developing purely offline.
- Original repository snapshot is preserved under git tag `original-before-upgrade`.
