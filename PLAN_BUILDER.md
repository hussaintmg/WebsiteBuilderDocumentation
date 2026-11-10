# Plan Builder Specification & Generation Engine

> **Applicability:** This is a planning template, not a mandatory architecture. Read [EXECUTION_CONTRACT.md](./EXECUTION_CONTRACT.md) first. The Next.js + MongoDB + Tailwind structure below is an example profile only. For an existing project, preserve its actual stack; for a greenfield project, choose each technology from requirements and trade-offs. Mark irrelevant modules NOT APPLICABLE instead of enabling everything.

> **FOR THE AGENT**: Use this guide as a starting template when project planning benefits from a dedicated `.project/` area. First derive the plan from the user's interview responses, observed repository, and [Engineering Excellence Playbook](./modules/ENGINEERING_EXCELLENCE_PLAYBOOK.md). Preserve an established planning system if the project already has one.

> **Template use rule:** This file contains many examples from a large SaaS profile. Never copy its full directory tree, feature matrix, acceptance criteria, architecture, or six sprint phases as universal requirements. Select only items justified by the product; remove or mark the rest `NOT APPLICABLE` with a short reason. Authentication, RBAC, multi-tenancy, database models, payment, CMS, AI, chat, 3D, sidebars, animations, and named libraries are opt-in capabilities. A small static site may need only content, routing, accessibility, metadata, and deployment notes.

---

## 🏗️ The Project Blueprint Directory Structure

When the repository has no suitable planning location, create a dedicated project folder at the root (or the established per-project location in a monorepo):

```
<project_root>/
├── FILE-MAP.md                        # Living verified navigation map & functional index
└── .project/                          # Single-project app (OR /projects/<name>/ in a monorepo)
    ├── PLAN.md                        # Master scope, stack, requirements, and module selection
    ├── ARCHITECTURE.md                # System design, data models, API endpoints, component tree
    ├── RULES.md                       # Tailored engineering, security, and styling constraints
    └── SPRINTS.md                     # Step-by-step phased execution plan with test checkboxes
```

---

## 📄 File 1: `/.project/PLAN.md` Template

Generate `PLAN.md` from the following adaptable layout. Keep the sections that answer real project questions; omit or mark inapplicable examples instead of leaving speculative features enabled:

```markdown
# Project Plan: [Project Name]

## 1. Executive Summary & Objective
- **Description**: [Concise 2-3 sentence summary of the application]
- **Target Audience / End Users**: [Customers, Internal Staff, B2B Clients, Enterprise Admins]
- **Deployment Target**: [Vercel, AWS, VPS, Docker, Serverless]

## 2. Technical Stack Matrix
- **Scope**: [Fullstack | Frontend Only | Backend Only | Standalone APIs]
- **Frontend Framework**: [Next.js App Router | Vite + React | Other]
- **Styling Engine**: Project-native styling system (Tailwind is one option)
- **Typography Choice**: [Display: Neofolio / Nexo Kora / Bierika / OSIRIS | Body: Plus Jakarta Sans / Outfit]
- **Animation Stack**: [Framer Motion + GSAP ScrollTrigger | Three.js (Optional with User Permission)]
- **Icon Ecosystem**: [Lucide React + Animated Icons (Lordicon, Icons8, LottieFlow, LottieFiles)]
- **UI Architecture**: [Floating Label Inputs (No Placeholders) | Resizable dvh Sidebar | Public Mobile Bottom Bar with "More" Drawer | Dashboard Floating "Menu"/"Close" Pill | Framer Toasts]
- **Backend Framework**: [FastAPI (ASGI) | Next.js Serverless Route Handlers | Node Express]
- **Database & Storage**: Database selected from domain, hosting, scale and team requirements
- **ODM / Query Driver**: **Mongoose (Next.js/Node) | Motor / Beanie (FastAPI Python)**
- **Authentication**: [NextAuth/Auth.js | Supabase Auth | Custom JWT + Custom AI Face Models]
- **State Management**: [Zustand | React Query (TanStack) | Context API]
- **Capacity & Scaling Tier**: [Tier 1 (<10k Users, <100 RPS, Lightweight In-Memory) | Tier 2 (10k–100k Users, 100–1,000 RPS, ALB + Redis + BullMQ) | Tier 3 (100k–1M+ Users, 1,000–10,000+ RPS, Multi-AZ ALB + L1/L2 Pub/Sub Cache + Worker Pool)]
- **Worker Queue & Failover**: [In-Process (Tier 1) | BullMQ Redis 30s Heartbeat Lease with Auto-Failover (Tier 2 & 3)]
- **Circuit Breaker Engine**: [In-Memory | Distributed Redis Circuit Breaker for Payments & External Gateways]

## 3. Active Feature Modules
| Module | Status | Configuration / Notes |
| :--- | :--- | :--- |
| **RBAC System** | [Enabled/Disabled] | Roles: Developer, Owner, Admin, Staff, Customer |
| **Multi-Tenancy** | [Enabled/Disabled] | [Single-tenant | Multi-company (Subdomains / Custom Domains)] |
| **Order Slide Workflow** | [Enabled/Disabled] | Table View + 1-by-1 Slide Carousel with Fast Actions |
| **CMS Engine** | [Enabled/Disabled] | [Integrated in Dashboard (/dashboard/cms) | Standalone Portal (/cms)] + Dual WYSIWYG/Monaco Sync, Variable Registry, Visual Workflow Studio, 30 Templates, Section SDK, FFmpeg Scroll Video, Dynamic PDF Canvas Studio, Email Builder, WhatsApp Studio, Central Assets DAM (Auto-Ingestion & Video Previewer), Website Details Cascading, Auth Pages Theme Customizer & Multi-Tenant CMS Delegation |
| **Keyboard Shortcuts** | [Enabled/Disabled] | [Basic (Cmd+K, Esc) | Master (Vim-style, Hotkeys)] |
| **Facelock / Biometrics** | [Enabled/Disabled] | Custom AI Face Models (128-d Vector Embeddings, No Passkeys) |
| **Automations & SMTP** | [Enabled/Disabled] | SMTP emails + WhatsApp Business alerts |
| **Settings System** | Conditional | Dual-tier: Normal Settings + System Settings (SMTP, WA, Multi-Storage, Multi-Key AI) |
| **Route Proxy & Protection** | Conditional (when auth/protected routes exist) | Edge Middleware (`middleware.ts`), Interception Toasts & Login/Logout Cache Invalidation |
| **Dynamic Feature Flags** | [Enabled/Disabled] | Developer/Owner toggle matrix with strict Zero-Leak UI elimination |
| **Developer Payment Safeguard** | [Enabled/Disabled] | Grace period up to 8th of month, Owner-only banner |
| **Custom 404 Experience** | Optional product choice | Standalone `app/not-found.tsx` with playable HTML5 Canvas arcade mini-game, high score counter & return CTAs |
| **Models & State/Data Layer** | Conditional | Dedicated root `/models` (1 file per MongoDB model) + root `/context` (1 context per model + 3 global), context-first API encapsulation (Zero direct component API calls), in-place state mutation & single-fetch guarantee |
| **Backend Scaling & Resilience Engine** | When scale/reliability requirements justify it | 3-Tier Progressive Capacity Matrix, BullMQ 30s Heartbeat Lease Worker Failover, Two-Tier L1/L2 Cache with Redis Pub/Sub Invalidation, Payment Circuit Breaker & Safe Add/Remove Adapter Protocol (`modules/BACKEND_SCALING_AND_RESILIENCE_ARCHITECTURE.md`) |
| **Advanced System Designs & Hyper-Scale Patterns** | [Enabled/Disabled] | 20M Likes Buffer, Hybrid Push/Pull Feeds, Millions-Scale Reminders, Uber H3 Hexagonal Rides with Surge Pricing, CQRS Search, and 20 Production System Designs (`modules/ADVANCED_SYSTEM_DESIGNS_AND_HIGH_SCALE_PATTERNS.md`) |
| **Payment Idempotency & Reconciliation Engine** | [Enabled/Disabled] | Order-bound idempotency keys, Redis Mutex locking, Inquire-Before-Charge (IBC) timeout recovery, dual webhooks + BullMQ poller reconciliation (`modules/PAYMENT_IDEMPOTENCY_AND_RECONCILIATION_ENGINE.md`) |
| **Multi-Storage Polymorphic Media Engine** | [Enabled/Disabled] | Heterogeneous storage (Local, Vercel Blob, Supabase, Firebase, S3/R2, GridFS), presigned uploads, 2MB chunked GridFS streaming for Vercel Free plan, polymorphic `<UnifiedMedia />` resolver (`modules/MULTI_STORAGE_POLYMORPHIC_MEDIA_ENGINE.md`) |
| **Low-Bandwidth & Performance** | When required by measured constraints | Optional techniques include adaptive images, server rendering/streaming, data projection, carefully scoped caching, and measured asset budgets; choose from evidence (`modules/LOW_BANDWIDTH_AND_EXTREME_PERFORMANCE_ENGINE.md`) |
| **Optimistic Rapid-Click Batching Engine** | For high-frequency interactions where it fits | Optional optimistic updates, debouncing, and request cancellation for interactions whose semantics allow them; define latency and consistency expectations from measurements (`modules/OPTIMISTIC_RAPID_CLICK_BATCHING_ENGINE.md`) |
| **Existing Project Retrofit Engine** | [Enabled/Disabled] | scoped, dependency-aware retrofit with independent review and evidence-based verification (`modules/EXISTING_PROJECT_RETROFIT_ENGINE.md`) |
| **Screen-Level Genie Trash Bin Deletion** | [Enabled/Disabled] | Kinetic right-edge bin entrance, screen portal elevation via getBoundingClientRect, 3D vacuum siphon drop, and layout glide re-flow (`design-system/APPLE_GENIE_TRASH_BIN_DELETION_SYSTEM.md`) |

## 4. Acceptance Criteria & Success Metrics

Replace the illustrative criteria below with criteria for this product. Include authentication, authorization, and tenant isolation only when the product uses accounts, roles, or tenants; do not copy criteria that do not apply.
- [ ] Users can authenticate via configured auth methods.
- [ ] Auth pages (`/login`, `/signup`, `/forgot-password`, `/reset-password`) feature ZERO demo credentials or quick-login buttons, and implement full bidirectional navigation ergonomics (Login ⇄ Signup ⇄ Forgot Password).
- [ ] Strict role-based permissions prevent unauthorized page visits and button actions.
- [ ] All forms feature robust validation with clear, responsive error toasts.
- [ ] Zero layout shifts, high aesthetic standard (curated typography, dark mode, smooth transitions).
- [ ] Every required acceptance criterion has fresh evidence; unconfigured checks are explicitly marked NOT CONFIGURED.
- [ ] Production build passes with zero lint, type, or runtime errors.
```

---

## 🏛️ File 2: `/.project/ARCHITECTURE.md` Template

The agent must define the technical blueprint and data flows:

```markdown
# Architecture Specification: [Project Name]

## 1. System Topology & Data Flow
\`\`\`mermaid
graph TD
    Client[Web Browser / Client]
    Client -->|HTTPS / WSS| Frontend[Frontend (Next.js / React)]
    Frontend -->|REST / Typed API| Backend[Backend API (FastAPI / Serverless)]
    Backend -->|Auth Verification| AuthMiddleware[RBAC & Auth Middleware]
    AuthMiddleware -->|ODM / Queries| DB[(Database / MongoDB)]
    Backend -->|Webhooks / Notifications| External[WhatsApp / SMTP Services]
\`\`\`

## 2. Example Directory & Component Structure (Next.js Profile Only)
```
<project_root>/
├── app/                               # Next.js App Router (Root-level, NO src/ wrapper)
│   ├── (auth)/                        # Grouped auth routes (login, register, facelock)
│   ├── (dashboard)/                   # Protected dashboard routes (orders, cms, settings)
│   ├── (public)/                      # Public marketing / storefront routes
│   ├── api/                           # Serverless route handlers (REST endpoints, webhooks)
│   │   ├── auth/                      # Authentication endpoints
│   │   ├── payments/                  # Payment idempotency & webhook handlers
│   │   ├── media/                     # Streaming cached media (/api/media/[id]) & chunked upload
│   │   └── [resource]/                # Domain resource endpoints
│   ├── favicon.ico                    # Favicon
│   ├── globals.css                    # Tailwind CSS directives & theme variables
│   ├── layout.tsx                     # Root HTML, Fonts, and Master Provider tree
│   ├── not-found.tsx                  # Standalone 404 Canvas Mini-Game page
│   └── page.tsx                       # Public Home Landing Page
├── components/                        # Reusable React UI components
│   ├── ui/                            # Atomic primitives (Button, AppleGenieModal, FloatingInput, Badge, Toast)
│   ├── layout/                        # Sidebar, Navbar, PublicMobileBottomBar, DashboardMenuPill
│   ├── media/                         # UnifiedMedia, AdaptiveImage, VideoPlayer
│   └── modules/                       # Subsystem UI (OrderSlideView, CMSBuilder, FacelockScanner)
├── context/                           # Root domain state contexts (1 per model + Auth, Theme, Settings)
├── models/                            # Root MongoDB / Mongoose models (1 file per collection: User.ts, Order.ts, MediaAsset.ts)
├── hooks/                             # Custom React hooks (useAuth, useNetworkQuality, useResilientPayment, useMultiStorageUpload)
├── lib/                               # Server utilities, DB connection, storage adapters, payment locks
│   ├── db/                            # MongoDB connection pool (dbConnect.ts)
│   ├── storage/                       # Storage adapters (Supabase, Vercel Blob, GridFS, S3)
│   ├── payments/                      # Payment adapters & mutex locks (paymentLock.ts, jazzCashAdapter.ts)
│   └── utils/                         # Pure utility functions (formatting, CN helper)
├── public/                            # Static public assets (SVGs, brand logos, favicons suite, manifest)
├── styles/                            # Design tokens, keyframe animations, font definitions
├── rules/                             # Project-specific rules (generated from framework)
├── FILE-MAP.md                        # Living verified repository navigation map
├── .env.example                       # Documented environment variables template
├── next.config.ts                     # Next.js configuration (with edge image domains)
├── tailwind.config.ts                 # Tailwind configuration (dark mode, custom fonts, plugins)
└── tsconfig.json                      # Strict TypeScript configuration with root alias paths ("@/*": ["./*"])
```

## 3. Optional Database Schema Blueprint (MongoDB / NoSQL Example)
Define core document collections (users, companies/tenants, roles, orders, cms_posts, audit_logs).
Include BSON ObjectIds, tenant scoping (`companyId`), compound indexes, and validation rules.

## 4. API Endpoints Contract
List all endpoints with HTTP Method, Path, Required Role, and Payload summary.
Example:
- `POST /api/v1/auth/login` (Public)
- `GET /api/v1/orders` (Auth: Staff, Admin, Owner)
- `PATCH /api/v1/orders/:id/status` (Auth: Action permission `orders:edit`)
- `DELETE /api/v1/orders/:id` (Auth: Action permission `orders:delete` - Owner/Admin only)
```

---

## 🛡️ File 3: `/.project/RULES.md` Template

Compile project-specific rules selected from `design-system/` (visual design) and `rules/` (engineering/security):
1. **Design Rules**: Palette tokens, CSS variables, dark/light contrast rules, responsive breakpoints.
2. **Backend & API Connection Rules**: API base URLs, typed error responses, CORS whitelists, connection timeouts.
3. **RBAC Guardrails**: Hierarchy tree, protected roles (Owner cannot be degraded; Developer cannot tamper business data).
4. **Developer Payment Safeguard Rules**: Logic for `{ paymentClear: boolean }`, 8th-day grace period, and Owner sticky banner.

---

---

## 🏃 File 4: `/.project/SPRINTS.md` Template

Structure the implementation plan as dependency-aware slices. The six phases below are examples from a full SaaS build; adapt, merge, reorder, omit, or mark individual capabilities `NOT APPLICABLE` using [`rules/EXPERT_ENGINEERING_AND_PHASED_PLANNING_SYSTEM.md`](rules/EXPERT_ENGINEERING_AND_PHASED_PLANNING_SYSTEM.md) and the project requirements.

> **Sprint checklist rule:** The unchecked items below are a menu of examples, not work that every project must accept. Before copying them into a project plan, keep only relevant deliverables, rewrite them for the chosen stack, and remove or mark inapplicable steps. Do not add account, database, React Context, payment, AI, 3D, or named visual features unless the user's product requires them.

> 🛡️ **THE OPEN-CLOSED PHASED BUILD LAW**:  
> Every phase should preserve verified working behavior and integrate through the project's established interfaces. Modular files are preferred when they improve cohesion and maintainability; do not split code into new files mechanically or refactor unrelated working code.

```markdown
# Implementation Sprints: [Project Name]

- [ ] **Phase 1: Selected Foundations and Identity (when required)**
  - [ ] Initialize the selected framework/runtime and its native type/config setup.
  - [ ] Configure database connection pool and environment variables template (`.env.example`)
  - [ ] Add data/state structures appropriate to the selected storage and application architecture
  - [ ] If accounts are required, integrate the selected identity/session approach and only the required account flows
  - [ ] Mount root navigation shells (Topbar and Sidebar skeleton)
  - [ ] Verification Gate: The selected foundation supports the first workflow; include signup/login checks only if accounts are required

- [ ] **Phase 2: Core Domain Purpose & Business Workflows (Functional Minimal Core)**
  - [ ] Define domain models and tenant scoping only when the selected database/product requires them.
  - [ ] Assign domain API and state ownership using the project's established architecture (React Context is one option)
  - [ ] Implement required API routes or server actions with relevant validation and authorization
  - [ ] Build functional master data tables and input forms (functional end-to-end before heavy styling)
  - [ ] Verification Gate: Primary workflow reaches the expected persisted state and handles relevant failure paths

- [ ] **Phase 3: User Experience, Design System & Ergonomics (when in scope)**
  - [ ] Implement the selected styling system and design tokens per [`design-system/01_CSS_PROPERTIES_REFERENCE.md`](design-system/01_CSS_PROPERTIES_REFERENCE.md)
  - [ ] Select visual effects and UI patterns only when they suit the product and user tasks; keep accessible semantics and project conventions
  - [ ] Implement card layouts and stacked decks (Fan-Out, 3D Tilt, Bento Grids) per [`design-system/04_CARDS_AND_CARD_STACKS_LIBRARY.md`](design-system/04_CARDS_AND_CARD_STACKS_LIBRARY.md)
  - [ ] Configure keyframes, transitions, and scroll animations per [`design-system/05_ANIMATIONS_CATALOGUE.md`](design-system/05_ANIMATIONS_CATALOGUE.md)
  - [ ] Structure full page sections per [`design-system/06_WEBSITE_SECTIONS_LIBRARY.md`](design-system/06_WEBSITE_SECTIONS_LIBRARY.md) and industry archetypes per [`design-system/07_WEBSITE_DESIGN_PATTERNS.md`](design-system/07_WEBSITE_DESIGN_PATTERNS.md)
  - [ ] Select navigation and layout patterns from the product's information architecture and supported devices
  - [ ] Verification Gate: Review representative supported viewports and relevant keyboard, accessibility, and motion states

- [ ] **Phase 4: Additional Product Capabilities (when required)**
  - *(Choose file boundaries and integration points that fit the existing architecture; avoid universal no-edit rules.)*
  - [ ] Subsystem A: Omni-Chat & Socket.IO (`modules/CHAT_AND_COMMUNICATION_SYSTEM.md`) + Lightweight Concurrency (`modules/CHAT_LIGHTWEIGHT_CONCURRENCY_AND_COMPRESSION.md`)
  - [ ] Subsystem B: Autonomous AI Copilot with Voice Waveforms & Confirmation Gates (`modules/AI_ASSISTANT_AND_COPILOT_SYSTEM.md`)
  - [ ] Subsystem C: Next-Gen CMS Engine & 2D Vector Canvas with Knife Tool (`modules/CMS_ENGINE.md`)
  - [ ] Subsystem D: Public Enquiries & Leads Triage with Honeypot Defense (`modules/ENQUIRIES_AND_LEADS_SYSTEM.md`)
  - [ ] Subsystem E: Newsletter Canvas Studio & Blog Engine with Dynamic CMS Loop (`modules/NEWSLETTER_AND_BLOGS_SYSTEM.md`)
  - [ ] Subsystem F: Automations, SMTP & WhatsApp Dispatches (`modules/AUTOMATIONS_AND_NOTIFICATIONS.md`)
  - [ ] Subsystem G: Keyboard Shortcuts Engine (`modules/SHORTCUT_KEYS_SYSTEM.md`)
  - [ ] Subsystem H: Three.js 3D Model Architecture, Parts Inspection & Anatomy Engine (`design-system/THREEJS_3D_MODEL_ARCHITECTURE_AND_INSPECTION_SYSTEM.md`)
  - [ ] Subsystem I: 24/7 Autonomous AI Lead Responder, Auto-Guide & Booking/Order Engine (`modules/AUTONOMOUS_AI_LEAD_RESPONDER_AND_BOOKING_SYSTEM.md`)
  - [ ] Verification Gate: Each selected capability has clear ownership, failure behavior, and appropriate interfaces

- [ ] **Phase 5: Security Review and Risk Controls**
  - [ ] Review relevant actors, trust boundaries, sensitive data, input validation, and exposed operations
  - [ ] Enforce server-side authentication, authorization, and tenant isolation only where those capabilities exist
  - [ ] Implement the selected framework's server-side route protection and session invalidation when auth/protected routes are in scope.
  - [ ] Add specialized controls only when required by the product's threat model and supported architecture
  - [ ] Verification Gate: Record risk-relevant findings and evidence; no test or checklist guarantees zero vulnerabilities

- [ ] **Phase 6: Risk-Matched Verification and Review**
  - [ ] Select relevant verification tiers from `rules/TESTING_AND_VERIFICATION.md`; mark others NOT APPLICABLE with a reason.
  - [ ] Verify configured project-native build/typecheck commands when relevant to the change.
  - [ ] For relevant input or API changes, check validation, failure behavior, duplicate requests, and access control.
  - [ ] Verify state/data access follows the project's established architecture.
  - [ ] For UI changes, review user-facing errors, keyboard/accessibility behavior, motion, and supported viewports.
  - [ ] Review the diff for security, scope, regressions, and maintainability.
  - [ ] Execute configured, relevant tests/build/typecheck/lint/browser checks and complete the acceptance evidence ledger.
  - [ ] Verification Gate: Record evidence, NOT RUN checks, and unverified surfaces without claiming unrun checks passed
```

