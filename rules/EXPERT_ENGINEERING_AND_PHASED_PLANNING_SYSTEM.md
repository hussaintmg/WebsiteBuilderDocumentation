# 🧠 Master Specification: Principal Engineer Mental Model, Non-Breaking Phased Planning & Code Review Architecture

**File:** `rules/EXPERT_ENGINEERING_AND_PHASED_PLANNING_SYSTEM.md`  
**Classification:** Core Governance & Architecture Manifesto — Engineering Excellence & Non-Breaking Delivery  
**Related Documents:**
- [`MAIN_AGENT_DIRECTIVE.md`](../MAIN_AGENT_DIRECTIVE.md) (Master Autonomous Execution Directive)
- [`PLAN_BUILDER.md`](../PLAN_BUILDER.md) (Project Scaffolding & Sprint Planning Specification)
- [`rules/TESTING_AND_VERIFICATION.md`](./TESTING_AND_VERIFICATION.md) (Risk-matched verification examples)
- [`rules/MODELS_AND_CONTEXTS_ARCHITECTURE.md`](../rules/MODELS_AND_CONTEXTS_ARCHITECTURE.md) (Root Models & Contexts Single Source of Truth)
- [`rules/RBAC_SECURITY_RULES.md`](./RBAC_SECURITY_RULES.md) (Sovereign Role-Based Access Control)

> **Applicability:** This is a planning and review reference, not a required architecture. The six phases and the subsystem recipes below are candidate prompts. Select, combine, reorder, or omit them from the user's outcomes and the repository's real stack. Authentication, MongoDB, React Context, biometrics, multi-tenancy, CMS, payments, animations, and named navigation patterns apply only when the product requires them. Assess security on every task, but choose controls from actual trust boundaries. Follow the [Engineering Excellence Playbook](../modules/ENGINEERING_EXCELLENCE_PLAYBOOK.md) and [Execution Contract](../EXECUTION_CONTRACT.md) when a legacy example conflicts.

---

## 📑 Table of Contents
1. [The Principal Engineer Mindset & Cognitive Decision Framework](#1-the-principal-engineer-mindset--cognitive-decision-framework)
2. [Line-by-Line Foresight & Future-Proofing Architecture](#2-line-by-line-foresight--future-proofing-architecture)
3. [Incremental Change Principle](#3-incremental-change-principle)
4. [The Six-Phase Example Development Sequence](#4-the-six-phase-example-development-sequence)
5. [Expert Problem-Solving Methodology (Root Cause vs Symptom)](#5-expert-problem-solving-methodology)
6. [A Risk-Matched Code Review Checklist](#6-a-risk-matched-code-review-checklist)
7. [Summary of Exported Rules, Invariants & Anti-Patterns](#7-summary-of-exported-rules-invariants--anti-patterns)

---

## 1. The Principal Engineer Mindset & Cognitive Decision Framework

Building an enterprise-scale software application is not merely about making features "work." A novice asks: *"Does this code run right now?"* A **Principal Engineer / Senior Architect** asks:
1. *"What happens to this code when 10,000 users hit it simultaneously?"*
2. *"What happens when the database connection drops for 3 seconds?"*
3. *"Will another developer understand this in 18 months, or will it cause an unexpected outage?"*
4. *"Can this feature be completely replaced or deleted in 10 minutes without breaking any other subsystem?"*

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                        THE PRINCIPAL ENGINEER COGNITIVE FRAMEWORK                      │
├───────────────────────────────────────┬────────────────────────────────────────────────┤
│ NOVICE / QUICK-FIX MINDSET            │ PRINCIPAL / ARCHITECT MINDSET                  │
├───────────────────────────────────────┼────────────────────────────────────────────────┤
│ • Writes code immediately             │ • Models data flow & boundaries first          │
│ • Tight coupling & inline API calls   │ • Uses suitable, explicit ownership boundaries│
│ • Patches symptoms with quick `if`s   │ • Diagnoses & fixes fundamental root cause     │
│ • Hacks existing working files        │ • Extends via new modular files (OCP)          │
│ • Assumes happy-path data arrives     │ • Defensive null-safety & adversarial fuzzing  │
│ • Leaves messy technical debt         │ • Future-proofs line-by-line                   │
└───────────────────────────────────────┴────────────────────────────────────────────────┘
```

### Core Invariants of the Expert Mindset
1. **Consider failure paths**: Before implementing behavior, consider relevant failures such as timeouts, malformed payloads, race conditions, expired sessions, and out-of-order responses. Add defenses proportionate to the feature's risks.
2. **Choose clear boundaries**: Give subsystems explicit interfaces and ownership where that reduces coupling or makes access, replacement, and testing clearer. Separate files, domain contexts, and feature flags are options when they fit the existing stack; they are not mandatory for every feature.
3. **Avoid unnecessary complexity**: Prefer a standard primitive when it meets the requirement. Add abstractions or custom state machines only when they solve a concrete problem.

---

## 2. Line-by-Line Foresight & Future-Proofing Architecture

Every single line of code committed to the repository is either an **asset** or a **maintenance liability**. When an expert writes or reviews a line of code, they evaluate it against the **4-Question Line Decision Matrix**:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                        THE 4-QUESTION LINE FORESIGHT MATRIX                            │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ Q1: DOES THIS LINE INTRODUCE IMPLICIT ASSUMPTIONS OR TIGHT COUPLING?                   │
│ ❌ Fragile:   `const company = user.company.name;` (Crashes if company is null)         │
│ ✅ Principal: `const companyName = user?.company?.name ?? 'Default Organization';`     │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ Q2: WHAT HAPPENS IF THIS OPERATION FAILS OR TIMES OUT?                                 │
│ ❌ Fragile:   `const res = await api.post('/orders'); setOrders(res.data);`            │
│ ✅ Principal: Wrapped in typed `{ success, data, error }` with user toast & rollback   │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ Q3: WILL THIS LINE CAUSE A PERFORMANCE CLIFF UNDER PRODUCTION SCALE?                   │
│ ❌ Fragile:   `users.filter(u => orders.some(o => o.userId === u.id))` (O(N*M) lag)    │
│ ✅ Principal: `const orderUserSet = new Set(orders.map(o => o.userId));` (O(N) lookup)  │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ Q4: DOES THIS LINE LEAK IMPLEMENTATION DETAILS ACROSS LAYERS?                          │
│ ❌ Fragile:   Component imports Axios, handles headers, and sets database pipeline tags│
│ ✅ Principal: Component calls `useOrderContext().createOrder()`; UI stays purely visual│
└────────────────────────────────────────────────────────────────────────────────────────┘
```

### Golden Rules of Future-Proofing:
- **Strict Nominal Typing**: Never use `any`. Define explicit TypeScript interfaces and union types.
- **Idempotent Operations**: Mutations should be safe to execute multiple times (e.g. using unique client idempotency keys for orders and payments).
- **Graceful Degradation**: If an external service (e.g., SMTP server, AI model API, WhatsApp webhook) is temporarily unreachable, the application continues functioning cleanly with user-friendly retry notices.

---

## 3. Incremental Change Principle

### Incremental Change Principle
> Prefer changes that preserve working behavior and make regressions visible. Extend or refactor existing files when that is the clearest safe design; use dedicated modules when a real boundary benefits from them. No phase or file-layout rule can prohibit a necessary, reviewed migration or fix.

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                        NON-BREAKING INCREMENTAL PHASING (OCP)                          │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ PHASE 1: FOUNDATION & AUTH    ───────► Working DB, User Auth & Root Shells             │
│                                        │ (Locked & Verified ✅)                        │
│                                        ▼                                               │
│ PHASE 2: CORE DOMAIN PURPOSE  ───────► Builds the product's required domain workflows│
│                                        │ (Preserve auth behavior where applicable)    │
│                                        ▼                                               │
│ PHASE 3: VISUAL DESIGN POLISH ───────► Refines task clarity, access, and product style│
│                                        │ (Preserve service contracts where applicable)│
│                                        ▼                                               │
│ PHASE 4: PRODUCT CAPABILITIES  ───────► Adds the capabilities the product requires   │
│                                        │ (Chat, AI, CMS, content, or other workflows) │
│                                        ▼                                               │
│ PHASE 5: SECURITY REVIEW       ───────► Addresses the actual actors and trust boundaries│
│                                        ▼                                               │
│ PHASE 6: VERIFICATION & AUDIT ───────► Risk-matched verification and review            │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

### The 3 Laws of Phase Isolation:
1. **Schema-change review**: Model schema changes need an impact and migration plan. Additive changes can reduce risk, but do not make incompatible renames or deletions without a coordinated migration and rollback strategy.
2. **Boundary fit**: Put code where the existing architecture and feature boundaries make it easiest to understand and maintain; avoid file-count rules.
3. **Regression evidence**: Preserve relevant behavior and update checks when expected behavior intentionally changes. Run only the verification allowed by the task and project instructions; record what was and was not checked.

---

## 4. The Six-Phase Example Development Sequence

Use these phases as a starting sequence for projects that benefit from them. A project plan should include only the phases and deliverables that apply, with acceptance criteria tied to the user's outcome.

---

### Phase 1: Selected Foundations and Identity (when required)
- **Primary Goal**: Establish the selected runtime, required shared foundations, and identity capability only if the product needs user accounts before its core workflow.
- **Deliverables**:
  1. Initialize the user-selected runtime and language checks appropriate to the project.
  2. Configure only the required services and secrets through the project's supported configuration approach.
  3. Choose data and state structures if the product needs them; follow existing project conventions.
  4. If accounts are required, integrate an established identity approach and the necessary sign-in/session flows.
  5. Establish the shell and navigation needed for the actual product workflows.
- **Exit Gate**: Required foundations support the first user workflow; identity checks apply only when the product uses accounts.

---

### Phase 2: Core Domain Purpose & Business Workflows
- **Primary Goal**: Build the primary reason the application exists. If this is an e-commerce platform, build Products and Orders. If a healthcare portal, build Patients and Appointments. If an ERP, build Invoices and Inventory.
- **Deliverables**:
  1. Define domain models using the selected data store and project conventions; add tenant scoping only when the product is multi-tenant.
  2. Assign API and state ownership using the selected architecture; React Context is one possible approach.
  3. Implement required API routes or server actions with validation and authorization appropriate to the exposed operations.
  4. Build functional master data tables and input forms.
- **Exit Gate**: The primary business workflow reaches the expected persisted state and handles relevant failures without losing user intent.

---

### Phase 3: Visual Excellence, Design System & Ergonomics
- **Primary Goal**: Make the interface clear, usable, accessible, and consistent with the product's design language. Visual polish is scoped to the requested work and should preserve business behavior.
- **Deliverables**:
  1. Refine the existing or selected design system to support the product's tasks and visual identity.
  2. Choose type, inputs, navigation, and motion patterns that fit the content, platform, and user needs.
  3. Check keyboard, assistive technology, responsive reflow, contrast, and reduced-motion behavior against the project's accessibility target.
  4. Verify representative viewports and interaction states from the supported-device profile.
- **Exit Gate**: The requested workflow is understandable and usable across supported viewports, with accessibility findings recorded.

---

### Phase 4: Advanced Subsystems Expansion (Modular Plug-ins)
- **Primary Goal**: Integrate only the specialized subsystems required by product outcomes. Each item below is an example, not a default feature list.
- **Deliverables**:
  1. **Omni-Chat & Socket.IO**: Real-time customer-staff messaging with Web Audio waveforms, bespoke video player with YouTube shortcuts, and inline PDF canvas ([`modules/CHAT_AND_COMMUNICATION_SYSTEM.md`](../modules/CHAT_AND_COMMUNICATION_SYSTEM.md)).
  2. **High-Concurrency Lightweight Sockets**: 2–4 KB connection footprints, per-user fault isolation, and 85% waveform quantization ([`modules/CHAT_LIGHTWEIGHT_CONCURRENCY_AND_COMPRESSION.md`](../modules/CHAT_LIGHTWEIGHT_CONCURRENCY_AND_COMPRESSION.md)).
  3. **Autonomous AI Copilot**: Floating multimodal assistant with Web Audio waveforms, PDF table extraction, and mandatory Human-in-the-Loop action confirmation gates ([`modules/AI_ASSISTANT_AND_COPILOT_SYSTEM.md`](../modules/AI_ASSISTANT_AND_COPILOT_SYSTEM.md)).
  4. **Next-Gen CMS Engine**: Visual Canvas, 2D Vector Shape Studio with Knife Tool (`K`), Universal Component Decorator, and Dynamic PDF Studio ([`modules/CMS_ENGINE.md`](../modules/CMS_ENGINE.md)).
  5. **Public Enquiries & Leads Triage**: Contact form ingestion with honeypot bot defense, real-time alerts, and single-click CRM conversion ([`modules/ENQUIRIES_AND_LEADS_SYSTEM.md`](../modules/ENQUIRIES_AND_LEADS_SYSTEM.md)).
  6. **Newsletter Studio & Blog Engine**: Canvas email composer, multimodal blog editor, and dynamic CMS blog loop sections ([`modules/NEWSLETTER_AND_BLOGS_SYSTEM.md`](../modules/NEWSLETTER_AND_BLOGS_SYSTEM.md)).
  7. **Automations & Notifications**: SMTP and WhatsApp dispatches ([`modules/AUTOMATIONS_AND_NOTIFICATIONS.md`](../modules/AUTOMATIONS_AND_NOTIFICATIONS.md)).
  8. **Keyboard Shortcuts Engine**: Cmd+K command palette and Vim navigation ([`modules/SHORTCUT_KEYS_SYSTEM.md`](../modules/SHORTCUT_KEYS_SYSTEM.md)).
- **Exit Gate**: Each selected capability has clear ownership and communicates through interfaces that fit the existing architecture.

---

### Phase 5: Security Review and Risk Controls
- **Primary Goal**: Assess security throughout the project and implement controls for its real actors, data, trust boundaries, exposed operations, and abuse cases. Authentication, roles, tenant controls, biometrics, and infrastructure are conditional.
- **Deliverables**:
  1. Identify threat-relevant assets, actors, entry points, sensitive data, and trust boundaries.
  2. Verify server-side authentication and authorization on protected operations; use roles, tenant scoping, and feature-specific controls only when applicable.
  3. Review input handling, secret/data exposure, dependencies, abuse limits, and operational failure paths at a level suited to the change.
  4. Use an independent or security-focused review when risk warrants it; record the tested surfaces and known gaps.
  5. Consult the linked RBAC, identity, payment, route, or 404 recipes only when the corresponding product feature exists.
- **Exit Gate**: Relevant security decisions and evidence are recorded; no checklist or penetration test alone is treated as proof of zero vulnerabilities.

---

### Phase 6: Risk-Matched Verification & Review
- **Primary Goal**: Verify changed behavior with project-configured checks and risk-appropriate review. Select relevant verification tiers; do not run unrelated checks or require TypeScript, browser, or database checks where they do not apply.
- **Deliverables**:
  1. Select checks from [`rules/TESTING_AND_VERIFICATION.md`](./TESTING_AND_VERIFICATION.md) that cover the changed behavior and risk.
  2. Use configured type checks, build steps, or linters when relevant to the changed surface.
  3. For security-sensitive changes, verify authorization, tenant/resource isolation, validation, and abuse handling where applicable.
  4. For data mutations, verify the intended state transition and failure behavior using permitted evidence.
  5. For UI changes, inspect relevant keyboard, accessibility, responsive, and motion states; evaluate performance only where the change warrants it.
- **Exit Gate**: Record evidence and unverified surfaces in the project's established review or delivery record.

---

## 5. Expert Problem-Solving Methodology

When a bug, edge case, or unexpected obstacle arises, a Principal Engineer follows a structured 4-step diagnostic protocol:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                        PRINCIPAL PROBLEM-SOLVING PROTOCOL                              │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ 1. REPRODUCE & ISOLATE THE FAILURE                                                     │
│    • Never guess! Reproduce with minimal reproduction test case or curl command        │
│    • Inspect exact network request, response status, and database document state       │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ 2. DIAGNOSE THE ROOT CAUSE (NOT THE SYMPTOM)                                           │
│    • Ask "Why?" 5 times until the architectural breakdown is identified                │
│    • Symptom: "The button click does nothing."                                         │
│    • Root Cause: Context method omitted `await`, causing race condition in state update│
├────────────────────────────────────────────────────────────────────────────────────────┤
│ 3. EVALUATE ALTERNATIVE SOLUTIONS                                                      │
│    • Solution A: Quick patch with `setTimeout` (❌ Anti-pattern / Flaky)                │
│    • Solution B: Proper async/await with optimistic UI state rollback (✅ Principal)   │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ 4. VERIFY LOCALLY & CHECK DOWNSTREAM DEPENDENTS                                        │
│    • Run test suite to verify fix; ensure no regressions in dependent components       │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 6. A Risk-Matched Code Review Checklist

Select applicable review questions from this example checklist based on the project and diff. It is not a universal pass gate:

1. **Non-Breaking Invariant**: Did this change break or modify any working behavior from previous phases?
2. **Ownership Boundaries**: Do data fetching and mutations follow the project's established API and state ownership?
3. **Type Safety**: Are important interfaces and untrusted inputs validated and represented clearly in the selected language?
4. **Resource Lifecycle**: Where the change opens listeners, timers, media, or subscriptions, are they released using the project's lifecycle patterns?
5. **Defensive Error Handling**: Where failures affect a user workflow, is status truthful and is a useful recovery path available?
6. **Performance & Query Cost**: Did the change affect a measured bottleneck or add unbounded work? Are indexes based on real query shapes?
7. **Supported Devices**: Does the change work across the project's actual viewport/device support range?
8. **UI Copywriting Hygiene**: Is any technical backend error (e.g. `MongoServerError: E11000 duplicate key`) exposed directly to the user?

---

## 7. Summary of Exported Rules, Invariants & Anti-Patterns

### Cross-Project Principles:
1. **Preserve behavior intentionally**: Review the effects of changes; make migrations explicit where contracts or data must change.
2. **Evidence before claims**: Distinguish executed verification from assumptions, unavailable checks, and out-of-scope checks.
3. **Clear state ownership**: Give each important state/data flow a clear source of truth using suitable project patterns.
4. **Safe destructive operations**: Use confirmation, recovery, and authorization suited to the impact and product workflow.

### Toxic Anti-Patterns to Eliminate:
- ❌ Hardcoding URLs or credentials in component files.
- ❌ Putting `window.location.reload()` in a mutation handler instead of updating context state.
- ❌ Showing raw technical exceptions or losing the user's work after an operation fails.
- ❌ Allowing text inputs to overflow mobile screens.
- ❌ Claiming a check passed without running it and recording relevant evidence.
