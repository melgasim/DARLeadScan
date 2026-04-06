# DAR-LeadScan

**AI-Powered Exhibition Lead Capture & Management Platform**

A production-ready, multi-tenant SaaS application designed for capturing and managing leads during agricultural and industrial exhibitions. Built with an offline-first architecture and AI-powered data extraction.

---

## 🚀 Features

### Lead Capture
- **OCR Business Card Scanner** — Photograph a business card and AI extracts all contact information (name, phone, email, company, job title) automatically
- **Voice AI** — Speak naturally about a lead in English, Arabic, or Turkish; AI extracts structured data and fills the form
- **AI Cleaner** — Automatically cleans OCR artifacts for accurate, production-ready data
- **Offline Mode** — Full PWA support with IndexedDB; leads sync automatically when connectivity returns

### Multi-Tenant Architecture
- **Company Management** — Create and manage multiple companies with isolated data
- **Subscription Plans** — Configurable plans with user limits, event limits, and feature toggles (OCR, Voice AI, Export, Analytics)
- **Dynamic Feature Control** — Features enable/disable instantly based on active subscription

### User & Access Control
- **5-Level RBAC** — Super Admin → Admin → Manager → Sales → Viewer
- **User Management** — Create, edit, delete, suspend/activate users with full control
- **Password Management** — Super Admin can change any user's password; users cannot self-register
- **Role Promotion** — Promote any user to any role including Super Admin

### Analytics & Export
- **Dashboard** — Real-time stats with lead scoring (hot/warm/cold), daily captures, trend analysis
- **Reports** — Interactive charts: score distribution (pie), daily trends (area), country/product demand (bar)
- **Excel Export** — Branded spreadsheets with company name, RTL support, and rights notice
- **JSON Backup & Restore** — Comprehensive backup of all accessible data with full restore capability

### Platform Management (Super Admin)
- **Subscription Management** — Create/edit/delete plans, manage all subscribers centrally
- **Renewal Requests** — Company admins request renewals; Super Admin reviews with full company context
- **Country Management** — Multilingual country list (EN/AR/TR) with region codes
- **System Reset** — Clean slate with safety confirmations; Super Admin account preserved
- **Profile Settings** — Update name and password from Settings

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React 18, TypeScript 5, Vite 5 |
| **Styling** | Tailwind CSS v3, shadcn/ui components |
| **State** | Zustand (global), React Query (server) |
| **Offline** | Dexie.js (IndexedDB), Service Workers, PWA |
| **Backend** | Supabase (PostgreSQL, Auth, Edge Functions) |
| **AI** | Lovable AI (Gemini 2.5 Flash for OCR/Voice) |
| **i18n** | Custom lightweight i18n (EN, AR RTL, TR) |

---

## 📁 Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── ui/              # shadcn/ui base components
│   ├── AppLayout.tsx    # Main layout with responsive nav
│   ├── LanguageToggle.tsx
│   ├── OCRScanner.tsx   # AI-powered business card scanner
│   ├── OfflineIndicator.tsx
│   └── VoiceRecorder.tsx
├── hooks/               # Custom React hooks
│   ├── useRBAC.ts       # Role-based access control
│   ├── useSubscription.ts
│   ├── useOfflineSync.ts
│   └── use-mobile.tsx
├── lib/                 # Utilities and helpers
│   ├── edgeFunctions.ts # Type-safe edge function calls
│   ├── i18n.ts          # Translations (EN/AR/TR)
│   ├── offlineDb.ts     # Dexie IndexedDB schema
│   └── utils.ts
├── pages/               # Route-level components
│   ├── Dashboard.tsx
│   ├── AddLead.tsx
│   ├── LeadList.tsx
│   ├── LeadDetail.tsx
│   ├── Reports.tsx
│   ├── Settings.tsx
│   ├── UserManagement.tsx
│   ├── SuperAdmin.tsx
│   ├── CompanyManagement.tsx
│   ├── SubscriptionManagement.tsx
│   ├── CountryManagement.tsx
│   ├── RenewalRequests.tsx
│   ├── Help.tsx
│   └── Login.tsx
├── stores/              # Zustand state stores
│   ├── appStore.ts      # Language, online status
│   └── authStore.ts     # Auth session, profile, role
└── integrations/        # Auto-generated Supabase client
    └── supabase/

supabase/
├── functions/           # Edge Functions
│   ├── create-user/     # User creation with validation
│   ├── manage-user/     # Edit, delete, suspend, password change
│   ├── export-leads/    # Excel export with branding
│   ├── process-ocr/     # AI business card extraction
│   └── process-voice/   # AI voice note extraction
└── migrations/          # Database schema migrations
```

---

## 🔐 Security

- **Row-Level Security (RLS)** on all tables with security-definer functions
- **Role hierarchy** enforced server-side via Edge Functions
- **No public registration** — all users created by Super Admin
- **JWT authentication** with auto-refresh tokens
- **Input validation** on both client and server
- **Subscription enforcement** on user creation and feature access

---

## 🌐 Internationalization

Full trilingual support:
- 🇬🇧 **English** (LTR)
- 🇸🇦 **Arabic** (RTL with full bidirectional layout)
- 🇹🇷 **Turkish** (LTR)

Language toggle available on login and all authenticated pages.

---

## 📱 PWA Support

- Installable on Android, iOS, and desktop
- Offline-first with IndexedDB data persistence
- Automatic sync on reconnection with conflict resolution
- Install prompt on login page
- Service worker for caching

---

## 🗄️ Database Schema

| Table | Purpose |
|-------|---------|
| `companies` | Multi-tenant company records |
| `profiles` | User profile data linked to auth |
| `user_roles` | RBAC role assignments |
| `plans` | Subscription plan definitions |
| `subscriptions` | Active company subscriptions |
| `leads` | Captured lead data |
| `exhibitions` | Exhibition/event records |
| `countries` | Multilingual country reference |
| `renewal_requests` | Subscription renewal workflow |

---

## 🚀 Getting Started

1. The application is deployed and accessible via the preview URL
2. Log in with Super Admin credentials (`admin@example.com`)
3. Create companies, assign plans, and add users
4. Users can start capturing leads at exhibitions

---

## 📄 License

Proprietary — All rights reserved.
