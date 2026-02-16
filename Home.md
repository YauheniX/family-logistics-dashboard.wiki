Welcome to the family-logistics-dashboard wiki!
### 📚 Documentation

The redesign is fully documented:

| Document                                                              | Description                                      |
| --------------------------------------------------------------------- | ------------------------------------------------ |
| **[REDESIGN_SUMMARY.md](REDESIGN_SUMMARY.md)**                   | 📋 Complete overview and getting started guide   |
| **[MULTI_TENANT_ARCHITECTURE.md](MULTI_TENANT_ARCHITECTURE.md)** | 🏗️ Architecture design, ERD, and table schemas   |
| **[PERMISSION_MATRIX.md](PERMISSION_MATRIX.md)**                 | 🔐 Complete role-based access control matrix     |
| **[NAVIGATION_STRUCTURE.md](NAVIGATION_STRUCTURE.md)**           | 🎨 UX design and navigation patterns             |
| **[SCALABILITY_NOTES.md](SCALABILITY_NOTES.md)**                 | 📊 Performance optimization and scaling strategy |
| **[MIGRATION_STRATEGY.md](MIGRATION_STRATEGY.md)**               | 🔄 Zero-downtime migration from current schema   |
| **[IMPLEMENTATION_GUIDE.md](IMPLEMENTATION_GUIDE.md)**           | 💻 Step-by-step implementation instructions      |


## 🗄️ Database Schema

```
user_profiles     — Extended user profile (display_name, avatar_url)
families          — Family groups
family_members    — Members with roles (owner | member)
shopping_lists    — Shared lists per family (active | archived)
shopping_items    — Items with quantity, category, purchase tracking
wishlists         — Personal wishlists with public share_slug
wishlist_items    — Items with priority, price, reservation support
```

### Entity Relationships

```
auth.users ──┬── user_profiles (1:1)
             ├── families (creator)
             ├── family_members (many-to-many with families)
             ├── shopping_lists (creator)
             ├── shopping_items (added_by, purchased_by)
             └── wishlists (owner)
                   └── wishlist_items (with public reservation)
```

See [`supabase/schema.sql`](supabase/schema.sql) for the full schema.

---

## 🔐 Row Level Security (RLS)

All tables have RLS enabled. Key policies:

| Table              | Rule                                                                |
| ------------------ | ------------------------------------------------------------------- |
| **user_profiles**  | Anyone can read; only own profile can be updated                    |
| **families**       | Visible only to members; only owner can update/delete               |
| **family_members** | Visible to family members; only owner can add/remove                |
| **shopping_lists** | Accessible only if user is a family member                          |
| **shopping_items** | Accessible only if parent list belongs to user's family             |
| **wishlists**      | Owner has full access; public read if `is_public = true`            |
| **wishlist_items** | Owner full access; public reservation via security-definer function |

Public wishlist reservation uses a `reserve_wishlist_item()` security-definer function that restricts updates to only `is_reserved` and `reserved_by_email` fields.

See [`supabase/rls.sql`](supabase/rls.sql) for all policies.


## 🏗️ Project Structure

```
src/
├── features/              # Feature-based architecture
│   ├── auth/              # Authentication (login, register, OAuth)
│   ├── family/            # Family groups & members
│   ├── shopping/          # Shared shopping lists & items
│   ├── wishlist/          # Personal wishlists & public sharing
│   └── shared/            # Shared domain, infrastructure, utilities
├── components/            # UI components (layout, shared)
├── views/                 # Page views
├── stores/                # Pinia stores (auth, toast)
├── composables/           # Vue composables
├── services/              # Supabase client
├── router/                # Vue Router configuration
└── config/                # Backend mode configuration
```

Each feature follows:

```
feature/
├── domain/          # Service with business logic
├── infrastructure/  # Repository (Supabase + mock)
└── presentation/    # Pinia store
```

---

## 🧪 Testing

```bash
npm test              # Run tests
npm run test:coverage # Run with coverage
npm run lint          # Lint code
npm run build         # Production build
```

## 🚀 Quick Start

### Option A: Frontend-Only Mode (No Backend)

```bash
git clone https://github.com/YauheniX/family-logistics-dashboard.git
cd family-logistics-dashboard
npm install
npm run dev
```

Visit `http://localhost:5173` — uses localStorage, no Supabase needed.

### Option B: Full-Stack Mode (Supabase Backend)

See the **[🔧 Supabase Setup](#supabase-setup)** section below for detailed instructions.

---

## 🔧 Supabase Setup

> **Complete guide**: [SUPABASE_PRODUCTION_SETUP.md](SUPABASE_PRODUCTION_SETUP.md)

### Quick Setup (3 steps)

1. **Run the interactive setup script**:

   ```bash
   npm run supabase:init
   ```

   This will prompt you for your Supabase URL and anon key, then create a `.env` file.

2. **Run database migrations** in [Supabase SQL Editor](https://supabase.com/dashboard):
   - Execute `supabase/schema.sql` (creates tables)
   - Execute `supabase/rls.sql` (enables security)

3. **Create storage bucket** in [Supabase Storage](https://supabase.com/dashboard):
   - Name: `wishlist-images`
   - Public: ✅ Yes

### Verify Your Setup

```bash
npm run supabase:verify
```

This checks:

- ✅ Environment variables are set
- ✅ Connection to Supabase works
- ✅ All tables exist
- ✅ Storage bucket exists
- ✅ RLS policies enabled

### Get Supabase Credentials

1. Create a project at [supabase.com](https://supabase.com)
2. Go to **Project Settings** → **API**
3. Copy:
   - **Project URL** (`VITE_SUPABASE_URL`)
   - **anon/public key** (`VITE_SUPABASE_ANON_KEY`)

### Optional: Google OAuth

See [SUPABASE_PRODUCTION_SETUP.md#configure-google-oauth](SUPABASE_PRODUCTION_SETUP.md#configure-google-oauth) for Google sign-in setup.

---

## 🌐 Public Wishlist Sharing

Wishlists can be shared publicly via a unique URL:

```
https://your-app.com/#/wishlist/<share_slug>
```

**How it works:**

- Wishlist owner sets `is_public = true` and copies the share link
- Anyone with the link can view the wishlist items
- Visitors can **reserve items** by clicking "Reserve" (optionally providing their email)
- The wishlist owner can see who reserved each item
- No login is required for public visitors

---

## 🚀 Deploy to Vercel

1. Import your repository at [vercel.com](https://vercel.com)
2. Set environment variables:
   - `VITE_SUPABASE_URL` — Your Supabase project URL
   - `VITE_SUPABASE_ANON_KEY` — Your Supabase anon key
3. Deploy

For mock mode: set `VITE_USE_MOCK_BACKEND=true` (no Supabase needed).

---