# Frontend Technical Design Doc — `<Feature Name>`

| | |
|---|---|
| **Author** | |
| **Status** | Draft / In Review / Approved / Implemented |
| **PRD / Ticket** | link |
| **Figma** | link |
| **Backend design doc** | link |

---

## 1. Overview

**Problem:** 2–3 sentences on what user problem this solves.

**Solution summary:** 3–5 sentences on the approach. Someone should be able to read only this and know roughly what is being built.

**In scope**
- …

**Out of scope** (explicit, so it doesn't creep in later)
- …

---

## 2. Prerequisites

Things that must exist before FE work can start or ship.

| Prerequisite | Owner | Status | Blocking? |
|---|---|---|---|
| `POST /v1/orders` available in staging | BE team | In progress | Yes |
| Feature flag `new_checkout` created | Platform | Done | Yes |

Also note: third-party SDKs, env vars, new npm deps.

---

## 3. Screen Inventory

One row per screen, details later.

| # | Screen | Route | Entry points | Auth | New / Modified |
|---|---|---|---|---|---|
| S1 | Order list | `/orders` | Nav sidebar, deep link | Yes | New |
| S2 | Order detail | `/orders/:id` | S1 row click, email link | Yes | New |
| S3 | Create order | `/orders/new` | S1 "New" button | role=`admin` | New |

### Navigation flow

```
S1 Order list
 ├─ row click ──► S2 Order detail
 └─ "New order" ──► S3 Create order
                     ├─ success ──► S4 Confirmation
                     └─ failure ──► stay on S3, show errors
```

---

## 4. Screen Specs

> Repeat per screen.

### S3 — Create Order

**Purpose:** one sentence.

**Components**

| Component | New or reused | Notes |
|---|---|---|
| `CustomerPicker` | New | Async search, debounced 300ms |
| `Button` | Reused | Submit disabled while pending |

**Data needed on load**
- Product catalog → `GET /v1/products` (on mount, cached 5 min)

**States**

| State | Trigger | UI |
|---|---|---|
| Loading | Initial fetch | Skeleton |
| Ready | Data resolved | Editable form |
| Empty | No data | Empty state + CTA |
| Submitting | Submit clicked | Spinner, inputs disabled |
| Field error | Client validation failed | Inline message under field |
| Global error | API 4xx/5xx | Banner, form stays filled |
| Success | API 201 | Redirect |

**User actions**

| Action | Result |
|---|---|
| Submit | Validate → call API → redirect or show error |
| Cancel / back | If form dirty, confirm dialog |

---

## 5. API Contracts

> One block per endpoint the frontend calls.

### `POST /v1/orders` — Create order

**Called from:** S3, on submit
**Auth:** Bearer token, scope `orders:write`
**Idempotency:** `Idempotency-Key: <uuid>`, generated once per form session

**Request**

```jsonc
{
  "customerId": "cus_123",       // required
  "items": [                     // required, min 1
    { "productId": "prd_9", "quantity": 2 }
  ]
}
```

**Success — `201`**

```jsonc
{ "id": "ord_456", "status": "pending" }
```

FE handling: invalidate list cache, navigate to detail.

**Failure**

| Status | Code | FE behaviour |
|---|---|---|
| 400 | `VALIDATION_ERROR` with `fields[]` | Map to inline field errors |
| 401 | `TOKEN_EXPIRED` | Silent refresh, retry once, else login |
| 403 | `FORBIDDEN` | Full-page "no access" state |
| 409 | `DUPLICATE_ORDER` | Banner + link to existing |
| 429 | — | Disable submit for `Retry-After` seconds |
| 5xx / network | — | Banner with Retry, form preserved |

**Timeout:** 10s. **Retry:** none on 4xx; 1 retry with backoff on 5xx for idempotent calls only.

### Endpoint summary

| Screen | Method | Path | When | Cache |
|---|---|---|---|---|
| S1 | GET | `/v1/orders?page=` | Mount, filter change | 30s stale |
| S3 | POST | `/v1/orders` | Submit | Invalidates `orders` |

---

## 6. Validations

| Field | Rule | When checked | Message |
|---|---|---|---|
| Customer | Required | On submit | "Select a customer" |
| Quantity | Integer, 1–99 | On blur + submit | "Enter a quantity between 1 and 99" |

**Rules**
- Client validation is UX convenience; the server is source of truth — always handle server `400 VALIDATION_ERROR` too.
- Validate on blur per field, on submit for the whole form. Not on first keystroke.
- On submit failure, focus the first invalid field.

---

## 7. State Management & Data Flow

- **Server state:** `<React Query / SWR / Pinia colada>` — keys, stale time, invalidation rules
- **Form state:** `<React Hook Form / VeeValidate>` — schema via `<zod / yup>`
- **Global client state:** only what truly needs to be global (auth session, feature flags, toasts)
- **URL state:** filters, pagination, tabs live in query params so links are shareable

---

## 8. Non-Functional Requirements

| Area | Requirement |
|---|---|
| Performance | LCP < 2.5s; bundle delta < 50KB gzipped; virtualize long lists |
| Accessibility | Keyboard-navigable, labelled inputs, sensible focus handling |
| Responsive | Breakpoints: 360 / 768 / 1024 / 1440 |
| i18n | All strings via translation keys, no concatenated sentences |
| Security | Token not in localStorage; no raw HTML injection of user input |

---

## 9. Analytics

| Event | Trigger | Properties |
|---|---|---|
| `order_create_submitted` | Submit clicked | `itemCount` |
| `order_create_failed` | API error | `errorCode`, `status` |
| `order_create_succeeded` | 201 received | `orderId` |

---

## 10. Testing

- **Unit:** validation schema, formatters, error-code → message mapping
- **Integration (mocked API):** happy path, 400 field mapping, 5xx retry
- **E2E:** end-to-end happy path on staging + permission-denied path
- **Manual:** offline submit, slow network, browser back after success, double-click submit

---

## 11. Rollout

- Feature flag: name, default off
- Phases: internal → % rollout → 100%
- Rollback: flip flag off
- Monitoring: error rate on key endpoint, submit→success funnel

---

## 12. Risks & Open Questions

| # | Question / risk | Owner | Status |
|---|---|---|---|
| 1 | Is `Idempotency-Key` supported by BE? | @be-lead | Open |

---

## 13. Task Breakdown

| Task | Est. | Depends on |
|---|---|---|
| Route + layout scaffolding | 0.5d | — |
| API client + error mapping | 1d | BE staging ready |
| Validation + form wiring | 1d | — |
| Tests | 1d | All above |
