# Master Testing & Verification Architecture: The Ironclad Quality Engine

> **THE IRONCLAD LAW OF VERIFICATION**:  
> An agent or developer must **NEVER** claim a feature is complete, working, fixed, or passing without providing **concrete, fresh execution evidence** (terminal test output, compiler logs, database mutation confirmations, or browser visual inspection records).  
> **Assertions without evidence are strictly prohibited.** Violating the letter of this rule is violating the spirit of the entire engineering architecture.

---

## Status vocabulary and evidence contract

The project-aware [Execution Contract](../EXECUTION_CONTRACT.md) takes precedence over legacy universal assumptions in this document.

Use these statuses:
- **PASS** — the relevant command/tool actually ran and returned successful evidence.
- **FAIL** — it ran and reported a failure.
- **NOT CONFIGURED** — no corresponding script, test harness or capability exists.
- **NOT RUN** — configured but not executed.
- **BLOCKED** — attempted but blocked by environment/tooling.
- **NOT APPLICABLE** — the check does not apply to the detected project.

A test file's existence is not test execution. A JavaScript project without TypeScript is not a TypeScript pass. Static pattern checks cannot certify runtime, security, visual quality or animation behavior. Do not use a universal score as a completion gate.

## 🏛️ 1. Risk-Matched Verification Lifecycle

### 1.1 Scope of Obligation
Select verification tiers according to the risk and behavior changed. A database mutation, authorization change, UI animation and documentation typo require different evidence. The tiers below are a menu; a task does not pass through every tier. Do not run irrelevant checks; record NOT APPLICABLE with a reason.

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                       TASK AND ACCEPTANCE CRITERIA IDENTIFIED                          │
│                       (Change, project, and allowed checks)                            │
└───────────────────────────────────────────┬────────────────────────────────────────────┘
                                            │
                                            ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ 1. SELECT CHECKS THAT MATCH THE CHANGE                                                │
│    - Examples: type/build for a typed code change; auth checks for a protected route  │
│    - UI/accessibility review for a UI change; data integrity for a relevant mutation   │
│    - Mark unrelated or unavailable checks NOT APPLICABLE / NOT CONFIGURED / NOT RUN   │
└───────────────────────────────────────────┬────────────────────────────────────────────┘
                                            │
                                            ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ 2. RECORD THE RESULT AND EVIDENCE IN THE PROJECT'S ESTABLISHED LOCATION                │
│ 3. COMPLETE WHEN APPLICABLE ACCEPTANCE CRITERIA ARE MET; DISCLOSE CHECKS NOT RUN        │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 🚦 2. Optional 7-Tier Verification Catalogue

The following tiers group common verification techniques. Apply only the relevant parts of a tier to the current task; their numbering is for navigation, not an execution order or universal completion gate.

```
┌────────────────────────────────────────────────────────────────────────────┐
│  Tier 7: Visual, Responsive, Theme & Scroll Animation Fidelity             │
├────────────────────────────────────────────────────────────────────────────┤
│  Tier 6: UX Copywriting Abstraction & Human Predictability Standards       │
├────────────────────────────────────────────────────────────────────────────┤
│  Tier 5: Line-by-Line Algorithmic Audit & Dead Code/File Purge             │
├────────────────────────────────────────────────────────────────────────────┤
│  Tier 4: State Ownership & Data Consistency                                │
├────────────────────────────────────────────────────────────────────────────┤
│  Tier 3: API Contracts, Database Mutation Fidelity & Reactive UI Sync     │
├────────────────────────────────────────────────────────────────────────────┤
│  Tier 2: Adversarial "Brainless User" Destruction Testing (Chaos Monkey)   │
├────────────────────────────────────────────────────────────────────────────┤
│  Tier 1: Static Compilation, Type Safety & Strict Build Gate               │
└────────────────────────────────────────────────────────────────────────────┘
```

---

### 🔍 2.1 Tier 1: Static Compilation, Type Safety & Strict Build Gate

When a project has a configured static compiler/build, run relevant static checks before final browser acceptance and pull-request review. If a command is absent, report NOT CONFIGURED; do not invent a passing result.

#### Mandatory Checks:
Use only checks relevant to the detected language and project profile; TypeScript-specific items apply only where TypeScript is used.
1. **Frontend TypeScript Compilation**:
   ```bash
   npx tsc --noEmit
   # or
   npm run build
   ```
   - **Requirement**: Exit code `0`. Zero TypeScript diagnostics errors (`TS2304`, `TS2322`, `TS2345`, `TS2769`, etc.).
   - **No `any` Escapes**: Using `any` to silence compiler errors is strictly forbidden. Use proper union types, generics, or type assertions backed by Zod schemas.
2. **Backend Type Checking & Linting**:
   ```bash
   # Python / FastAPI
   ruff check . && pyright
   # or Node.js / Express
   npm run lint
   ```
   - **Requirement**: Zero unresolved imports, zero syntax errors, and zero type mismatch warnings.
3. **Environment & Schema Validation**:
   - Validate that all referenced environment variables are defined in `.env.example` and parsed via type-safe schemas (e.g., Zod `env.mjs`).

---

### 💥 2.2 Tier 2: Adversarial "Brainless User" Destruction Testing (Chaos Monkey Protocol)

Select adversarial cases that match the changed inputs, exposed interfaces, data types, and risk. These examples are not a requirement to fuzz every API or utility in every project; omit irrelevant cases and record why.

> **THE BRAINLESS USER PHILOSOPHY**:  
> In production, users will not follow your expected happy path. They will double-click frantically, press back mid-upload, input emojis where numbers are expected, leave required fields blank, paste 20,000 words into a name field, and tamper with hidden payload parameters.  
> **Your job as a verification engineer is to aggressively try to BREAK, CORRUPT, and CRASH your own functions and APIs before a user ever touches them.**

#### 2.2.1 Destructive Payload & Type Fuzzing Matrix
For in-scope endpoints and utilities, consider the payload classes their contracts can receive:

| Payload Category | Injection / Fuzz Value | Expected System Reaction | Forbidden Failure Mode |
| :--- | :--- | :--- | :--- |
| **Wrong Types** | Passing `{}` or `[]` where string expected; `true` where number expected | Returns `400 Bad Request` or `422 Unprocessable Entity` with validation detail | Crashing with `TypeError: x.toLowerCase is not a function` (500 Internal Error) |
| **Null & Undefined** | `{ title: null, amount: undefined }` | Gracefully rejected with field-level validation error | `Cannot read property 'x' of undefined` crash |
| **Numeric Edge Cases** | `-100`, `0`, `1e20`, `NaN`, `Infinity`, `0.000000001` | Rejected if quantity/price must be positive; clamped safely if unbounded | Negative balances, database overflow, or `NaN` saved in MongoDB |
| **String Extremes** | Empty string `""`, whitespace only `"   "`, 50,000-character payload | Returns polite toast: *"Title must be between 3 and 100 characters"* | Buffer overflow, UI layout breaking, or database truncation error |
| **Unicode & Special Chars**| Emojis (`🔥🎉🚀`), RTL overrides (`\u202E`), accents, zero-width spaces | Stored and rendered correctly without UTF-8 encoding corruption | Broken character display (`???`), regex infinite loop (ReDoS) |
| **Injection Vectors** | SQL (`' OR '1'='1`), NoSQL (`{ "$gt": "" }`), XSS (`<script>alert(1)</script>`) | Sanitized, parameterized, and treated as inert string literals | Database extraction, unauthorized data bypass, script execution in DOM |
| **Malformed JSON** | Truncated JSON `{"name": "test"`, missing brackets, raw text | Returns `400 Bad Request` with structured error envelope | Server crash or silent hanging request |

#### 2.2.2 State & UI Destruction Attacks
For user interfaces and workflows included in the change, simulate relevant impatient or interrupted user behavior:
1. **The Rapid Multi-Click Attack**:
   - Rapidly click a submit button 5 to 10 times within 500ms.
   - **Verification Requirement**: Prevent duplicate durable actions when operation semantics require it, using server-side idempotency or locking as appropriate. A disabled button alone is not a correctness or security control.
2. **The Aborted Request / Navigation Attack**:
   - Initiate a large file upload or long API call, and immediately navigate to another page or press browser Back.
   - **Verification Requirement**: Where cancellation is supported, client code handles aborts without stale updates; do not assume a client abort rolls back server work. Apply framework-specific unmount checks only when they fit the selected framework/version.
3. **Out-of-Order Execution Attack**:
   - Open two tabs on the same record; edit in Tab A and delete in Tab B; then try to save in Tab A.
    - **Verification Requirement**: System detects stale state and follows its API contract (for example, `404 Not Found` for a deleted record or `409`/`412` for a version conflict), with clear, accessible feedback when a user needs to act.
4. **Mandatory Outcome Assertions**:
   - 🛡️ **Recoverable Fatal Errors**: Handle fatal errors through the selected framework and avoid leaving users on an unrecoverable blank state; React error boundaries apply where React is used.
    - 🔔 **Useful Failure Feedback**: For user-facing failures, provide a truthful and accessible message in a pattern that fits the action; a toast or animation is optional.
    - 🔒 **Security Boundaries**: For protected operations, return the appropriate unauthenticated or unauthorized response (commonly `401` or `403`) and avoid leaking protected data. Use the project's selected response envelope where one exists.

---

### 🔄 2.3 Tier 3: API Contracts, Database Mutation Fidelity & Reactive UI Handshake

When an API responds or state changes, data integrity across the backend and frontend must be mathematically sound.

#### 2.3.1 API Response Contract
When the project adopts the envelope defined in [`rules/BACKEND_CONNECTION_RULES.md`](./BACKEND_CONNECTION_RULES.md), check relevant endpoints against it. Otherwise verify the response shape and status codes in the project's existing API contract:
```typescript
// Success Response
{
  "success": true,
  "data": { ... },
  "message": "Operation completed successfully"
}

// Error Response
{
  "success": false,
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Please provide a valid program title.",
    "details": [
      { "field": "title", "issue": "Minimum 3 characters required" }
    ]
  }
}
```

#### 2.3.2 Targeted Database Mutation Audit (Zero Dirty State)
When testing an API endpoint that mutates data (`POST`, `PUT`, `PATCH`, `DELETE`):
1. **Targeted Field Isolation**:
   - Verify that the API mutates **ONLY** the designated record and the designated fields.
   - **Check**: Does updating a user's phone number accidentally wipe their permissions array or reset their `createdAt` timestamp?
   - **Check**: Does deleting an order inadvertently delete or detach related customer documents without explicit cascading rules?
2. **Tenant Isolation Verification (multi-tenant products only)**:
   - For tenant-scoped operations, inspect that reads and writes include the authenticated tenant/resource scope. Identify and review any intentionally global operation separately.
   - Confirm that a scoped update cannot mutate a record belonging to another tenant:
     ```typescript
     // ✅ SECURE: Strict tenant isolation in mutation
     await Program.findOneAndUpdate(
       { _id: programId, companyId: session.companyId },
       { $set: updateData },
       { new: true }
     );
     ```

#### 2.3.3 Reactive UI and Data Refresh
Prefer the project's established state owner, cache invalidation, server rendering, or navigation mechanism when one can reflect a confirmed update safely. A full reload is not universally forbidden when it is the correct behavior for the architecture.

1. **Live State Synchronization**:
   - On successful writes, refresh or reconcile data through the project's established state owner, cache invalidation, server-rendering, or navigation pattern.
   - The UI should reflect the confirmed result without stale state or an unnecessary full-page reload when the chosen architecture supports a narrower update.
2. **Animation Synchronization**:
   - If a loading animation is used, keep it truthful while the operation is pending, but display success or failure promptly when the result is known. Motion must not delay the status or leave the action ambiguous.

#### 2.3.4 Redundant Call & Performance Audit
1. **Review Unexpected Duplicate Calls**:
   - Open Browser DevTools Network tab.
   - Compare calls against the expected component lifecycle, user actions, caching, retries, and framework development behavior; there is no universal one-request-per-endpoint rule.
   - If calls appear redundant or costly, investigate possible root causes:
     - Missing or unstable dependency arrays in `useEffect`.
      - Multiple children issuing redundant calls instead of using the project's chosen shared data/cache layer.
      - React StrictMode or other framework development lifecycle behavior where applicable; distinguish expected development calls from production behavior.
2. **Prevent Premature Calls**:
   - Verify that endpoints requiring user action (e.g. search, filter, export) are NOT called on initial page mount before the user interacts.
3. **Latency and performance baseline**:
   - Capture response-time and resource baselines under a representative environment, dataset, concurrency, cache state, and user flow.
   - Set acceptance targets from product expectations and measured deployment behavior (for example, an agreed percentile-based SLO). Local development latency is diagnostic evidence, not a universal pass/fail threshold.
   - Profile endpoints that miss the agreed target; inspect query plans, N+1 calls, projections, serialization, network hops, and external dependencies before selecting a fix.

---

### 🌐 2.4 Tier 4: State Ownership and Data Consistency

Verify one clear source of truth and responsible data/API ownership using the project's established state and data layers. React Context is one optional pattern; use [`rules/MODELS_AND_CONTEXTS_ARCHITECTURE.md`](../rules/MODELS_AND_CONTEXTS_ARCHITECTURE.md) only when it fits the selected React architecture.

The checklist and diagram below illustrate a React Context profile. For another state manager, server-rendered flow, or direct server-data model, verify the equivalent ownership, deduplication, mutation, and consistency boundaries instead. Mark React-specific checks NOT APPLICABLE when Context is not used.

#### 2.4.1 React Context Profile Example
When the project deliberately uses React Context as its domain API/state owner, route relevant operations through that layer. In other architectures, direct component queries may be appropriate when they follow the selected data-fetching and state-ownership pattern.
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ EXAMPLE: In a Context-owned React profile, delegate through the chosen layer │
│ const programs = useProgramContext();                                        │
│ await programs.load();                                                       │
│ Otherwise use the app's selected query/cache/server-data owner.              │
└─────────────────────────────────────────────────────────────────────────────┘
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ CONTEXT-PROFILE EXAMPLE                                                     │
│ Inside /app/programs/page.tsx:                                              │
│ const { programs, isLoading, createProgram } = useProgram();                │
│ // Consumes centralized, reactive state with single source of truth         │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### 2.4.2 Context Profile Checks (only when Context is used):
- [ ] **Context Function Availability**: Before creating a direct API call or local state, verify if a Context already exists for this domain (`ProgramContext`, `OrderContext`, `UserContext`, `RoleContext`, `CustomerContext`, `CmsPageContext`, etc.).
- [ ] **Zero Zombie Context Methods**: Audit the Context file. Are there functions defined in the Context interface (e.g. `archiveProgram()`, `exportOrders()`) that are never imported or called anywhere in the app? Either wire them up to their UI triggers or safely prune them.
- [ ] **State Reuse Verification**: If a Context already holds `userList` or `companySettings`, verify that pages do NOT re-fetch this data independently.
- [ ] **Optimistic vs Server State Alignment**: Ensure mutations update the Context's internal array so that sibling components and downstream selectors receive the fresh state instantly.

---

### 🧹 2.5 Tier 5: Line-by-Line Algorithmic Audit, Dead Code Elimination & Side-Effect Tracing

> **THE STEP-BY-STEP ALGORITHMIC CONSTRUCTION RULE**:  
> Code must never be dumped haphazardly ("and shand nahi dalna"). Every single line written must be a deliberate, logical step in an explicit algorithm with known inputs and deterministic outputs.

#### 2.5.1 The Line-by-Line Audit Protocol
Before finalizing any code modification:
1. **Line-by-Line Purpose Justification**:
   - Inspect every line added or modified.
   - Ask: *"What is the exact purpose of this line? What is its input? What is its guaranteed output? Can this line cause an unhandled exception if input is unexpected?"*
2. **Duplicate Logic & Variable Search**:
   - Before declaring a new utility function (e.g., date formatter, currency parser, slugifier, regex validator), search the entire workspace:
     ```bash
     # Check if a similar helper already exists
     git grep -i "formatDate"
     git grep -i "slugify"
     ```
   - If a function already exists in `utils/` or `lib/`, **import and reuse it**. Never create duplicate variations of the same logic.
3. **Existing Package Leverage Check**:
   - Before writing 50 lines of custom date arithmetic or query string parsing, check `package.json`.
   - If standard, audited packages exist in the project (e.g. `date-fns`, `clsx`, `tailwind-merge`, `lucide-react`, `zod`), utilize them. Never reinvent the wheel with custom, error-prone boilerplate.
4. **Dead Code & Unused Import Elimination**:
   - Run linter checks to detect unused variables, dead functions, and dangling imports:
     ```bash
     npm run lint
     ```
   - Search for unused files: If a component, utility, or route file is not imported anywhere in the project and is not an active Next.js page route, investigate why it exists and safely prune it.
5. **Downstream Dependency & Architectural Impact Analysis**:
   - Before modifying or deleting any function signature, model property, or component prop, perform a repository-wide grep for its identifier:
     ```bash
     git grep -n "oldFunctionName"
     ```
   - Trace all calling sites across all files. Update all callers in the same changeset to ensure zero downstream regressions or compilation failures.

---

### ✍️ 2.6 Tier 6: UI Copywriting Abstraction & Human Predictability Standards

UI microcopy is part of the contract between the product and its users. Use language they understand; technical terms can be appropriate in developer and expert tools when they help the user act accurately.

#### 2.6.1 The Non-Technical Copywriting Law
Avoid implementation details that do not help the user complete a task. Preserve useful technical terms in products for technical audiences, and explain uncommon errors with a concrete recovery action.

| Leaked Technical Jargon (❌ Strictly Prohibited) | Clean Human-Centered UX Copy (✅ Mandatory) |
| :--- | :--- |
| `"Trigger MongoDB Aggregation Pipeline"` | `"Generate Analytics Report"` |
| `"Executing Axios POST to /api/orders"` | `"Saving Order..."` |
| `"Execute FastAPI Background Worker"` | `"Processing in Background"` |
| `"Mutate ProgramContext Array State"` | `"Update Program"` |
| `"Insert Document into Collection"` | `"Add New Record"` |
| `"Bypass Edge Proxy Middleware"` | `"Administrative Access"` |
| `"Error: MongoError E11000 duplicate key"` | `"A program with this code already exists. Please choose another."` |

#### 2.6.2 The Human Predictability & Discovery Test
Review important controls against the user's mental model and product conventions:
1. **Can a first-time human user predict where this option lives?**
   - Destructive actions (e.g., Delete, Archive) must reside within danger zones, require explicit confirmation, and use recognizable danger iconography.
   - Primary actions (e.g., Create, Save, Export) must be anchored in predictable header or footer action bars.
   - Organize settings by the product's real tasks and user roles; the example routes above are specific to one application profile.
2. **Predictable Feedback**:
   - Give an action clear, timely feedback appropriate to its duration and outcome. Inline state, progress, a toast, or another pattern may fit; a toast or animation is not required for every click.

---

### 🎨 2.7 Tier 7: Visual, Responsive, Theme & Scroll Animation Fidelity

Review the visual states that changed against the product's design language, the user's task, and the agreed acceptance criteria.

#### 2.7.1 Theme Token Adherence (Zero Rogue Colors)
1. **Design tokens when the project uses them**:
   - Keep repeated color, spacing, and typography choices consistent with the project's actual design tokens. Tailwind is not required.
   - Use literal colors only when they fit the existing styling system and are justified; tenant/CMS theming is conditional on that product feature.
2. **Theme and contrast verification**:
   - Test every supported theme mode when the product offers a theme switch; otherwise verify the shipped theme.
   - Check contrast using the applicable accessibility target and text size; do not apply one contrast ratio indiscriminately to every visual element.
   - Verify tenant-customized colors only if tenant/CMS theming is part of the changed feature.

#### 2.7.2 Typography & Font Family Verification
- Verify configured fonts load and display legibly; inspect layout shifts if the change affects font loading.
- Follow the project's type scale and language coverage; a separate display font is optional.

#### 2.7.3 60 FPS Micro-Animations & Scroll Parallax Audit
1. **Motion when changed or used**:
   - Check interaction, interruption, reduced-motion behavior, and final data/layout state for motion in scope. Avoid costly layout work when measurement shows it harms responsiveness.
2. **Scroll-driven effects when present**:
   - Profile the effect on supported devices and ensure scroll events do not trigger unnecessary network calls or work. A fixed 60 FPS guarantee is not a universal acceptance gate.

#### 2.7.4 Multi-Viewport Mobile & Responsive Audit
Choose representative viewport sizes and input methods from the product's supported devices and actual breakpoints. Verify no content or controls become unreachable, the chosen navigation still fits, and touch targets/spacing meet the applicable accessibility target. A table-to-card transformation, bottom tab bar, dashboard pill, and draggable sidebar are optional patterns.

---

## 🛠️ 3. Concrete Verification & Adversarial Test Suites

### 3.1 Automated Adversarial API & Chaos Fuzzing Suite
Below is the standard TypeScript test suite using Jest / Vitest that agents and developers can execute against any API endpoint:

```typescript
// tests/adversarial/apiChaosFuzzer.test.ts
import { describe, it, expect } from 'vitest';

interface ChaosTestCase {
  name: string;
  payload: any;
  expectedStatus: number;
  expectedErrorCode?: string;
}

const CHAOS_PAYLOADS: ChaosTestCase[] = [
  {
    name: 'Null payload object',
    payload: null,
    expectedStatus: 400,
    expectedErrorCode: 'INVALID_PAYLOAD',
  },
  {
    name: 'Array instead of expected object',
    payload: ['invalid', 'array'],
    expectedStatus: 422,
    expectedErrorCode: 'VALIDATION_FAILED',
  },
  {
    name: 'SQL Injection in text field',
    payload: { title: "'; DROP TABLE programs; --", amount: 100 },
    expectedStatus: 201, // Stored safely as inert literal string without executing
  },
  {
    name: 'NoSQL Operator Injection',
    payload: { title: { $gt: '' }, amount: 100 },
    expectedStatus: 422,
    expectedErrorCode: 'VALIDATION_FAILED',
  },
  {
    name: 'Extreme string length (50k characters)',
    payload: { title: 'A'.repeat(50000), amount: 100 },
    expectedStatus: 422,
    expectedErrorCode: 'MAX_LENGTH_EXCEEDED',
  },
  {
    name: 'Negative numeric amount',
    payload: { title: 'Valid Program', amount: -500 },
    expectedStatus: 422,
    expectedErrorCode: 'POSITIVE_NUMBER_REQUIRED',
  },
  {
    name: 'NaN and Infinity values',
    payload: { title: 'Valid Program', amount: NaN },
    expectedStatus: 422,
    expectedErrorCode: 'INVALID_NUMBER',
  },
  {
    name: 'Raw HTML & Script Tag XSS payload',
    payload: { title: '<script>alert("xss")</script>', amount: 100 },
    expectedStatus: 201, // Sanitized or escaped on output
  },
];

describe('Adversarial Chaos Monkey API Verification', () => {
  CHAOS_PAYLOADS.forEach(({ name, payload, expectedStatus, expectedErrorCode }) => {
    it(`Adversarial Test: ${name}`, async () => {
      const response = await fetch('http://localhost:3000/api/programs', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': 'Bearer MOCK_TEST_TOKEN',
        },
        body: JSON.stringify(payload),
      });

      // Assert status code
      expect([expectedStatus, 400, 422]).toContain(response.status);

      const json = await response.json();
      // Assert standard envelope exists
      expect(json).toHaveProperty('success');
      
      if (!json.success) {
        expect(json).toHaveProperty('error');
        expect(json.error).toHaveProperty('message');
        // Ensure NO raw server stack trace leaked to client
        expect(json.error).not.toHaveProperty('stack');
      }
    });
  });
});
```

---

### 3.2 Live Database Mutation & Isolation Verification Script
```typescript
// tests/database/mutationIsolation.test.ts
import { describe, it, expect, beforeEach, afterEach } from 'vitest';
import mongoose from 'mongoose';
import { Program } from '@/models/Program';

describe('Database Mutation & Tenant Isolation Verification', () => {
  const companyA = new mongoose.Types.ObjectId().toString();
  const companyB = new mongoose.Types.ObjectId().toString();
  let programAId: string;

  beforeEach(async () => {
    // Seed initial test records
    const progA = await Program.create({
      title: 'Company A Original Program',
      code: 'PROG-A-01',
      companyId: companyA,
      amount: 500,
      status: 'active',
    });
    programAId = progA._id.toString();

    await Program.create({
      title: 'Company B Protected Program',
      code: 'PROG-B-01',
      companyId: companyB,
      amount: 1000,
      status: 'active',
    });
  });

  afterEach(async () => {
    await Program.deleteMany({ companyId: { $in: [companyA, companyB] } });
  });

  it('Mutates ONLY targeted fields and preserves all other document attributes', async () => {
    const updated = await Program.findOneAndUpdate(
      { _id: programAId, companyId: companyA },
      { $set: { amount: 750 } },
      { new: true }
    );

    expect(updated).not.toBeNull();
    expect(updated?.amount).toBe(750);
    // Verify non-targeted fields remained intact
    expect(updated?.title).toBe('Company A Original Program');
    expect(updated?.code).toBe('PROG-A-01');
    expect(updated?.status).toBe('active');
  });

  it('Strictly prevents cross-tenant mutation attacks', async () => {
    // Attempt to update Company A record using Company B credentials
    const unauthorizedUpdate = await Program.findOneAndUpdate(
      { _id: programAId, companyId: companyB }, // Malicious tenant mismatch
      { $set: { amount: 99999 } },
      { new: true }
    );

    // Must return null; record must remain untouched in database
    expect(unauthorizedUpdate).toBeNull();

    const untouched = await Program.findById(programAId);
    expect(untouched?.amount).toBe(500); // Original value preserved
  });
});
```

---

## 📋 4. Step-by-Step Verification Matrix for File Operations

Whenever an agent or developer operates on a file, follow this exact matrix:

### 4.1 When Creating a New File
1. **Check for Existing Modules / Packages**: Verify that an existing utility or library does not already perform this task.
2. **State Ownership Alignment**: If the project uses domain React Context, use it where appropriate; otherwise follow the selected query, cache, server-data, or state-management architecture.
3. **Step-by-Step Algorithmic Code Writing**: Write code line-by-line with explicit purpose.
4. **Compile Check**: Run the configured typecheck command when the project uses TypeScript and a checker is available.
5. **Adversarial Chaos Testing**: Fuzz the new file's exports with invalid types, nulls, and edge cases.
6. **Responsive & Theme Test**: Verify appearance across light/dark themes and mobile/desktop viewports.
7. **Document in Sprints**: Record test commands and outputs in `SPRINTS.md`.

### 4.2 When Editing an Existing File
1. **Downstream Dependent Search**: Run `git grep "modifiedExportName"` to identify every file importing this file.
2. **Line-by-Line Review**: Ensure edits do not introduce redundant variables or duplicate code blocks.
3. **Run Regression Tests**: Run existing test suites to confirm no existing functionality broke.
4. **Adversarial Edge Case Test**: Test newly added parameters or branches with invalid types and nulls.
5. **Verify Single Source of Truth**: Confirm that state updates properly propagate to Context and reactive UI.
6. **Compile Check**: Run the configured production build command, if one exists.

### 4.3 When Deleting a File
1. **Complete Codebase Grep**:
   ```bash
   git grep -n "deletedFileName"
   git grep -n "deletedExportName"
   ```
2. **Clean All Imports**: Remove or refactor every import statement referencing the deleted file across all files.
3. **Clean Route Registries**: Remove route from Next.js navigation menus, sidebar configs, and middleware route matchers.
4. **Compile Check**: Run the configured typecheck and build commands, when applicable, to check for dangling references or build breaks.

---

## 📝 5. Verification Evidence Log Example

Use an evidence record appropriate to the project and task. The following is an illustrative React/TypeScript/MongoDB role-management example; remove or mark inapplicable checks NOT APPLICABLE and replace every claim with evidence from the actual project:

```markdown
- [x] Task Name: [e.g. Implement Granular Role Permission Matrix Studio]
  - **Tier 1 (Static Compilation)**:
    - Command: `npx tsc --noEmit` -> Passed with 0 errors (Exit code: 0).
    - Command: `npm run build` -> Clean production build completed.
  - **Tier 2 (Adversarial "Brainless User" Testing)**:
    - Injected null and malformed payloads into `POST /api/roles`: Gracefully rejected with `422 Unprocessable Entity` and user-friendly toast: *"Role name is required"*.
    - Tested rapid 10x multi-click on "Save Permissions" button: Debounced successfully; exactly 1 API call dispatched.
    - Zero white-screens or unhandled React errors observed.
  - **Tier 3 (API Contracts & DB Mutation Fidelity)**:
    - Verified response envelope `{ success: true, data: { ... } }`.
    - Confirmed MongoDB collection `roles` mutated only `permissions` field on targeted role; all other tenant roles untouched.
    - UI table updated reactively in real time without page reload.
    - Verified network tab: exactly 1 fetch executed on load, latency: 48ms.
  - **Tier 4 (State Ownership)**:
    - Verified `RoleContext.tsx` consumed via `useRole()`; zero direct component `fetch()` calls.
    - Zero zombie context methods.
  - **Tier 5 (Line-by-Line Audit & Dead Code Purge)**:
    - Code reviewed step-by-step; zero duplicate helper functions.
    - Reused existing `clsx` and `lucide-react` libraries; zero dead imports.
    - Checked downstream dependents of `Role`: all 4 referencing files updated cleanly.
  - **Tier 6 (UI Copywriting & UX Predictability)**:
    - Zero technical terms on UI; buttons labeled *"Save Role"*, *"Delete Role"*, *"Manage Permissions"*.
    - Human mental model test passed: Permissions studio intuitively located in Settings > Roles.
  - **Tier 7 (Visual, Responsive, Theme & Animations)**:
    - Tested in Light Mode and Dark Mode: zero rogue hex codes, WCAG contrast verified.
    - Mobile Viewport (`390x844`): Cards rendered smoothly, zero horizontal scroll, touch targets >= 44px.
    - Button animations and dustbin delete animated at 60 FPS without jank.
```
