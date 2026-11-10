# Repository Navigation & Functional File Map (FILE-MAP.md)

> **STATUS: NAVIGATION INVENTORY — VERIFICATION IS EVIDENCE-SCOPED**  
> This file acts as the verified navigation map for `WebsiteBuilderDocumentation` (Main-Docs). It traces all entry points, architectural rules, visual systems, and production modular subsystems to enable rapid navigation without redundant repository-wide scans.

---

## 📊 Repository Profile

- **Repository Type**: Enterprise Web Development Documentation & Autonomous AI Engineering Framework (Main-Docs)
- **Primary Languages / Formats**: Markdown (`.md`), TypeScript (`.ts`/`.tsx`), Mermaid (`mermaid`), KaTeX Math
- **Application Target**: Cross-stack web projects. Next.js, FastAPI, Node.js, MongoDB, Redis and Tailwind appear as example profiles, not required dependencies.
- **Core Purpose**: Enables AI agents and human developers to plan, architect, scaffold, and verify production-grade web applications in a single run with zero regressions and zero bloat.

---

## 🧭 Functional Subsystem Maps

### 1. Agent Directives & Autonomous Project Orchestration
- **Functionality**: Defines the architecture-aware execution workflow, behavioral guardrails, discovery interview engine, and standardized blueprint generators for all AI coding agents.
- **Confidence**: Verified
- **Entry Point**: `MAIN_AGENT_DIRECTIVE.md` & `rules/CORE_DIRECTIVE.md`
- **Primary Files**:
  - `MAIN_AGENT_DIRECTIVE.md`: Master agent operating directive, Rule Zero, 5-phase protocol, behavioral guardrails.
  - `rules/CORE_DIRECTIVE.md`: Tier 0 rapid manifest and 10 ironclad architectural laws (< 200 lines).
  - `rules/MANDATORY_EXECUTION_CHECKLIST.md`: 10-step mandatory task execution checklist, scoped test requirements, and anti-premature completion gate.
  - `SKILL_MANIFEST.json`: Progressive loading index mapping topics to targeted documentation files.
  - `scripts/resolve-paths.js`: Cross-platform dynamic path and environment resolver (Claude Code, Gemini, Cursor, CI).
  - `scripts/website-builder.js`: Unified cross-platform CLI runner for audit, scaffold, docs, test, and compile.
  - `scripts/load-docs.js`: On-demand targeted documentation loader to eliminate 1.8MB context blowout.
  - `scripts/test-framework.js`: Automated framework testing suite with live pass/fail totals are reported by CI.
  - `PLAN_BUILDER.md`: Project blueprint generator for `PLAN.md`, `ARCHITECTURE.md`, `RULES.md`, `SPRINTS.md`, and `FILE-MAP.md`.
  - `DISCOVERY_QUESTIONNAIRE.md`: focused conditional onboarding questionnaire covering stack, RBAC, features, and timeouts.
- **Supporting Files**:
  - `README.md`: High-level repository orientation and philosophy.
- **Flow**:
  `New Task ➔ MAIN_AGENT_DIRECTIVE.md ➔ DISCOVERY_QUESTIONNAIRE.md ➔ PLAN_BUILDER.md ➔ /.project/ Blueprints ➔ Phase Execution`
- **Dependencies**: None (Root orchestration layer).
- **Used By**: All AI agents and human engineers initializing or extending projects.

---

### 2. Engineering, Safety & Architecture Rules
- **Functionality**: Non-visual platform standards governing database connections, RBAC security, phased delivery, testing lifecycles, payment safeguards, and zero-regression development.
- **Confidence**: Verified
- **Entry Point**: `rules/SAFE_DEVELOPMENT_AND_FILE_MAP_RULES.md` & `rules/EXPERT_ENGINEERING_AND_PHASED_PLANNING_SYSTEM.md`
- **Primary Files**:
  - `rules/SAFE_DEVELOPMENT_AND_FILE_MAP_RULES.md`: 10 safety laws, zero-regression protocol, anti-bloat guard, and `FILE-MAP.md` standard.
  - `rules/EXPERT_ENGINEERING_AND_PHASED_PLANNING_SYSTEM.md`: Principal engineer mindset, 6-phase non-breaking build law, 4-question line foresight matrix.
  - `rules/MODELS_AND_CONTEXTS_ARCHITECTURE.md`: Optional models and state-layer patterns.
  - `rules/TESTING_AND_VERIFICATION.md`: Project-aware verification guidance (Static, Adversarial Chaos, DB Mutation, Context, Dead Code, Copywriting, Visual).
  - `rules/BACKEND_CONNECTION_RULES.md`: Server-to-server contracts, DB connection caching, and API standards.
  - `rules/RBAC_SECURITY_RULES.md`: Role definitions (Developer, Owner, Admin, Staff, Customer), security matrices, permission guards.
  - `modules/ENGINEERING_EXCELLENCE_PLAYBOOK.md`: Routes security, UX/design, architecture, clean implementation, measured optimization, planning, skills, and review to the relevant local guides and reviewed sources.
  - `modules/SEARCH_AND_SEO_SYSTEM.md`: Conditional public SEO, accessible autocomplete, optional Boolean query parsing, search security and measured database/search-service scaling.
  - `rules/PAYMENT_SAFEGUARD_RULE.md`: Developer monthly hosting & maintenance payment banner and grace period rules.
- **Flow**:
  `Sprint Tasks ➔ SAFE_DEVELOPMENT_AND_FILE_MAP_RULES ➔ Targeted Code ➔ TESTING_AND_VERIFICATION ➔ FILE-MAP Sync`
- **Dependencies**: Root directive files.
- **Used By**: Every implementation sprint across frontend and backend.

---

### 3. Design System & Visual Engineering
- **Functionality**: Comprehensive visual design tokens, typography, modern CSS math, glassmorphism, 3D Apple macOS Genie origin-morph animations, Three.js 3D inspection studio, and website sections.
- **Confidence**: Verified
- **Entry Point**: `design-system/README.md`
- **Primary Files**:
  - `design-system/DESIGN_ARCHITECTURE.md`: Master design tokens, typography, layout architecture, dark mode palette.
  - `design-system/FRONTEND_DESIGN_RULES.md`: Core UI laws (floating label inputs, resizable sidebar, zero-bar dialogs).
  - `design-system/APPLE_GENIE_ORIGIN_MORPH_SYSTEM.md`: Apple macOS 3D Genie Origin-Morph unrolling animation & zero-bar draggable dialogs.
  - `design-system/APPLE_GENIE_TRASH_BIN_DELETION_SYSTEM.md`: Screen-level Genie Trash Bin, portal coordinate elevation, 3D vacuum siphon drop & layout glide-up.
  - `design-system/RESPONSIVE_MOBILE_TABS_SYSTEM.md`: Apple-inspired responsive mobile tab overflow system, dynamic container measurement, `[More ▼]` dropdown, with full copy-paste hook and component implementations.
  - `design-system/300_VIRAL_ANIMATIONS_AND_HOVER_EFFECTS_CATALOGUE.md`: Master catalog of 300 viral social media animations, hover mechanics, and Usman Shams (@iusmanshams) micro-interactions across 8 categories.
  - `design-system/BUTTON_IN_FLIGHT_TASK_ANIMATIONS_SPECIFICATION.md`: Task-specific in-flight micro-animations suite (delete bin loop, truck road, RF tower, cargo airplane takeoff, scooter courier rider) with universal `AnimatedTaskButton` component.
  - `design-system/LIQUID_GOOEY_NAVIGATION_TABS_SYSTEM.md`: Viscous fluid navigation tabs with SVG color-matrix goo filter, 3-tier text protection, and complete `LiquidTabs` component.
  - `design-system/3D_INTERACTIVE_CAROUSEL_SYSTEM.md`: 3D cylindrical card carousel with touch momentum, spring snapping, specular gloss lighting, and complete `CardCarousel3D` component.
  - `design-system/THREEJS_3D_MODEL_ARCHITECTURE_AND_INSPECTION_SYSTEM.md`: Three.js model viewer, GLTF loader, parts audit studio.
  - `design-system/01_CSS_PROPERTIES_REFERENCE.md` through `07_WEBSITE_DESIGN_PATTERNS.md`: Modern CSS clamp math, visual effects, components, cards, animations, sections, and patterns.
  - `design-system/09_IMPLEMENTATION_RECIPES.md` & `10_SEARCHABLE_INDEX.md`: Production React/Tailwind recipes and searchable index.
- **Supporting Files**:
  - `design-system/MASTER_HOVER_ANIMATION_SYSTEM.md`: Micro-interactions and magnetic hovers.
  - `design-system/PREMIUM_BUTTON_ANIMATION_SYSTEM.md`: High-end button animations and shimmer states.
  - `design-system/ROW_CARD_DELETE_DUSTBIN_ANIMATION.md`: Interactive marquee trashcan deletion mechanics.
  - `design-system/TASK_ANIMATED_BUTTONS_SYSTEM.md`: Task-state animated buttons.
  - `design-system/assets/MISSING_REFERENCE_ASSETS.md`: Recovery ledger for local visual reference images.
- **Flow**:
  `Design Requirement ➔ DESIGN_ARCHITECTURE.md ➔ UI Components / Genie Dialogs / Sections ➔ React Component Tree`
- **Dependencies**: Optional design/animation dependencies; selected per project and feature.
- **Used By**: All UI/UX pages, modals, dashboards, and storefronts.

---

### 4. Financial & High-Scale Resilience Engines
- **Functionality**: Distributed idempotency, in-flight mutex locking, Inquire-Before-Charge timeout recovery, BullMQ worker crash failover, hyper-scale patterns, and optional polymorphic multi-storage architecture.
- **Confidence**: Verified
- **Entry Point**: `modules/PAYMENT_IDEMPOTENCY_AND_RECONCILIATION_ENGINE.md`, `modules/BACKEND_SCALING_AND_RESILIENCE_ARCHITECTURE.md` & `modules/MULTI_STORAGE_POLYMORPHIC_MEDIA_ENGINE.md`
- **Primary Files**:
  - `modules/PAYMENT_IDEMPOTENCY_AND_RECONCILIATION_ENGINE.md`: Order-bound idempotency keys, Redis mutex lock, Inquire-Before-Charge (IBC) protocol, dual reconciliation (webhooks + BullMQ poller), JazzCash/Stripe adapters, `useResilientPayment` Hook.
  - `modules/MULTI_STORAGE_POLYMORPHIC_MEDIA_ENGINE.md`: Example `MediaAsset` schema, polymorphic `<UnifiedMedia />` resolver, Direct-to-Storage presigned uploads (bypassing Vercel 4.5MB limits), 2MB chunked GridFS streaming, and edge caching (`/api/media/[id]`).
  - `modules/LOW_BANDWIDTH_AND_EXTREME_PERFORMANCE_ENGINE.md`: Optional slow-network techniques including responsive media, server streaming, data selection, scoped caching, and measured budgets.
  - `modules/BACKEND_SCALING_AND_RESILIENCE_ARCHITECTURE.md`: 3-tier capacity planning, BullMQ 30s heartbeat failover, L1/L2 Redis cache, payment circuit breakers.
  - `modules/ADVANCED_SYSTEM_DESIGNS_AND_HIGH_SCALE_PATTERNS.md`: 20 production high-scale blueprints (20M Likes buffer, feeds, reminders, Uber H3 rides).
- **Flow**:
  `Customer "Pay" ➔ Redis Mutex Lock ➔ Pre-Persist PaymentIntent ➔ Bank Call ➔ [Timeout Catch] ➔ Inquire-Before-Charge ➔ Settlement`
- **Dependencies**: Redis, BullMQ, MongoDB GridFS, Supabase, Vercel Blob, Firebase, S3/R2, Gateway APIs.
- **Used By**: Checkout flows, billing systems, media uploaders, CMS, and background workers.

---

### 5. Core Business Modules & Workflows
- **Functionality**: Production-ready enterprise specifications for orders, CMS, auth, real-time chat, leads, blogs, settings, optimistic rapid-click batching, and automated codebase retrofit.
- **Confidence**: Verified
- **Primary Files**:
  - `scripts/audit-engine.js`: Architecture-aware evidence runner; executes configured test/build/typecheck/lint scripts and reports missing checks as NOT CONFIGURED. No universal score gate.
  - `modules/EXISTING_PROJECT_RETROFIT_ENGINE.md`: 6-stage end-to-end modernization protocol for existing websites.
  - `modules/OPTIMISTIC_RAPID_CLICK_BATCHING_ENGINE.md`: Optional optimistic updates and request coalescing for suitable high-frequency interactions; cancellation and timing are workload-dependent.
  - `modules/ORDER_SLIDE_WORKFLOW.md`: Master order table + 1-by-1 slide carousel review workflow.
  - `modules/DATA_TABLE_AND_CARDS_SYSTEM.md`: Marquee box drag selection, tri-state sorting, smart pagination.
  - `modules/CMS_ENGINE.md`: WYSIWYG/Monaco CMS, variable registry, dynamic PDF canvas, email builder.
  - `modules/SEARCH_AND_SEO_SYSTEM.md`: Separates public SEO from internal search; defines when autocomplete, Boolean syntax, indexing, and a dedicated search service apply.
  - `modules/ENGINEERING_EXCELLENCE_PLAYBOOK.md`: Cross-disciplinary project workflow, installed/local/external skill map, source review criteria, and evidence-based security, UX, architecture, performance, planning, and code review.
  - `modules/AUTH_AND_FACELOCK.md`: Biometric face embeddings (128-d vectors), multi-account auth, strict zero-demo security policy & inter-auth navigation ergonomics.
  - `modules/SETTINGS_AND_FEATURE_FLAGS_SYSTEM.md`: Dual-tier settings (Normal & System), live test buttons, zero-leak flags.
  - `modules/ROUTE_PROXY_AND_PROTECTION_SYSTEM.md`: Edge middleware, interception toasts, session cache invalidation.
  - `modules/CHAT_AND_COMMUNICATION_SYSTEM.md` & `CHAT_LIGHTWEIGHT_CONCURRENCY_AND_COMPRESSION.md`: Omni-chat & socket compression.
  - `modules/AI_ASSISTANT_AND_COPILOT_SYSTEM.md` & `AUTONOMOUS_AI_LEAD_RESPONDER_AND_BOOKING_SYSTEM.md`: Autonomous AI lead conversion.
  - `modules/ENQUIRIES_AND_LEADS_SYSTEM.md`: Public enquiry capture and dashboard lead management.
  - `modules/NEWSLETTER_AND_BLOGS_SYSTEM.md`: Blog engine, newsletter canvas studio, and public CMS feed.
  - `modules/INFINITE_COMMENTS_AND_REPLIES_SYSTEM.md`: Nested recursive comments & reactions.
  - `modules/LMS_LIVE_STREAMING_AND_INTERACTIVE_CLASSES.md`: Live streaming & classroom management.
  - `modules/MOBILE_NAVIGATION_AND_LAYOUT.md`: Public bottom navigation bar & floating menu pill.
  - `modules/MULTI_TENANT_SYSTEM.md`: Multi-company tenant isolation & custom domains.
  - `modules/RBAC_SYSTEM.md`: Complete 5-role permission matrices.
  - `modules/SHORTCUT_KEYS_SYSTEM.md`: Global keyboard shortcuts & command palette.
  - `modules/AUTOMATIONS_AND_NOTIFICATIONS.md`: SMTP email & WhatsApp Business alerts.
  - `modules/NOT_FOUND_PAGE.md`: Playable HTML5 Canvas arcade 404 mini-game page.
- **Flow**: Consumed directly into client project `.project/PLAN.md` during onboarding.

---

## 📑 File-to-Function Index

### Root Orchestration
| File Path | Type | Main Responsibility | Important For | Confidence |
| :--- | :--- | :--- | :--- | :--- |
| `SKILL.md` | Master Skill | Cross-platform skill entry point and orchestrator | Skill Invocation | Verified |
| `README.md` | Doc Entry | Framework overview, golden rule, directory tree | Orientation | Verified |
| `MAIN_AGENT_DIRECTIVE.md` | Directive | Master agent rules, 5-phase protocol, behavioral guardrails | Autonomous Execution | Verified |
| `PLAN_BUILDER.md` | Generator | Blueprint specification for `.project/` and `FILE-MAP.md` | Project Onboarding | Verified |
| `DISCOVERY_QUESTIONNAIRE.md` | Interview | Focused, conditional discovery questionnaire | Requirements Capture | Verified |
| `MASTER_SUMMONING_PROMPT.md` | Master Prompt | High-impact executive prompt template and action matrix | Fast Invocation & Pilot | Verified |
| `FILE-MAP.md` | Living Map | Verified repository navigation and functional index | Codebase Navigation | Verified |
| `BRAIN.md` | Master Brain | Compiled high-density synthesis of all 49 framework specifications | Instant Context Ingestion | Verified |
| `scripts/audit-engine.js` | Audit CLI | Standalone 9-suite compliance & testing validator, 0-100% scoring | Quality Gate & Testing | Verified |
| `scripts/scaffold-engine.js` | Scaffolder CLI | Guarded React/Tailwind helper scaffold; dry-run by default | Fast Foundation Scaffolding | Verified |
| `scripts/compile-brain.js` | Compiler | Automated build script compiling all specs into unified BRAIN.md | Knowledge Compilation | Verified |

### Rules & Engineering Standards (`rules/`)
| File Path | Type | Main Responsibility | Important For | Confidence |
| :--- | :--- | :--- | :--- | :--- |
| `rules/SAFE_DEVELOPMENT_AND_FILE_MAP_RULES.md` | Safety Rule | 10 laws, zero-regression, anti-bloat, FILE-MAP sync | Non-Breaking Dev | Verified |
| `rules/EXPERT_ENGINEERING_AND_PHASED_PLANNING_SYSTEM.md` | Engineering | Principal engineer mindset, 4-question line foresight | Phased Architecture | Verified |
| `rules/MODELS_AND_CONTEXTS_ARCHITECTURE.md` | Arch Rule | Optional models and state/data-layer patterns | State & Data Layer | Verified |
| `rules/TESTING_AND_VERIFICATION.md` | Quality | Optional 7-tier verification reference | Quality Assurance | Verified |
| `rules/BACKEND_CONNECTION_RULES.md` | Backend Rule | DB connection caching, API envelopes, server-to-server calls | Backend Integration | Verified |
| `rules/RBAC_SECURITY_RULES.md` | Security Rule | 5-tier role hierarchy, permission enforcement | Security & Auth | Verified |
| `rules/PAYMENT_SAFEGUARD_RULE.md` | Billing Rule | Developer hosting safeguard banner and 8th-day grace date | Platform Billing | Verified |

### Design System (`design-system/`)
| File Path | Type | Main Responsibility | Important For | Confidence |
| :--- | :--- | :--- | :--- | :--- |
| `design-system/README.md` | Index | Design system overview and reference index | UI Entry Point | Verified |
| `design-system/DESIGN_ARCHITECTURE.md` | Tokens | Typography, color palette, viewport layout rules | Visual Foundations | Verified |
| `design-system/FRONTEND_DESIGN_RULES.md` | UI Rules | Floating inputs, resizable dvh sidebar, theme rules | Core UI Mechanics | Verified |
| `design-system/APPLE_GENIE_ORIGIN_MORPH_SYSTEM.md` | Animation | 3D Genie Origin-Morph unroll & zero-bar draggable dialogs | Modal Windows | Verified |
| `design-system/APPLE_GENIE_TRASH_BIN_DELETION_SYSTEM.md` | Animation | Screen-level Genie Trash Bin, portal elevation, 3D vacuum drop | Deletion Physics | Verified |
| `design-system/BUTTON_IN_FLIGHT_TASK_ANIMATIONS_SPECIFICATION.md` | Animation | In-flight button task micro-animations (Delete bin loop, order truck, live sync tower) | Button In-Flight Physics | Verified |
| `design-system/THREEJS_3D_MODEL_ARCHITECTURE_AND_INSPECTION_SYSTEM.md` | 3D Graphics | Three.js GLTF model viewer and inspection studio | 3D Interactive UI | Verified |
| `design-system/01_CSS_PROPERTIES_REFERENCE.md` | Reference | Modern CSS properties, clamp math, layout reference | Styling | Verified |
| `design-system/02_VISUAL_EFFECTS_CATALOGUE.md` | Effects | Glass, neumorphism, aurora, spotlight effects | Visual Polish | Verified |
| `design-system/03_UI_COMPONENTS_LIBRARY.md` | Components | Floating inputs, buttons, navigation, overlays | Atomic UI | Verified |
| `design-system/04_CARDS_AND_CARD_STACKS_LIBRARY.md` | Components | Card patterns, swipe physics, stacked decks | Content Display | Verified |
| `design-system/05_ANIMATIONS_CATALOGUE.md` | Animation | Keyframes, transitions, GSAP ScrollTimeline | Motion Graphics | Verified |
| `design-system/06_WEBSITE_SECTIONS_LIBRARY.md` | Sections | Heroes, Bento grids, timelines, footers | Page Layouts | Verified |
| `design-system/07_WEBSITE_DESIGN_PATTERNS.md` | Patterns | Complete SaaS, AI, Agency, E-Commerce designs | Full Site Design | Verified |
| `design-system/08_SOURCES_AND_REFERENCES.md` | Reference | Design sources, typography pairings, palettes | Design Inspiration | Verified |
| `design-system/09_IMPLEMENTATION_RECIPES.md` | Code Recipes | Copy-paste production React + Tailwind recipes | Fast Prototyping | Verified |
| `design-system/10_SEARCHABLE_INDEX.md` | Index | Searchable taxonomy index for all design tokens | Fast Lookup | Verified |
| `design-system/MASTER_HOVER_ANIMATION_SYSTEM.md` | Micro-UI | Master hover animations and tactile physics | Interaction Design | Verified |
| `design-system/PREMIUM_BUTTON_ANIMATION_SYSTEM.md` | Micro-UI | High-end button animations and loaders | Action Feedback | Verified |
| `design-system/ROW_CARD_DELETE_DUSTBIN_ANIMATION.md` | Animation | Interactive trashcan animation for deletions | Destructive Actions | Verified |
| `design-system/TASK_ANIMATED_BUTTONS_SYSTEM.md` | Animation | Task-state animated buttons | Status Progression | Verified |
| `design-system/assets/MISSING_REFERENCE_ASSETS.md` | Asset Ledger | Recovery ledger for missing local visual assets | Asset Tracking | Verified |

### Modules (`modules/`)
| File Path | Type | Main Responsibility | Important For | Confidence |
| :--- | :--- | :--- | :--- | :--- |
| `modules/EXISTING_PROJECT_RETROFIT_ENGINE.md` | Module | 6-stage end-to-end modernization protocol for existing websites | Codebase Retrofit | Verified |
| `modules/OPTIMISTIC_RAPID_CLICK_BATCHING_ENGINE.md` | Module | Optional optimistic updates and coalescing for suitable high-frequency interactions | High-Frequency UI | Verified |
| `modules/LOW_BANDWIDTH_AND_EXTREME_PERFORMANCE_ENGINE.md` | Module | Optional, workload-measured low-bandwidth and performance techniques | Performance | Verified |
| `modules/MULTI_STORAGE_POLYMORPHIC_MEDIA_ENGINE.md` | Module | Polymorphic MediaAsset, Vercel 4.5MB bypass, 2MB chunked GridFS, edge caching | Media Storage | Verified |
| `modules/PAYMENT_IDEMPOTENCY_AND_RECONCILIATION_ENGINE.md` | Module | Idempotency keys, Redis mutex lock, Inquire-Before-Charge, cron reconciliation | Payment Processing | Verified |
| `modules/BACKEND_SCALING_AND_RESILIENCE_ARCHITECTURE.md` | Module | 3-tier scaling matrix, BullMQ failover, L1/L2 Redis cache | High Scale Backend | Verified |
| `modules/ADVANCED_SYSTEM_DESIGNS_AND_HIGH_SCALE_PATTERNS.md` | Module | 20 hyper-scale system blueprints (20M likes, reminders) | Architecture Design | Verified |
| `modules/ORDER_SLIDE_WORKFLOW.md` | Module | Master order table + 1-by-1 slide carousel review | Order Processing | Verified |
| `modules/DATA_TABLE_AND_CARDS_SYSTEM.md` | Module | Marquee drag selection, smart pagination, column sorting | Data Exploration | Verified |
| `modules/CMS_ENGINE.md` | Module | WYSIWYG/Monaco CMS, dynamic PDF canvas, email builder | Content Management | Verified |
| `modules/SEARCH_AND_SEO_SYSTEM.md` | Module | Public SEO boundaries, accessible autocomplete, optional safe Boolean search, and workload-based indexing | Search & Discoverability | Verified |
| `modules/ENGINEERING_EXCELLENCE_PLAYBOOK.md` | Module | End-to-end engineering method and skill/source routing across security, UX, architecture, code quality, performance, planning, and review | Cross-Cutting Engineering | Verified |
| `modules/AUTH_AND_FACELOCK.md` | Module | Biometric face embeddings, zero-demo policy, inter-auth nav ergonomics | Identity & Security | Verified |
| `modules/SETTINGS_AND_FEATURE_FLAGS_SYSTEM.md` | Module | Dual-tier settings, live test buttons, zero-leak flags | Platform Settings | Verified |
| `modules/ROUTE_PROXY_AND_PROTECTION_SYSTEM.md` | Module | Edge middleware, interception toasts, session cache invalidation | Route Security | Verified |
| `modules/CHAT_AND_COMMUNICATION_SYSTEM.md` | Module | Omni-chat portal, live threads, agent inbox | Customer Support | Verified |
| `modules/CHAT_LIGHTWEIGHT_CONCURRENCY_AND_COMPRESSION.md` | Module | WebSocket binary compression, concurrency control | Real-Time Chat | Verified |
| `modules/AI_ASSISTANT_AND_COPILOT_SYSTEM.md` | Module | Multimodal AI copilot, table extraction, CMS generator | AI Capabilities | Verified |
| `modules/AUTONOMOUS_AI_LEAD_RESPONDER_AND_BOOKING_SYSTEM.md` | Module | AI lead responder, slot booking, calendar sync | Lead Generation | Verified |
| `modules/ENQUIRIES_AND_LEADS_SYSTEM.md` | Module | Public contact forms & dashboard enquiry inbox | Inbound Leads | Verified |
| `modules/NEWSLETTER_AND_BLOGS_SYSTEM.md` | Module | Blog engine, newsletter canvas studio, public feeds | Content Marketing | Verified |
| `modules/INFINITE_COMMENTS_AND_REPLIES_SYSTEM.md` | Module | Recursive nested comments, reactions, upvotes | Community / Social | Verified |
| `modules/LMS_LIVE_STREAMING_AND_INTERACTIVE_CLASSES.md` | Module | Live video streaming, interactive classrooms | EdTech / Courses | Verified |
| `modules/MOBILE_NAVIGATION_AND_LAYOUT.md` | Module | Public bottom bar & dashboard floating menu pill | Mobile Ergonomics | Verified |
| `modules/MULTI_TENANT_SYSTEM.md` | Module | Subdomains, custom domains, tenant DB isolation | SaaS Multi-Tenancy | Verified |
| `modules/RBAC_SYSTEM.md` | Module | 5-role permission matrices and guard components | Access Control | Verified |
| `modules/SHORTCUT_KEYS_SYSTEM.md` | Module | Keyboard shortcut manager and command palette | Productivity | Verified |
| `modules/AUTOMATIONS_AND_NOTIFICATIONS.md` | Module | SMTP email & WhatsApp Business automation | Notifications | Verified |
| `modules/NOT_FOUND_PAGE.md` | Module | Standalone 404 page with playable HTML5 canvas arcade | Error Handling | Verified |

---

## 🔄 Critical Execution Flows

> These flows are examples for larger SaaS-style features. They do not prescribe a payment system, multitenancy, caching, specific provider, fixed latency, or asset budget for every project. Numeric outcomes are illustrative; consult the linked module and measure against the consuming project's requirements.

### Flow 1: Safe Feature Addition Flow (Zero-Regression & Anti-Bloat)
1. `rules/SAFE_DEVELOPMENT_AND_FILE_MAP_RULES.md` (Read pre-flight rules)
2. `FILE-MAP.md` (Trace existing entry points, models, and contexts)
3. `rules/MODELS_AND_CONTEXTS_ARCHITECTURE.md` (Extend models/context additively; reuse utilities)
4. `rules/TESTING_AND_VERIFICATION.md` (Select verification checks for the changed behavior and risk)
5. `FILE-MAP.md` (Synchronize and record updated verified state)

### Flow 2: Project Onboarding & Scaffolding Flow
1. `MAIN_AGENT_DIRECTIVE.md` (Agent activates Rule Zero)
2. `DISCOVERY_QUESTIONNAIRE.md` (Asks focused questions only when material information is missing)
3. `PLAN_BUILDER.md` (Generates `.project/PLAN.md`, `ARCHITECTURE.md`, `RULES.md`, `SPRINTS.md`, `FILE-MAP.md`)
4. User Approves Plan
5. `rules/EXPERT_ENGINEERING_AND_PHASED_PLANNING_SYSTEM.md` (Executes phased build)

### Flow 3: Split-Brain Timeout & Resilient Payment Flow
1. `hooks/useResilientPayment.ts` (Customer triggers checkout)
2. `lib/payments/paymentLock.ts` (Acquires Redis Distributed Mutex Lock: `lock:payment:<orderId>`)
3. `app/api/payments/process/route.ts` (Pre-persists `PaymentIntent` with `Idempotency-Key`)
4. `lib/payments/adapters/` (Calls Bank Gateway; handles 504 Timeout)
5. `components/checkout/PaymentVerificationModal.tsx` (Displays amber `PENDING_VERIFICATION` modal; auto-polls)
6. `workers/reconciliationWorker.ts` (BullMQ poller executes Inquire-Before-Charge to auto-settle orphaned debits)

### Flow 4: Multi-Storage Presigned Upload & Polymorphic Resolution Flow
1. `hooks/useMultiStorageUpload.ts` (Determines upload method based on provider & file size)
2. `app/api/media/upload/presign/route.ts` (Generates client upload token in < 50ms, bypassing Vercel 4.5MB cap)
3. Direct Cloud Upload OR `app/api/media/upload/chunk/route.ts` (Streams 2MB slices directly to MongoDB GridFS)
4. `models/MediaAsset.ts` (Records exact provider, publicId, download token, dimensions, and mimeType)
5. `components/media/UnifiedMedia.tsx` & `lib/storage/resolveMediaUrl.ts` (Transparently renders local, cloud, or GridFS assets with 1-year edge cache `/api/media/[id]`)

### Flow 5: Low-Bandwidth Adaptive Streaming & Degradation Flow
1. `hooks/useNetworkQuality.ts` (Detects `navigator.connection` 2G/3G/Save-Data or manual Data Saver toggle)
2. `app/layout.tsx` (RSC streams HTML shell + sub-22KB subsetted fonts in < 50ms)
3. `components/media/AdaptiveImage.tsx` (Renders 20-char BlurHash placeholder instantly; requests 60% smaller WebP payload)
4. `lib/cache/offlineSwrStorage.ts` (Loads cached catalog from IndexedDB in 0ms on repeat visits)
5. Auto-Degradation Guard (Replaces 3D WebGL canvases and video loops with lightweight 25KB static WebP posters)

### Flow 6: Optimistic Rapid-Click Batching & Network Settlement Flow
1. `components/tables/DataTablePagination.tsx` OR `components/cart/CartQuantityStepper.tsx` (User rapidly taps Next or + 4 times)
2. `hooks/useRapidClickBatcher.ts` (Optimistically updates local UI state in 0ms with badge pulse; resets 300ms settling timer on each click)
3. Settling Window Expiration (User stops clicking; 300ms quiet window completes)
4. `AbortController` (Aborts any previous in-flight HTTP requests)
5. API Dispatch (Dispatches single settled network query for final state e.g. Page 4 or Qty 5)

---

## 🎯 Verification & Confidence Audit
- **Total Mapped Files**: 92 files (102 Git tree entries including directories) at the latest verified inventory
- **Content inspection**: Key entry points, execution rules, selected modules and design references inspected; not every file's full contents were manually reviewed.
- **Remaining verification**: Target-application runtime, visual, browser and production checks must be performed in each consuming project.
- **Repository inventory**: 92 tracked files across 10 directories at the latest inventory.
- **Engine source files changed**: CLI, audit, compiler and validation scripts were updated and are covered by CI checks.
- **Application Behavior Altered**: No



## Verified Repository Inventory (overhaul branch baseline)
- Git tree contained 102 entries: 92 files and 10 directories at the time this map was refreshed.
- Runtime scripts are under `scripts/`; there is no `lib/resolve-paths.js` or `bin/website-builder.js`.
- `package.json` is required for the documented npm command workflow and is restored on the overhaul branch.
- Treat this map as a navigation aid, not proof that every implementation is current. Follow the consuming project's verification instructions; do not claim checks were run without fresh evidence.


## New Execution and Quality Engines
- `EXECUTION_CONTRACT.md`: Highest-precedence architecture-aware task lifecycle and evidence rules.
- `engines/PROJECT_INTELLIGENCE.md`: Repository reconnaissance, architecture mapping and dependency tracing.
- `engines/INTENT_AND_SCOPE.md`: Outcome definition, scope classification and phased plan format.
- `engines/INDEPENDENT_REVIEWER.md`: Separate review role, severity model and evidence-based acceptance.
- `quality/ANIMATION_QA.md`: Multi-stage motion specification and browser QA checklist.
- `quality/ACCEPTANCE_CRITERIA.md`: Requirement/evidence ledger and completion gate.


### Current Overhaul Additions
- `engines/`: project intelligence, intent/scope planning and independent review.
- `quality/`: animation QA and acceptance/evidence ledger.
- `tests/`: regression tests for the audit engine and execution contract.
- `.github/workflows/quality.yml`: CI validation, framework tests, audit and CLI smoke checks.
- `package.json`: restored local CLI/test scripts (no third-party runtime dependencies).

- `BRAIN.md`: Current authoritative execution addendum is placed first; the previous compiled knowledge body is preserved below it. The compiler now includes the new execution and quality engines and exits non-zero if any source file is missing.

- `tests/scaffold-safety.test.js`: verifies dry-run, explicit apply, forced-overwrite backup and unsupported-project safety.
