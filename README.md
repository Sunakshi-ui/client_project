# Mayoor Store — Hybrid B2C & B2B E-Commerce Web Application

A full-stack hybrid e-commerce storefront and warehouse fulfillment management system built for **Mayoor Stores** (Pasnauli, Sagar, Bihar). The platform unifies direct-to-consumer (B2C) retail shopping with bulk business-to-business (B2B) wholesale operations, dynamic Minimum Order Quantity (MOQ) pricing, revolving B2B credit lines, and automated GST invoicing.

- **Live Deployed Application:** `https://mayoor-store.netlify.app/`
- **SRS Baseline:** Software Requirements Specification v1.3 (IEEE Std 830-1998 Compliant)
- **Client / Domain Sponsor:** Mr. Sidharth Singh (Proprietor, Mayoor Stores)

---

## Core System Modules (SRS Traceable)

1. **Product Catalog, Search & Variant Media (`REQ-CAT-01` to `REQ-CAT-04`):** Multi-attribute search (keyword, SKU, brand, category), faceted filtering, multi-angle product carousels, and real-time stock status badges.
2. **Role-Based Dual Pricing & Dynamic MOQ Engine (`REQ-PRC-01` to `REQ-PRC-03`):** Automated segregation between Retail MSRP and verified B2B wholesale base rates with dynamic quantity-slab discounts.
3. **Shopping Cart & Razorpay Checkout Engine (`REQ-CHK-01` to `REQ-CHK-05`):** Pre-checkout inventory verification, Razorpay payment session initialization, HMAC-SHA256 webhook signature verification, and atomic stock deduction.
4. **Order Lifecycle & Warehouse Fulfillment (`REQ-FUL-01` to `REQ-FUL-04`):** Finite-state machine (`PENDING` → `CONFIRMED` → `PACKAGING` → `OUT_FOR_DELIVERY` → `COMPLETED`), printable warehouse packing slips, and GST-compliant tax invoices (CGST/SGST vs. IGST).
5. **Inventory Control & Bulk CSV Ingestion (`REQ-INV-01` to `REQ-INV-04`):** RFC 4180 CSV schema validation, row-level error logging (`ERR-IMP-001`, `ERR-IMP-002`, `ERR-SKU-001`), and atomic batch upserts.
6. **B2B Revolving Credit Line Checkout (`REQ-CRD-01` to `REQ-CRD-04`):** Credit ceiling verification (`credit_limit - outstanding_balance`), immutable ledger debits, and deferred payment order tracking.

---

## Technology Stack

- **Frontend:** React.js (v18.3+), Vite, Tailwind CSS, Lucide Icons
- **Backend & Cloud Functions:** Node.js (v20 LTS), Express.js, Firebase Cloud Functions
- **Database & Storage:** Cloud Firestore / MongoDB (v7.0+), AWS S3 / Firebase Storage
- **Authentication & Security:** Firebase Authentication (JWT Bearer Tokens & RBAC)
- **Payments & Notifications:** Razorpay Checkout API v1, Nodemailer (SMTP)

---

## Accessing the Admin & Warehouse Portal

Evaluators and reviewers can access the centralized Store Owner & Warehouse Management Portal using the steps below:

1. Navigate to the **Login Page** (`/login`) on the storefront (or click **Login / Account** in the top navigation bar).
2. Enter the **Store Owner (`STORE_OWNER`)** evaluation credentials:
   - **Admin Email / ID:** `mayoor@admin.com`
   - **Password:** `mayoor`
3. Once authenticated, you will be automatically redirected to (or can navigate directly to) **`/admin`**.

### Available Admin Capabilities at `/admin`
- **Catalog & Variant Management:** Add/edit SKUs, set retail/wholesale prices, and manage stock counts.
- **Bulk CSV Import:** Upload a `.csv` file (`sku_code, base_price, stock_quantity, moq_tier`) to test batch upserts and row-level error logs.
- **Order Fulfillment Queue:** Advance order states sequentially (`CONFIRMED` → `PACKAGING` → `OUT_FOR_DELIVERY` → `COMPLETED`), generate printable packing slips, and view GST invoices.
- **B2B Buyer Approvals:** Approve pending wholesale accounts and configure revolving credit limits.

### Sample Customer Test Accounts (Optional)
- **Verified B2B Wholesale Buyer (`B2B_BUYER`):** `[Insert B2B Email]` / `[Insert B2B Password]`
- **Retail Customer (`RETAIL_CUSTOMER`):** `[Insert Retail Email]` / `[Insert Retail Password]`

---

## Local Setup & Installation

```bash
# 1. Clone the repository
git clone https://github.com/Surajiitmjnu/client_project.git
cd client_project

# 2. Install frontend dependencies
npm install

# 3. Configure environment variables
cp .env.example .env
# Add your Firebase and Razorpay test keys inside .env

# 4. Run the development server
npm run dev
