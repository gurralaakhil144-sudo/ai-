# AETHER — Premium Full-Stack E-Commerce Web Application

[![Vercel Deployment](https://img.shields.io/badge/Vercel-Live_App-black?style=flat-square&logo=vercel)](https://hackerhouse-goa-2026-badge.vercel.app)
[![GitHub Repository](https://img.shields.io/badge/GitHub-Repository-blue?style=flat-square&logo=github)](https://github.com/SaitejaChilkuri/aether-ecommerce-platform)

**AETHER** is a production-ready, commercial-grade, full-stack e-commerce web application inspired by Apple's minimalist restraint, Nike's visual merchandising, and Shopify's checkout UX.

---

## 🔗 Live Links & Deployments

- **Live Production App**: [https://hackerhouse-goa-2026-badge.vercel.app](https://hackerhouse-goa-2026-badge.vercel.app)
- **GitHub Repository**: [https://github.com/SaitejaChilkuri/aether-ecommerce-platform](https://github.com/SaitejaChilkuri/aether-ecommerce-platform)

---

## 🌟 Core Features

### 🛍️ Customer Storefront
- **Sticky Glass Navigation Bar**: Mega menus, live cart & wishlist counters, full-screen search modal, user account state, and direct switch to **Admin Mode**.
- **Editorial Homepage**:
  - High-impact Hero section with Framer Motion animations.
  - 5 curated collections (Audio & Acoustics, Precision Wearables, Spatial Home, Apparel & Leather, Self-Care & Apothecary).
  - Trending products grid with dual-image hover preview, discount pills (`-16%`), ratings, and Quick Add.
  - Promotional Campaign Banner ("THE NEW SEASON - 40% OFF").
  - Best sellers carousel & 4 trust indicators.
- **Product Catalog & Detail Page**:
  - Interactive sidebar filters (category, brand, price slider $0-$2000, minimum rating, stock status).
  - Sort selector (Featured, Newest, Price L-H, Price H-L, Highest Rated, Best Selling).
  - Multi-image gallery with thumbnail picker and hover zoom.
  - Color & size variant selectors, technical specifications table, package contents list, and verified customer reviews with review submission form.
- **Cart, Wishlist & Multi-Step Checkout**:
  - Slide-over Cart Drawer & Cart Page with promo code applicator (`AETHER20`, `WELCOME10`).
  - Saved Wishlist with 1-click move to cart.
  - Multi-step checkout wizard (Shipping Address → Delivery Speed → Payment Method → Final Review).
- **Order Receipt & Visual Tracking**:
  - Confirmation receipt screen with Order ID (`AETH-89421`).
  - Interactive 5-stage timeline tracker (Order Placed → Confirmed → Packed → Shipped → Delivered).

---

### 🛡️ Executive Admin Dashboard (`/admin`)
- **Executive Analytics**: KPI summary cards (Total Revenue, Orders, Customers, AOV), date range filters (7d, 30d, 90d), SVG revenue trend bar chart, sales by category, and top products table.
- **Product Management**: Full catalog CRUD table with search, category filtering, delete product, and modal to add new products.
- **Order Operations**: Live order status updater dropdown (Confirmed → Processing → Shipped → Delivered) which updates customer tracking screens immediately.
- **Customer Intelligence**: Directory with order counts, contact details, member tier, and lifetime spend.
- **Inventory Control**: Low stock highlight warnings (<10 units) and inline stock counter editor.
- **Discounts & Coupons**: Coupon creation form and active toggle switches.
- **Review Moderation**: Approve or reject customer product reviews.

---

## 🛠️ Technology Stack

- **Frontend**: React 19, TypeScript, Vite, Tailwind CSS, Lucide React, Framer Motion, React Router DOM.
- **State & Data Engine**: Persistent client database engine (`src/services/db.ts`) with full seed data (>30 products).
- **Deployment**: Vercel Single Page Application configuration (`vercel.json`).

---

## 🔑 Quick Demo Credentials

- **Admin Account**: `admin@aether.com` / `Admin@123456`
- **Customer Account**: `alex.morgan@example.com` / `Customer@123456`
- **Coupon Codes**: `AETHER20` (20% off), `WELCOME10` ($25 off)

---

## 🚀 Getting Started Locally

```bash
# 1. Clone the repository
git clone https://github.com/SaitejaChilkuri/aether-ecommerce-platform.git
cd aether-ecommerce-platform

# 2. Install dependencies
npm install

# 3. Start local development server
npm run dev

# 4. Build for production
npm run build
```
