# Part 1 — Written Answers

## Question 1 — CSS Architecture

**How do you make this change?**

In a Bootstrap 5 + Sass architecture, primary button color is driven by the `$primary` theme variable — not hard-coded in 47 components. Components should use semantic classes (`btn-primary`, `text-primary`, `bg-primary`) or Bootstrap CSS variables (`var(--bs-primary)`), so a brand update is a **single token change** in the theme entry file.

**Exact configuration change** (`src/styles/_variables.scss` or equivalent theme file loaded *before* Bootstrap):

```scss
// Brand update: Figma primary #1A5276 → #0C2340
$primary: #0c2340;

// Optional: keep old primary as secondary for gradual migration
$secondary: #1a5276;

@import "bootstrap/scss/bootstrap";
```

If components incorrectly used raw hex values, run a one-time audit (`rg '#1A5276'`) and replace with `$primary` or `var(--bs-primary)` — that is tech debt, not part of the normal change path.

**QA estimate**

| Activity | Time |
|----------|------|
| Update Sass variable + rebuild CSS | 15 min |
| Visual regression on key flows (auth, onboarding, dashboards) | 45 min |
| Cross-browser spot check (Chrome, Safari, mobile) | 30 min |
| Design sign-off with PM/design | 30 min |
| **Total** | **~2 hours** |

No edits to 47 component files are required when the design system is governed correctly.

---

## Question 2 — Full-Stack TypeScript

### PostgreSQL schema

```sql
CREATE TABLE investors (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  full_name     VARCHAR(200) NOT NULL,
  email         VARCHAR(320) NOT NULL,
  date_of_birth DATE NOT NULL,
  country       VARCHAR(100) NOT NULL,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  CONSTRAINT investors_email_unique UNIQUE (email),
  CONSTRAINT investors_dob_valid CHECK (date_of_birth <= CURRENT_DATE)
);

CREATE INDEX idx_investors_email ON investors (email);
```

Production note: PII columns would be encrypted at rest (RDS encryption, column-level encryption, or application-layer envelope encryption) and all traffic over TLS.

### Node.js endpoint handler

See implementation: `backend/src/routes/investors.ts`, `backend/src/validation/investorSchema.ts`, `backend/src/repositories/investorRepository.ts`.

**Request / response types:**

```typescript
interface CreateInvestorRequest {
  fullName: string;
  email: string;
  dateOfBirth: string; // YYYY-MM-DD
  country: string;
}

interface Investor {
  id: string;
  fullName: string;
  email: string;
  dateOfBirth: string;
  country: string;
  createdAt: string;
}

interface CreateInvestorResponse {
  investor: Investor;
}
```

Validation uses **Zod**; duplicate email returns **409**; validation failures return **400** with detail messages.

---

## Question 3 — Engineering Judgment

**Decision:** I would **not** merge the new field into the current release without explicit scope trade-off approval.

**Communication to PM (same day):**

> "Adding this field touches DB migration, API contract, form UI, and full regression — that's roughly 1–1.5 days of dev plus QA, and we have one dev day left with a hard deadline in three days. I can do one of three options:
>
> 1. **Ship on time** — defer the field to the next sprint (recommended).
> 2. **Swap scope** — we drop an equivalent-sized item from this release to make room.
> 3. **Accept risk** — implement without full regression; requires your written sign-off and eng lead approval.
>
> Which outcome matters more: date or this field?"

**To engineering lead:** Flag migration risk, rollback plan, and test matrix impact.

**Rationale:** A last-minute schema + API + UI change under time pressure is a common source of production incidents (especially on regulated/financial platforms). Protecting the release date with a documented follow-up ticket is usually the correct default; the PM chooses risk explicitly if the field is truly blocking.
