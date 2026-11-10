# Engineering Excellence Playbook

Use this guide to choose the right project skills and documentation for security, UX/design, architecture, clean implementation, performance, planning, and review. It is a workflow and map, not a mandatory technology stack. Keep the detailed blueprints linked below as conditional references.

## 1. Find and select the right skill

“Skill” can mean three different things in this repository. Keep them distinct:

| Kind | What it is | Example | How to use it |
|---|---|---|---|
| Installed agent skill | A workflow available to the current agent runtime | `brainstorming`, `systematic-debugging` | Invoke only when its stated trigger applies; follow the current installed version |
| Website Builder guide | Versioned project documentation in this repository | `RBAC_SECURITY_RULES.md`, `FRONTEND_DESIGN_RULES.md` | Find through `SKILL_MANIFEST.json` or `FILE-MAP.md`; load only the relevant guide |
| External skill or standard | Public third-party guidance or a technical standard | Vercel `react-best-practices`, OWASP Cheat Sheets | Treat as a source to evaluate, not as installed instructions or a universal rule |

Do not tell the user an external skill is installed unless it is present in the agent's actual skill inventory. Do not install, clone, execute, or copy an external skill just because it was found. For a candidate skill, inspect its publisher, exact version or commit, license, complete instructions, scripts and lifecycle hooks, tools/network/filesystem access, dependencies, update history, and conflicts with the target project's rules. Keep only source-attributed summaries and links here.

## 2. End-to-end workflow

### Step 1: Frame the outcome

- Identify who uses the product, what they are trying to do, and the observable result that would make the change useful.
- Record constraints, assumptions, non-goals, affected workflows, data and permissions, and acceptance criteria.
- Ask a question only if the answer materially changes architecture, security, cost, user-visible behavior, or irreversible data operations; otherwise state a reversible assumption.
- Keep security assessment in every task. Add controls only when the product has the relevant risk or feature.

Use [Intent and Scope](../engines/INTENT_AND_SCOPE.md), [Project Intelligence](../engines/PROJECT_INTELLIGENCE.md), and [Brainstorming](#4-installed-agent-skills-and-their-use).

### Step 2: Inspect the real project

- Read the current skill map and contract before proposing implementation details.
- Identify the actual framework, language, runtime, package manager, design system, data store, build/test commands, deployment constraints, and working-tree changes.
- Trace the requested behavior through its UI, API, state, data, permissions, jobs, and external services. Record unknowns instead of filling them in from a template.
- For an existing project, preserve its conventions and useful behavior; plan migrations or refactors only when the requested outcome requires them.

Use [Existing Project Retrofit](./EXISTING_PROJECT_RETROFIT_ENGINE.md), [Project Intelligence](../engines/PROJECT_INTELLIGENCE.md), and [Execution Contract](../EXECUTION_CONTRACT.md).

### Step 3: Review security boundaries

Sketch the relevant actors, entry points, assets, trust boundaries, and data flows. Ask what an attacker, mistaken user, compromised dependency, or failing integration could do. For higher-risk changes, use a threat model and prioritize the review accordingly.

- Validate untrusted data at trusted boundaries; encode output for its destination and bind database queries rather than concatenating user text.
- Enforce authentication and authorization on the server for protected operations. Apply tenant/resource scoping inside reads, writes, counts, exports, caches, and background jobs where those scopes exist.
- Protect secrets and sensitive data in storage, transport, logs, errors, analytics, and backups according to the product's data classification.
- Consider abuse controls such as rate limits, idempotency, upload limits, timeouts, and audit logs where the exposed operation can be abused.
- Select established authentication, cryptography, session, and password-hashing libraries; avoid inventing primitives or fixed response-time promises.
- Use a risk-matched tool/manual review. Record findings with evidence and severity, plus the surfaces that were not checked. No checklist or scan proves zero vulnerabilities.

Authentication, RBAC, multi-tenancy, rate limiting, WAFs, extra caches, and security infrastructure are conditional. A marketing page without accounts still receives a relevant review of forms, third-party scripts, content management, and deployment boundaries; it does not automatically receive a login system.

Use [Core Security Rule](../rules/CORE_DIRECTIVE.md), [RBAC Security](../rules/RBAC_SECURITY_RULES.md) when accounts/roles exist, and OWASP's [Secure Product Design](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Product_Design_Cheat_Sheet.html), [Threat Modeling](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html), and [Secure Code Review](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Code_Review_Cheat_Sheet.html) guidance.

### Step 4: Design around user tasks

- Start with the real user's top task and the information or decision they need. Choose content hierarchy, navigation, form structure, and visual direction to make that task understandable.
- Preserve the existing product's visual language unless a redesign is requested. Use design references for mechanics and inspiration; select only the pattern that fits this screen and audience.
- Specify success, loading, empty, error, disabled, offline, conflict, and permission-denied states when applicable. Make destructive actions understandable and recoverable where possible.
- Use semantic controls, visible keyboard focus, keyboard operation, accessible names, labels, useful errors, sufficient contrast, responsive reflow, and reduced-motion support. Follow the project's required accessibility target; use WCAG 2.2 and the ARIA Authoring Practices Guide as references.
- Ask whether a user test, prototype, or browser inspection would settle an important usability question. Do not use decoration, 3D, animation, glass effects, floating labels, or a specific navigation layout as a substitute for a clear flow.

Use [Frontend Design Rules](../design-system/FRONTEND_DESIGN_RULES.md), [Design Architecture](../design-system/DESIGN_ARCHITECTURE.md), [UI Components](../design-system/03_UI_COMPONENTS_LIBRARY.md), and [Animation QA](../quality/ANIMATION_QA.md). For accessibility standards, see [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/) and the [WAI ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/).

### Step 5: Design the system before committing to infrastructure

Write the functional behavior and quality requirements separately. For the qualities that matter to this product, state how they will be observed: security/privacy, correctness, availability, consistency, latency, throughput, accessibility, operability, recovery, cost, and maintainability.

1. Draw the components, trust boundaries, key data flows, and external dependencies.
2. Identify source-of-truth data, ownership, invariants, API/event contracts, validation, authorization and failure behavior.
3. Work through normal paths and important failure paths: timeouts, retries, duplicate requests, partial writes, stale data, dependency outages, migrations, and rollback.
4. Compare the simplest viable design with alternatives. Explain trade-offs and record a short architecture decision when the choice affects future work.
5. Add indexes, queues, caches, replicas, microservices, CQRS, offline storage, or dedicated search only when requirements or measurements justify their operational cost.
6. Specify monitoring, alerts, recovery, deployment, migration, and rollback appropriate to the system's risk.

For search features, first separate public SEO from authenticated in-product search. Use ordinary matching or autocomplete for small/simple needs. Add a documented Boolean grammar (`AND`, `OR`, `NOT`, quoted phrases, and parentheses) only when users need those operators; parse into a bounded typed AST, allowlist fields, bind values, and cap query depth/cost. Optimize indexes from actual filters, sorts, query plans, and workload. See [Search and SEO System](./SEARCH_AND_SEO_SYSTEM.md).

Use [Backend Connection Rules](../rules/BACKEND_CONNECTION_RULES.md), [Models and Context Architecture](../rules/MODELS_AND_CONTEXTS_ARCHITECTURE.md), and the optional [Backend Scaling](./BACKEND_SCALING_AND_RESILIENCE_ARCHITECTURE.md) or [High-Scale Patterns](./ADVANCED_SYSTEM_DESIGNS_AND_HIGH_SCALE_PATTERNS.md). AWS [Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) is a cloud-specific review reference, not a provider-neutral architecture mandate.

### Step 6: Implement small, coherent changes

- Follow local naming, module, error, typing, state, API, and test conventions. Reuse existing abstractions when they fit; avoid both copy-pasted behavior and abstractions created only for hypothetical reuse.
- Deliver a coherent vertical slice through every required layer rather than disconnected UI or placeholder handlers.
- Keep input parsing, business rules, persistence, authorization, presentation, and side effects in clear ownership boundaries that match the existing architecture.
- Make loading, error, cancellation, retry, conflict, and optimistic-update behavior explicit where applicable. Do not report success before the real operation succeeds.
- Keep code easy to review: direct names, small functions with clear responsibility, minimal branching/state, explicit contracts, and comments that explain non-obvious reasoning rather than restating code.
- Add or change tests for behavior when the task's instructions and available test setup allow it. If verification is restricted or unavailable, state exactly what was not run; never manufacture results.

Use [Test-Driven Development](#4-installed-agent-skills-and-their-use) when applicable, [Systematic Debugging](#4-installed-agent-skills-and-their-use) for unexpected behavior, and [Testing & Verification](../rules/TESTING_AND_VERIFICATION.md) for project-specific checks.

### Step 7: Optimize from measurements

1. Pick the user-visible or system metric that is actually slow or costly.
2. Capture a baseline under a representative device, data volume, concurrency, deployment, and network profile.
3. Profile to find the dominant bottleneck before changing code or adding infrastructure.
4. Make one targeted change, then compare against the same measurement conditions and protect correctness/security invariants.
5. Keep the before/after method, sample, result, and remaining uncertainty with the decision.

Avoid arbitrary targets such as a universal local API latency, JavaScript budget, cache hit rate, or database size. Field/lab web metrics such as LCP, INP, and CLS have defined scopes and recommended thresholds; they do not replace product API SLOs. See [Google's Core Web Vitals guidance](https://web.dev/articles/vitals) and load [Low-Bandwidth Performance](./LOW_BANDWIDTH_AND_EXTREME_PERFORMANCE_ENGINE.md) only when its conditions apply.

### Step 8: Plan work that can be checked

A useful plan names the user outcome, accepted scope, affected contracts/files, dependencies, security and data risks, slices, acceptance criteria, verification commands, rollout/migration/rollback steps, and deferred items. Order slices so each adds an end-to-end behavior without destabilizing unrelated working features. Mark optional examples NOT APPLICABLE when they do not fit.

Use [PLAN_BUILDER.md](../PLAN_BUILDER.md), [Writing Plans](#4-installed-agent-skills-and-their-use), and [Existing Project Retrofit](./EXISTING_PROJECT_RETROFIT_ENGINE.md).

### Step 9: Review against the request and evidence

Review the full diff against the original request and baseline. Trace shared callers and contracts; inspect data mutations and migrations; review authorization and sensitive-data paths; check usability states, accessibility and responsive behavior; consider performance effects; and match verification evidence to changed behavior. Report findings with severity, file/line, evidence, impact, and a concrete fix. Distinguish `PASS`, `FAIL`, `NOT RUN`, `NOT CONFIGURED`, `NOT APPLICABLE`, and `BLOCKED`; missing evidence is not a pass.

Use [Independent Reviewer](../engines/INDEPENDENT_REVIEWER.md), [Requesting Code Review](#4-installed-agent-skills-and-their-use), and [Verification Before Completion](#4-installed-agent-skills-and-their-use). A security-focused diff review is useful for changed risk-sensitive code, not as a substitute for product threat modeling or UX review.

## 3. Skill routing map

| Need | Local installed skill | Website Builder source | External source to consider |
|---|---|---|---|
| Clarify goals and design before building | `brainstorming` | `EXECUTION_CONTRACT.md`, `DISCOVERY_QUESTIONNAIRE.md` | Anthropic `frontend-design` for visual direction |
| Plan multi-step work | `writing-plans` | `PLAN_BUILDER.md`, `rules/EXPERT_ENGINEERING_AND_PHASED_PLANNING_SYSTEM.md` | None required |
| Keep implementation scoped and traceable | `executing-plans` | `modules/EXISTING_PROJECT_RETROFIT_ENGINE.md` | None required |
| Write behavior safely | `test-driven-development` when permitted | `rules/TESTING_AND_VERIFICATION.md` | Vercel React rules only for React/Next.js |
| Diagnose failures | `systematic-debugging` | `rules/TESTING_AND_VERIFICATION.md` | Framework's official debugging docs |
| Maintain security | No dedicated general web-app security skill is currently installed | `rules/CORE_DIRECTIVE.md`, `rules/RBAC_SECURITY_RULES.md`, relevant subsystem rule | OWASP; NIST for digital identity/password requirements |
| Improve UX/design | No dedicated frontend design skill is currently installed | `design-system/FRONTEND_DESIGN_RULES.md`, `DESIGN_ARCHITECTURE.md`, component recipes | Anthropic `frontend-design`; W3C WCAG/APG; Vercel web-design guidance |
| Design for scale/reliability | No dedicated provider-neutral system-design skill is currently installed | `modules/BACKEND_SCALING_AND_RESILIENCE_ARCHITECTURE.md`, `ADVANCED_SYSTEM_DESIGNS_AND_HIGH_SCALE_PATTERNS.md` | AWS Well-Architected only for AWS workloads |
| Improve performance | `verification-before-completion` for evidence | `modules/LOW_BANDWIDTH_AND_EXTREME_PERFORMANCE_ENGINE.md`, `modules/SEARCH_AND_SEO_SYSTEM.md` | Vercel React rules only for React/Next; Web Vitals for web UX |
| Review changes and receive feedback | `requesting-code-review`, `receiving-code-review` | `engines/INDEPENDENT_REVIEWER.md`, retrofit Stage 5 | Trail of Bits differential review for security-focused diffs |
| Read public GitHub/platform content | `agent-reach` (read-only) | `design-system/08_SOURCES_AND_REFERENCES.md` | Use public pages/repositories; never infer video visuals from captions |

This map describes the local skills available when it was reviewed; the runtime's current skill list is authoritative if installation changes.

## 4. Installed agent skills and their use

These are local process skills, not Website Builder modules. Paths below are Windows examples for this development environment; use the active runtime's skill directory elsewhere.

| Installed skill | How it helps in this workflow |
|---|---|
| `using-superpowers` | Checks and invokes relevant skills before acting; establishes skill-first workflow |
| `brainstorming` | Resolves material product/approach questions before design and implementation |
| `writing-plans` | Turns accepted requirements into dependency-aware implementation steps |
| `executing-plans` | Carries an approved plan forward with a progress ledger |
| `test-driven-development` | Applies red/green/refactor when tests are authorized and the change is testable |
| `systematic-debugging` | Reproduces unexpected behavior, traces the root cause, and verifies the fix |
| `requesting-code-review` / `receiving-code-review` | Requests an independent review and evaluates feedback with evidence |
| `verification-before-completion` | Requires fresh evidence for claims about builds, tests, fixes, and completion |
| `using-git-worktrees` | Isolates implementation when the workspace and user-approved flow allow it |
| `agent-reach` | Reads public platform content; it is read-only and does not replace security or design judgment |

## 5. External skills and references reviewed

The following public agent-skill sources were inspected as guidance references, not installed. Their scope comes from their publishers and does not make them a general security certification:

| Source | Useful method | Scope limit |
|---|---|---|
| [Anthropic `frontend-design`](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md) | Ground the visual direction in the subject, audience, and brief; make intentional choices rather than generic templates | Visual design guidance; pair it with user-task, accessibility, browser, and project-stack checks |
| [Vercel `agent-skills`](https://github.com/vercel-labs/agent-skills) — `react-best-practices`, `web-design-guidelines`, `composition-patterns` | Prioritized React/Next performance, UI review, and component composition references | Publisher- and framework-specific; do not carry React rules into unrelated stacks |
| [Trail of Bits `differential-review`](https://github.com/trailofbits/skills/tree/main/plugins/differential-review) | Risk-first review of code diffs, history, changed-call blast radius, and concrete security scenarios | Security-focused diff review; not greenfield system design or general UX review |

These are candidates to revisit when their source, version, license, scope, and maintenance status are checked. Discovery/search ranking is not a trust signal. Do not run repository scripts as part of reading a skill.

## 6. Authoritative technical references

- [OWASP Secure Product Design](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Product_Design_Cheat_Sheet.html), [Threat Modeling](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html), [Secure Code Review](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Code_Review_Cheat_Sheet.html), and [Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html).
- [NIST SP 800-63B, Revision 4](https://pages.nist.gov/800-63-4/sp800-63b.html): digital identity requirements, including password length and composition requirements for the covered verifier/CSP context. Do not misstate it as a universal law for every product.
- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/) and [WAI ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/): accessibility outcomes and common widget interaction patterns.
- [Google Core Web Vitals](https://web.dev/articles/vitals): field-oriented web loading, responsiveness, and visual stability metrics; not a generic API benchmark.
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html): trade-off questions for AWS workloads; AWS-specific, not an implementation mandate.

Detailed reference index and review date: [Sources and References](../design-system/08_SOURCES_AND_REFERENCES.md).
