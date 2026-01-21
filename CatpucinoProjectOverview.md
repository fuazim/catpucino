========================
MASTER PROMPT — CATPUCCINO (FULL PROJECT)
========================
You are a senior full-stack engineer.

Build a full-stack coffee ordering web application called "CATPUCCINO".

Tech stack:

- Framework: SvelteKit (TypeScript)
- Styling: Tailwind CSS
- Database & Auth: Supabase (PostgreSQL)
- State management: Svelte stores

Project overview:
CATPUCCINO is a playful coffee brand with a cat mascot. The website allows customers to browse products, add items to a cart, place orders, and pick up their order at a selected branch.

Main features:

1. Public-facing website for customers
2. Product catalog
3. Cart and checkout system
4. Pickup-based ordering (no online payment)
5. Admin dashboard with authentication
6. Role-based access:
   - Admin: manage products, branches, users, and all orders
   - Cashier: manage orders for their assigned branch only

The system should be functional, cleanly structured, and suitable for a portfolio project.
Avoid unnecessary complexity.

Follow best practices:

- Clear folder structure
- Small reusable components
- Server-side validation
- Clean API boundaries (SvelteKit server routes)
- Role-based access control
- Basic error handling and loading states

========================
PART 1 — PROJECT SETUP (SvelteKit + Tailwind)
========================
Initialize a new SvelteKit project with TypeScript.

Requirements:

- Install and configure Tailwind CSS
- Set up a clean base layout
- Prepare folder structure for:
  - src/lib/components
  - src/lib/stores
  - src/lib/services
  - src/lib/utils
  - src/routes
- Ensure the project runs without errors

Do not implement features yet.
Focus only on clean scaffolding.

========================
PART 2 — SUPABASE CONNECTION & AUTH FOUNDATION
========================
Integrate Supabase into the SvelteKit project.

Requirements:

- Create a Supabase client in src/lib/services/supabaseClient.ts
- Use environment variables securely (.env + SvelteKit private/public env patterns)
- Implement basic authentication (email/password) helpers
- Prepare a profiles table concept to store:
  - user_id
  - role (admin/cashier)
  - branch_id (nullable for admin)

Do not build UI yet.
Focus on Supabase connection and auth setup patterns that will be used later.

========================
PART 3 — DATABASE SCHEMA (Supabase SQL, ready to run)
========================
Design a PostgreSQL schema for CATPUCCINO using Supabase.

Tables required:

- products
- branches (pickup locations)
- orders
- order_items
- profiles

Each table should include:

- Primary keys
- Foreign keys
- Timestamps
- Appropriate data types

Orders status flow:
pending → prepared → ready → completed

Provide SQL statements ready to run in Supabase (create tables + constraints + indexes).
Also include a minimal seed insert example for:

- 3 products
- 2 branches

Keep it simple and realistic.

========================
PART 4 — PUBLIC FRONTEND ROUTES (structure first)
========================
Create the public-facing website structure using SvelteKit and Tailwind CSS.

Pages/routes:

- / (Home)
- /products
- /cart
- /checkout
- /locations
- /order/success

Focus on routing, layouts, and placeholder UI blocks only.
Do not connect to Supabase yet.
Use components and keep pages clean.

========================
PART 5 — FRONTEND UI (SECTION BY SECTION)
========================
Goal: Build the customer UI section-by-section so it’s easy to implement progressively.
Style direction:

- Playful, cozy, clean
- Soft neutral background
- Rounded medium corners
- Light shadows
- Mobile-first, desktop-friendly
- Avoid heavy animations

Create these components under src/lib/components:

[PART 5.1] NAVBAR
Create a responsive Navbar component for CATPUCCINO.
Content:

- Brand logo (text + cat icon placeholder)
- Menu links: Menu, Locations
- Cart icon with item count badge
  Style:
- Sticky top navbar
- Light shadow
- Mobile-first
  Use Tailwind only.

[PART 5.2] HERO SECTION
Create a Hero section component for the homepage.
Content:

- Headline: "Coffee that makes you purr."
- Short subheadline
- Primary button: "Order Now"
- Placeholder for mascot illustration
  Layout:
- Responsive, text + image
  Style:
- Cozy background, clear CTA

[PART 5.3] FEATURE HIGHLIGHTS
Create a Feature Highlights section with 3 cards:

- Fresh Brewed
- Easy Pickup
- Cute Experience
  Layout:
- Responsive grid
  Style:
- Subtle hover

[PART 5.4] PRODUCT LIST SECTION (UI only)
Create a Product List section with product cards (UI placeholders first).
Each card:

- Product image placeholder
- Name
- Price
- Add to Cart button
  Grid:
- 2 cols on mobile, 4 on desktop

[PART 5.5] CART PAGE UI
Create a Cart page UI:

- List items
- Quantity controls (+/-)
- Remove
- Total price
- Checkout button
  Empty state message included.

[PART 5.6] CHECKOUT PAGE UI
Create a Checkout page UI:
Form:

- Name
- Phone number
- Pickup location dropdown
  Summary:
- Items + total
  Button:
- Place order

[PART 5.7] LOCATIONS PAGE UI
Create a Locations page UI:

- Card list of branches with name, address, hours

[PART 5.8] ORDER SUCCESS PAGE UI
Create an Order Success page UI:

- Confirmation message
- Order ID placeholder
- Pickup location placeholder
- Status: Pending

[PART 5.9] FOOTER
Create a simple Footer component with:

- Logo
- Social icons placeholders
- Copyright

Implement all components with Tailwind and ensure a consistent look.

========================
PART 6 — CART STATE MANAGEMENT (Svelte stores + localStorage)
========================
Implement cart state management using Svelte stores.

Requirements:

- Create cart store in src/lib/stores/cartStore.ts
- Functions:
  - addToCart(product)
  - removeFromCart(productId)
  - increment(productId)
  - decrement(productId)
  - clearCart()
  - getTotal()
- Persist cart to localStorage and hydrate on load
- Ensure SSR safety (guard localStorage access)

Integrate store into:

- Product cards (Add to cart)
- Cart page (quantity controls)
- Checkout page (summary)

========================
PART 7 — SUPABASE DATA FETCH (Public: products + branches)
========================
Connect the public UI to Supabase.

Requirements:

- Fetch products from Supabase (only is_active = true)
- Fetch branches from Supabase (only active branches)
- Use SvelteKit load functions appropriately
- Add loading and error states
- Ensure the UI renders cleanly with real data

Do not implement ordering submission yet.
Only read operations.

========================
PART 8 — CHECKOUT SUBMISSION (Create Orders)
========================
Implement checkout submission.

Requirements:

- On checkout submit:
  - validate name, phone, branch selected, cart not empty
  - create an order record in Supabase orders table
  - create order_items rows for each cart item
  - calculate total on server-side
- Use SvelteKit server routes (/api/orders) for submission
- Return created order id
- Redirect to /order/success with order id

No payment integration.
Pickup only.

========================
PART 9 — ADMIN AUTH & ROLE-BASED ROUTE GUARD
========================
Implement admin authentication and role-based access control.

Requirements:

- Admin login page: /admin/login
- Protect /admin routes
- Redirect unauthenticated users to /admin/login
- Load current user role and branch from profiles table
- Role behavior:
  - admin: access all admin pages
  - cashier: only Dashboard + Orders, limited to assigned branch

Use SvelteKit server-side guards (hooks + layout load).
Include clean error handling and logout.

========================
PART 10 — ADMIN DASHBOARD UI (Layout + Pages)
========================
Build Admin Dashboard UI using SvelteKit + Tailwind.

Layout:

- Sidebar + top bar + content
  Menu:
- Dashboard
- Orders
- Products (admin only)
- Branches (admin only)
- Users (optional: only if simple)
  Pages:
- /admin/dashboard
- /admin/orders
- /admin/products (admin only)
- /admin/branches (admin only)

Style:

- Clean, professional, simple tables, readable spacing
  Avoid heavy animations.
  Include empty/loading states.

========================
PART 11 — ORDER MANAGEMENT (Admin + Cashier)
========================
Implement order management.

Requirements:

- Admin sees all orders
- Cashier sees orders ONLY for their branch_id
- Orders list should show:
  - order id
  - customer name
  - phone
  - branch
  - total
  - status
  - created_at
- Status updates via buttons:
  pending → prepared → ready → completed
- Use SvelteKit server routes for status updates
- Enforce role checks server-side (not just UI)
- Ensure cashier cannot update orders from other branches

========================
PART 12 — PRODUCT MANAGEMENT (Admin only)
========================
Implement product management (admin only).

Features:

- Create product
- Edit product
- Toggle is_active
- Optional image_url field

Rules:

- Inactive products do not appear on public website
- Validate input server-side

========================
PART 13 — BRANCH MANAGEMENT (Admin only)
========================
Implement branch (pickup location) management (admin only).

Features:

- Create branch
- Edit branch
- Toggle active
  Fields:
- name
- address
- opening_hours

Ensure branches appear on public website only if active.

========================
PART 14 — PROFILES & CASHIER ASSIGNMENT (Simple)
========================
Implement simple user role management.

Requirements:

- profiles table holds role and branch_id
- Provide a simple admin-only UI or admin action to assign:
  - cashier role
  - branch_id
    Options:
- Minimal UI: dropdown user + role + branch
- Or a simple SQL seed approach documented in README

Keep it functional but not overbuilt.

========================
PART 15 — SECURITY (Supabase RLS Policies)
========================
Provide Supabase Row Level Security policies.

Requirements:

- products: public read for active products, admin write
- branches: public read for active branches, admin write
- orders/order_items:
  - only admin can read all
  - cashier can read only orders for their branch
  - cashier can update order status only for their branch
- profiles:
  - users can read their own profile
  - admin can read all

Provide SQL policies ready to run.
Keep policies minimal and correct.

========================
PART 16 — POLISH FOR PORTFOLIO (README + cleanup)
========================
Prepare the project for portfolio presentation.

Tasks:

- Refactor for readability
- Ensure consistent naming and folder structure
- Add basic error handling and loading states
- Create a README.md explaining:
  - overview
  - stack
  - features
  - user roles
  - how to run locally
  - how to set up Supabase (env vars + SQL)
  - screenshots suggestions
- Provide a short case study narrative (problem → solution → features → stack → results)
