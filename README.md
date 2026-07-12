# 📦 StockMaster

> **StockMaster** is a modern, production-ready, full-stack Inventory Management System designed to handle complex warehouse workflows, real-time stock levels, item movements, and user audits.
>
> Built with ❤️ as a collaborative team project by **Prince Jha** & **Sachin Jha**.

---

## 🎥 Project Showcase

### **[🎬 Click here to watch the Live Demo Video](https://drive.google.com/file/d/1QCf951j2ff1Iqn4fNCxfHrpkGw4P1t5-/view?usp=sharing)**

---

## 🚀 Key Features

*   **🔐 Authentication & RLS Protection**: Secured using Supabase Auth with custom user profiles, session guards in [middleware.ts](./middleware.ts) and strict database-level Row Level Security (RLS) policies.
*   **📊 Live Dashboard & KPI Statistics**: Visualizes active inventory levels, low-stock warnings, reorder alerts, pending receipts, and outbound deliveries.
*   **📦 Catalog Management**: Supports full CRUD operations for products, item SKUs, custom categories, unit of measure (UOM) configurations, and warehouse assignment.
*   **📥 Incoming Stock Receipts**: Handles inbound supplier shipments with step-by-step workflows (`draft` ➔ `waiting` ➔ `ready` ➔ `done`).
*   **📤 Outgoing Deliveries**: Processes client order shipments, validating stock levels before completion to prevent negative inventory counts.
*   **🔄 Internal Warehouse Transfers**: Manages inventory stock reallocation between different warehouses.
*   **🛠️ Count Adjustments**: Corrects discrepancies, damages, or shrinkage with detailed reasoning.
*   **📜 Immutable Move History**: A full transaction general ledger recording every inventory transaction, user timestamp, and move type (`RECEIPT`, `DELIVERY`, `TRANSFER`, `ADJUSTMENT`).

---

## 🛠️ Tech Stack

*   **Framework**: [Next.js 14](https://nextjs.org/) (App Router & React Server Components)
*   **Language**: [TypeScript](https://www.typescriptlang.org/)
*   **Database & Auth**: [Supabase](https://supabase.com/) (PostgreSQL database, Row Level Security, Client/Server authentication wrappers)
*   **State Management**: [Zustand](https://github.com/pmndrs/zustand)
*   **Form Management**: [React Hook Form](https://react-hook-form.com/) & [Zod Validation](https://zod.dev/)
*   **Styling**: [TailwindCSS](https://tailwindcss.com/) & [shadcn/ui](https://ui.shadcn.com/)

---

## 🗄️ Database Schema & Architecture

The application operates on top of a highly relational PostgreSQL schema. All database structures, foreign key constraints, indexes, and triggers are defined in [001_initial_schema.sql](./supabase/migrations/001_initial_schema.sql).

### Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    users {
        uuid id PK
        string name
        string email
        string role
        timestamp created_at
        timestamp updated_at
    }
    warehouses {
        uuid id PK
        string name
        string address
        timestamp created_at
        timestamp updated_at
    }
    categories {
        uuid id PK
        string name
        timestamp created_at
        timestamp updated_at
    }
    products {
        uuid id PK
        string name
        string sku
        uuid category_id FK
        string uom
        integer reorder_level
        timestamp created_at
        timestamp updated_at
    }
    stock_levels {
        uuid id PK
        uuid product_id FK
        uuid warehouse_id FK
        integer quantity
        timestamp created_at
        timestamp updated_at
    }
    receipts {
        uuid id PK
        string supplier
        string status
        uuid created_by FK
        timestamp created_at
        timestamp updated_at
    }
    receipt_items {
        uuid id PK
        uuid receipt_id FK
        uuid product_id FK
        uuid warehouse_id FK
        integer qty
        timestamp created_at
    }
    deliveries {
        uuid id PK
        string customer
        string status
        uuid created_by FK
        timestamp created_at
        timestamp updated_at
    }
    delivery_items {
        uuid id PK
        uuid delivery_id FK
        uuid product_id FK
        uuid warehouse_id FK
        integer qty
        timestamp created_at
    }
    internal_transfers {
        uuid id PK
        uuid from_warehouse_id FK
        uuid to_warehouse_id FK
        string status
        uuid created_by FK
        timestamp created_at
        timestamp updated_at
    }
    transfer_items {
        uuid id PK
        uuid transfer_id FK
        uuid product_id FK
        integer qty
        timestamp created_at
    }
    adjustments {
        uuid id PK
        uuid product_id FK
        uuid warehouse_id FK
        integer counted_qty
        string reason
        uuid created_by FK
        timestamp created_at
    }
    stock_moves {
        uuid id PK
        uuid product_id FK
        integer quantity
        string move_type
        uuid from_location FK
        uuid to_location FK
        uuid reference_id
        uuid created_by FK
        timestamp created_at
    }

    products ||--o| categories : "belongs to"
    stock_levels }|--|| products : "tracks"
    stock_levels }|--|| warehouses : "located in"
    receipts ||--o{ receipt_items : "contains"
    receipts }|--o| users : "created by"
    receipt_items }|--|| products : "refers to"
    receipt_items }|--|| warehouses : "stores in"
    deliveries ||--o{ delivery_items : "contains"
    deliveries }|--o| users : "created by"
    delivery_items }|--|| products : "refers to"
    delivery_items }|--|| warehouses : "pulled from"
    internal_transfers ||--o{ transfer_items : "contains"
    internal_transfers }|--|| warehouses : "from warehouse"
    internal_transfers }|--|| warehouses : "to warehouse"
    internal_transfers }|--o| users : "created by"
    transfer_items }|--|| products : "refers to"
    adjustments }|--|| products : "adjusts"
    adjustments }|--|| warehouses : "at"
    adjustments }|--o| users : "created by"
    stock_moves }|--|| products : "records"
    stock_moves }|--o| warehouses : "from"
    stock_moves }|--o| warehouses : "to"
    stock_moves }|--o| users : "by"
```

### 🔒 Row Level Security (RLS)
The database isolates tenant actions at the row level. Custom security rules ensure:
*   Authenticated users can read/modify warehouse inventory, categories, products, and movements.
*   Users can only access or modify their own user profile data.

---

## 📈 Key Workflow Logic

### 1. Document Status Lifecycle
All receipts, deliveries, and internal transfers conform to the following states:
`Draft` ➔ `Waiting` ➔ `Ready` ➔ `Done` (or `Canceled`)

### 2. Stock Modification Trigger Rules
Only documents transitioned to the **Done** status apply updates to the physical stock database:
*   **Receipt Done**: Increases `stock_levels` for the product in the specified warehouse, inserting a `RECEIPT` record in `stock_moves`.
*   **Delivery Done**: Decreases `stock_levels`, verifying there is sufficient stock, inserting a `DELIVERY` record in `stock_moves`.
*   **Transfer Done**: Decreases source warehouse inventory and increases target warehouse inventory, inserting a `TRANSFER` record in `stock_moves`.
*   **Adjustment**: Overwrites current quantity in `stock_levels` with the counted quantity, logging the variance difference as an `ADJUSTMENT` record in `stock_moves`.

---

## 📁 Directory Structure

```
StockMaster/
├── app/                      # Next.js App Router root
│   ├── (dashboard)/          # Authenticated routes & modules
│   │   ├── dashboard/        # Dashboard KPIs & stats
│   │   ├── products/         # Product catalog page
│   │   ├── receipts/         # Inbound stock entry list & form
│   │   ├── deliveries/       # Outbound shipping list & form
│   │   ├── transfers/        # Internal transfers list & form
│   │   ├── adjustments/      # Counts adjustments page
│   │   ├── move-history/     # Immutable ledger logs
│   │   └── settings/         # Warehouse & Category settings
│   ├── auth/                 # Sign-in, sign-up, OTP reset routes
│   ├── globals.css           # Global CSS & Tailwind setup
│   └── layout.tsx            # Main layout wrapper
├── components/               # Shareable UI components
│   ├── layout/               # Sidebar & top navbar headers
│   ├── settings/             # Settings tabs code
│   └── ui/                   # shadcn component templates
├── lib/                      # Core logic & utilities
│   ├── services/             # Supabase queries & DB service logic
│   ├── store/                # Zustand global authentication store
│   ├── supabase/             # Client & Server side Supabase initialization
│   └── types.ts              # Global TypeScript interfaces
├── supabase/                 # Supabase configuration files
│   └── migrations/           # Database migration SQL tables
└── public/                   # Static assets & logos
```

---

## ⚙️ Quick Start & Setup

For a detailed setup guide, please refer to [SETUP.md](./SETUP.md). Below is a summary of the steps:

### 1. Clone & Install
```bash
git clone <your-repo-url>
cd StockMaster
npm install
```

### 2. Environment Configuration
Create a `.env.local` file:
```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### 3. Setup Database Schema
1. Create a project at [supabase.com](https://supabase.com).
2. Copy SQL definitions from [001_initial_schema.sql](./supabase/migrations/001_initial_schema.sql) and execute them in the Supabase SQL editor.
3. (Optional) Run sample seeds from [002_sample_data.sql](./supabase/migrations/002_sample_data.sql).

### 4. Run Development Server
```bash
npm run dev
```
Navigate to `http://localhost:3000`.

---

## 🛠️ CLI Development Commands

*   `npm run dev` - Starts the development server locally.
*   `npm run build` - Builds the application bundle optimized for production.
*   `npm run start` - Starts the production server.
*   `npm run lint` - Runs ESLint to verify codebase code styling and rules.

---

## 🛡️ Troubleshooting & Runtime Fixes
For resolutions of common issues like missing client configurations or window context errors in SSR, review [ERROR_FIXES.md](./ERROR_FIXES.md).

---

Built with ❤️ using Next.js 14, Supabase PostgreSQL, and Tailwind CSS.
