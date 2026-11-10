# Role-Based Access Control (RBAC) & Security Rules

> **PURPOSE**: Provides an example role model and action-level authorization patterns for products that actually need accounts, roles, or multiple tenants. It is not a default role hierarchy for every website.

> **Applicability:** Start with the [Engineering Excellence Playbook](../modules/ENGINEERING_EXCELLENCE_PLAYBOOK.md) and assess the real product boundary. Choose roles and permissions from product responsibilities. A UI permission gate only improves presentation; the trusted server must enforce access for protected operations. Do not grant access to system secrets merely as a fallback for a missing role.

---

## 👑 1. The Separation of Powers: Developer vs. Owner

A common vulnerability in SaaS and client applications is ambiguous role boundaries between the Technical Developer and the Business Owner. This rule establishes a strict **Dual-Protection Model**:

```
                       ┌────────────────────────────────────────┐
                       │        EXAMPLE ROLE SEPARATION         │
                       └───────────────────┬────────────────────┘
                                           │
                ┌──────────────────────────┴──────────────────────────┐
                ▼                                                     ▼
┌─────────────────────────────────┐                 ┌─────────────────────────────────┐
│         DEVELOPER ROLE          │                 │           OWNER ROLE            │
│       (Platform Sovereign)      │                 │       (Business Sovereign)      │
├─────────────────────────────────┤                 ├─────────────────────────────────┤
│ • Manages server & infra        │                 │ • Owns all commercial data      │
│ • Registers & provisions tenants│                 │ • Controls staff permissions    │
│ • Runs DB indexes & logs        │                 │ • Manages revenue, prices & bank│
│ • Configures developer safeguards│                │ • Full authority over operations│
├─────────────────────────────────┤                 ├─────────────────────────────────┤
│ ❌ CANNOT modify Owner data     │                 │ ❌ CANNOT access server console │
│ ❌ CANNOT lock out the Owner    │                 │ ❌ CANNOT tamper with developer │
│ ❌ CANNOT alter business pricing│                 │    licensing / safeguard modules│
└─────────────────────────────────┘                 └─────────────────────────────────┘
```

### Protection Invariants:
1. **Owner Immutability**: The Developer cannot demote, delete, or revoke the business access of an Owner via business portals.
2. **Infrastructure Isolation & System Settings Delegation**:
   - By default, Developer manages infrastructure and System Settings (SMTP, WhatsApp, Storage, AI keys, Feature Flags).
   - The Developer can explicitly delegate System Settings to the Owner via configuration.
   - **Fallback policy (when applicable)**: If a product has no separate Developer role, explicitly assign infrastructure settings to an authorized operator. Scope secrets and privileged operations separately; do not automatically expose every system credential to an Owner or Main User role.
3. **Owner Business Safeguards**: The Owner cannot view Developer system logs or tamper with developer licensing / safeguard modules.

---

## 👥 2. Complete Role Hierarchy

| Role | Scope | Default Permissions | Protected From Demotion By |
| :--- | :--- | :--- | :--- |
| **Developer** | Entire Platform / Multi-Tenant | System config, Tenant registration, Health logs, System Settings, Feature Flags | System Level |
| **Owner** | Specific Company / Tenant | Full business access, Billing, Staff management, Normal Settings *(system settings only through explicit, scoped delegation)* | Developer & Staff |
| **Admin** | Specific Company / Tenant | Daily management, Staff assignments, Inventory, Normal Settings | Staff |
| **Staff / Employee**| Assigned Tasks | Order processing, Customer support, Status updates, Personal Settings | Admins |
| **Customer** | Own Account Only | Place orders, View own profile & invoices, Personal Profile Settings | Everyone |

---

## 🎯 3. Action-Level Granular Permissions (Button & API Level)

Never rely solely on page-level routing. Access control must be enforced at both the **UI Button/Component level** and the **Backend API level**.

### Permission Key Format: `<resource>:<action>`
Examples:
- `orders:view`
- `orders:create`
- `orders:edit`
- `orders:delete`
- `orders:override_price`
- `staff:invite`
- `billing:view`
- `settings:view_normal`
- `settings:edit_normal`
- `settings:view_system`
- `settings:edit_system`
- `features:manage`
- `chat:access`
- `chat:assign_staff`
- `chat:delete_everyone`
- `ai:copilot_access`
- `ai:action_execution`
- `ai:cms_builder`
- `enquiries:view`
- `enquiries:reply`
- `enquiries:edit`
- `enquiries:assign`
- `enquiries:convert`
- `enquiries:delete`
- `newsletter:view`
- `newsletter:compose`
- `newsletter:send`
- `newsletter:subscribers_manage`
- `blogs:view`
- `blogs:create`
- `blogs:edit`
- `blogs:publish`
- `blogs:delete`

### Example Permission Matrix:
| Permission Key | Developer | Owner | Admin | Staff | Customer |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `orders:view` | ✅ | ✅ | ✅ | ✅ | ✅ (Own Only) |
| `orders:create` | ❌ | ✅ | ✅ | ✅ | ✅ (Self) |
| `orders:edit` | ❌ | ✅ | ✅ | ✅ | ❌ |
| `orders:delete` | ❌ | ✅ | ✅ | ❌ *(Hidden)* | ❌ |
| `orders:override_price` | ❌ | ✅ | ❌ | ❌ | ❌ |
| `tenant:register` | ✅ | ❌ | ❌ | ❌ | ❌ |
| `billing:view_owner` | ❌ | ✅ | ❌ | ❌ | ❌ |
| `settings:view_normal` | ✅ | ✅ | ✅ | ✅ | ✅ (Own Only) |
| `settings:edit_normal` | ✅ | ✅ | ✅ | ✅ | ✅ (Own Only) |
| `settings:view_system` | ✅ | ⚡ *(Delegatable)* | ❌ | ❌ | ❌ |
| `settings:edit_system` | ✅ | ⚡ *(Delegatable)* | ❌ | ❌ | ❌ |
| `features:manage` | ✅ | ⚡ *(If no Dev)* | ❌ | ❌ | ❌ |
| `chat:access` | ✅ | ✅ | ✅ | ⚡ *(Owner Delegated)* | ✅ (Portal) |
| `chat:assign_staff` | ✅ | ✅ | ✅ | ❌ | ❌ |
| `chat:delete_everyone` | ✅ | ✅ | ⚡ *(Owner Delegated)* | ❌ | ❌ |
| `ai:copilot_access` | ✅ | ✅ | ✅ | ⚡ *(Owner Delegated)* | ❌ |
| `ai:action_execution` | ✅ | ✅ | ✅ | ⚡ *(Scoped to perms)* | ❌ |
| `ai:cms_builder` | ✅ | ✅ | ⚡ *(Owner Delegated)* | ❌ | ❌ |
| `enquiries:view` | ✅ | ✅ | ✅ | ⚡ *(Assigned Only)* | ❌ |
| `enquiries:reply` | ✅ | ✅ | ✅ | ⚡ *(Assigned Only)* | ❌ |
| `enquiries:edit` | ✅ | ✅ | ✅ | ⚡ *(Assigned Only)* | ❌ |
| `enquiries:assign` | ✅ | ✅ | ✅ | ❌ | ❌ |
| `enquiries:convert` | ✅ | ✅ | ✅ | ⚡ *(Owner Delegated)* | ❌ |
| `enquiries:delete` | ✅ | ✅ | ✅ | ❌ | ❌ |
| `newsletter:view` | ✅ | ✅ | ✅ | ⚡ *(Owner Delegated)* | ❌ |
| `newsletter:compose` | ✅ | ✅ | ✅ | ⚡ *(Owner Delegated)* | ❌ |
| `newsletter:send` | ✅ | ✅ | ✅ | ❌ | ❌ |
| `newsletter:subscribers_manage` | ✅ | ✅ | ✅ | ⚡ *(Owner Delegated)* | ❌ |
| `blogs:view` | ✅ | ✅ | ✅ | ⚡ *(Assigned Staff)* | ❌ |
| `blogs:create` | ✅ | ✅ | ✅ | ⚡ *(Assigned Staff)* | ❌ |
| `blogs:edit` | ✅ | ✅ | ✅ | ⚡ *(Assigned Staff)* | ❌ |
| `blogs:publish` | ✅ | ✅ | ✅ | ❌ | ❌ |
| `blogs:delete` | ✅ | ✅ | ✅ | ❌ | ❌ |

*(Note: If no Developer role exists, `settings:view_system`, `settings:edit_system`, and `features:manage` are automatically assigned ✅ to Owner / Main User. Chat, AI Copilot, Enquiries, Newsletter, and Blog permissions are assigned by the Owner to designated Staff roles; action execution is strictly mirrored to the user's underlying entity permissions).*

---

## 💻 4. Code Implementation Standards

### 4.1 Frontend Permission Gate Component (`PermissionGate.tsx`)
```tsx
"use client";

import React from "react";
import { useRBAC } from "@/hooks/useRBAC";

interface PermissionGateProps {
  permission: string;
  fallback?: React.ReactNode;
  children: React.ReactNode;
}

export const PermissionGate: React.FC<PermissionGateProps> = ({
  permission,
  fallback = null,
  children,
}) => {
  const { hasPermission } = useRBAC();

  if (!hasPermission(permission)) {
    return <>{fallback}</>;
  }

  return <>{children}</>;
};

// Usage Example inside Order Table:
// <PermissionGate permission="orders:delete">
//   <button id="delete-order-btn" onClick={() => deleteOrder(order.id)}>Delete</button>
// </PermissionGate>
```

### 4.2 Backend Enforcement Middleware (FastAPI Example)
```python
from fastapi import Depends, HTTPException, status
from app.core.security import get_current_user

def require_permission(required_perm: str):
    def dependency(current_user = Depends(get_current_user)):
        if required_perm not in current_user.permissions:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Forbidden: Missing '{required_perm}' permission."
            )
        return current_user
    return dependency

# Usage in Router:
@router.delete("/orders/{order_id}")
def delete_order(order_id: str, user = Depends(require_permission("orders:delete"))):
    return order_service.delete(order_id)
```

---

## 🛡️ 5. Authentication Security, Anti-Enumeration & Abuse Controls

Cross-referenced with [`modules/AUTH_AND_FACELOCK.md`](../modules/AUTH_AND_FACELOCK.md).

### 5.1 Strict Anti-Enumeration Principle
For account lookup, login, recovery, or registration flows where account enumeration creates a product risk, use responses that do not reveal whether the account exists through the message, status, response shape, or an easy-to-measure timing difference. A generic login response such as `"Invalid email or password"` is one established pattern. The signup and OTP workflow is product-specific; do not require sending an OTP to every address as a universal rule.

### 5.2 Response timing and automated abuse
Generic responses reduce direct account-disclosure signals, but they do not guarantee identical timing or prevent every side channel. Use the selected authentication provider's documented protections; add suitable constant-work behavior only when the implementation and threat model justify it. Measure differences in the target environment, avoid hard-coded dummy credentials or hashes, and do not claim exact equal response time. Add risk-based throttling and monitoring that avoid creating an easy permanent account-lockout denial of service.

### 5.3 Dynamic Environment-Driven Rate Limiting
When authentication or public submissions exist, consider configurable throttling and abuse detection for the exposed operations. Select limits from product volume, threat model, provider capability, user impact, and deployment topology; the following names and values are examples, not universal thresholds:

```env
# .env.example
RATE_LIMIT_LOGIN_PER_MIN=5
RATE_LIMIT_SIGNUP_PER_MIN=5
RATE_LIMIT_OTP_VERIFY_PER_MIN=5
RATE_LIMIT_GLOBAL_PER_MIN=60
```
- Return a suitable throttling response, such as HTTP 429 with `Retry-After`, when it is safe and supported by the application's contract.

### 5.4 Password policy when the product accepts passwords
Do not require mixtures of uppercase, lowercase, numbers, and symbols as a universal security rule. Follow the applicable compliance and assurance baseline. NIST SP 800-63B Revision 4 requires a minimum length of 15 characters for single-factor passwords and permits a minimum of 8 when the password is used only as part of multi-factor authentication; for covered verifiers it recommends allowing maximum lengths of at least 64 characters and prohibits other composition rules. OWASP likewise advises against composition rules.

- Permit long passphrases, spaces, and broad character sets; avoid silent truncation. When applying the NIST SP 800-63B baseline, allow a maximum length of at least 64 characters; choose any higher cap and request-body limit from implementation constraints.
- Check a new password against a list of commonly used, expected, or compromised values, with clear guidance when it is rejected.
- Avoid arbitrary periodic password changes; require a change when evidence of compromise or the applicable policy warrants it.
- Store passwords only with an established adaptive password-hashing library and parameters maintained for the chosen stack. Never store or log plaintext passwords.
- Use MFA, passkeys, recovery, session controls, throttling, and risk checks when they fit the product and assurance need.

References: [NIST SP 800-63B Revision 4](https://pages.nist.gov/800-63-4/sp800-63b.html), [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html), and [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html).

---

## 🚦 6. Edge Proxy Route Protection, Interception Toasts & Session Cache Invalidation

Cross-referenced with [`modules/ROUTE_PROXY_AND_PROTECTION_SYSTEM.md`](../modules/ROUTE_PROXY_AND_PROTECTION_SYSTEM.md).

### 6.1 Dual-Shield Route Proxy Enforcement
- **Network Edge Proxy (`middleware.ts`)**: Evaluates user session token, role claims, and feature flags before rendering any page.
- **Client Route Guard (`RouteGuard.tsx`)**: Intercepts client-side SPA navigations before DOM transitions to prevent unrendered flashes.

### 6.2 The Interception Toast Notification Mandate ("Aap Is Page Pe Nahi Ja Sakte Hain")
- Unauthorized users navigating to protected routes (e.g. Staff attempting to enter `/settings/system` or `/finance`) **MUST NOT be silently redirected**.
- The system must dispatch a short-lived flash cookie (`x-flash-error: access_denied`) during redirect.
- The destination landing view automatically triggers an animated error toast:  
  **`"⛔ Aap is page pe nahi ja sakte hain!"`** (Access Denied: You do not have permission to view this section).

### 6.3 Mandatory Login & Logout Proxy Cache Invalidation
- **On Every Login**:
  1. Invalidate stale client and proxy session cache.
  2. Mint fresh session cookie with updated roles, action permissions, and tenant ID.
  3. Recompute allowed vs protected routes whitelist.
  4. Perform intelligent role-based redirection to the appropriate portal.
- **On Every Logout**:
  1. Immediately expire session cookies (`Max-Age=0`).
  2. Wipe client TanStack Query cache (`queryClient.clear()`) and auth state.
  3. Reset Edge Proxy to public-only mode.
  4. Enforce `Cache-Control: no-store, no-cache, must-revalidate` so browser Back-button navigation cannot expose cached protected screens.

---

## 🏢 7. Multi-Tenant Data Scoping, Staff-Client Attribution & Zero-Leak UI Elimination Law

Cross-referenced with master specification [`modules/RBAC_SYSTEM.md`](../modules/RBAC_SYSTEM.md).

### 7.1 Staff-Client Attribution & Data Scoping
When a staff member brings or onboards a client/customer into the company:
1. **Document Ownership Attribution**: The client record stamps `createdBy: staffUser._id`, `assignedStaffId: staffUser._id`, and optional `referralStaffId`.
2. **Autonomous Scoping (`OWN_ONLY`)**: Staff members with `OWN_ONLY` scope seamlessly view, manage, and create orders for their own clients. Records belonging to other staff members remain strictly invisible in both the UI and database queries.
3. **Data Scope Taxonomy**: The Owner can assign 5 row-level visibility tiers:
   - `OWNER_ONLY`: Records created directly by the company Owner.
   - `OWN_ONLY`: Records created by or assigned to the authenticated user.
   - `ALL_USERS`: All records in the company.
   - `SELECTED_ROLES`: Records created by users of specific selected roles in this company.
   - `SELECTED_USERS`: Records created by or assigned to specific individual staff members in this company.
4. **Tenant Isolation Guarantee**: All role and user picker dropdowns in the Owner's permission configuration must strictly execute queries filtered by `companyId == currentTenant.id`.

### 7.2 The Zero-Leak UI Elimination Law
1. **Navigation Links**: If a page is disabled for a role, its navigation item is **completely stripped** from sidebars, mobile bottom navigation, and search command palettes.
2. **Action Buttons**: If an action button (Delete, Edit, Create, Export PDF, WhatsApp) is disallowed for a role or record, `<ActionGuard />` returns `null`.
   - **Strict Ban**: Disallowed buttons must **never** be rendered disabled, greyed-out, or visually hidden with CSS opacity. If an action is forbidden, it does not exist in the DOM.

### 7.3 Permission-Save Feedback
- A task-specific animation such as `save_vault_lock` is optional; use it only if it fits the product's visual language and improves feedback.
- Show success only after the server confirms the permission update. Motion must not delay the result, block further interaction unnecessarily, or serve as the only status signal. Respect reduced-motion preferences and expose status accessibly.



