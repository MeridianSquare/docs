# CSS Governance Plan

## Bootstrap theme structure

The platform uses **one Sass entry file** — `frontend/src/styles/theme.scss` — imported once from `main.tsx`. Bootstrap variables are overridden **before** the Bootstrap import:

```scss
$primary: #0c2340;
$secondary: #1a5276;
@import "bootstrap/scss/bootstrap";
```

Platform-specific classes use the `ms-` prefix (`ms-brand-header`, `ms-card`, `ms-step-active`) and only compose Bootstrap utilities or reference Sass tokens (`$primary`), never ad-hoc hex values in components.

## Preventing CSS drift

1. **Token-first styling** — All brand colors, radii, and typography come from Sass variables that map to Bootstrap’s generated CSS custom properties (`--bs-primary`, etc.).
2. **No inline styles or random hex in TSX** — ESLint/stylelint rules can fail CI on `#` color literals outside `theme.scss`.
3. **Component API** — Buttons use `btn-primary`; alerts use `alert-*`; custom UI goes through shared components (`PrimaryButton`, `FormField`) so changes stay centralized.
4. **PR checklist** — Designers review Storybook or staging URLs; engineers confirm no new global CSS files were added without design-system review.
5. **Documentation** — Figma tokens map 1:1 to Sass variable names in a living table (e.g. `color.primary` → `$primary`).

As the team grows, extract `@meridian/design-tokens` (Sass + JSON) consumed by web and any future React Native admin apps.

## White-label theming

For multiple clients (UAE vs US white-label):

- Store per-tenant theme overrides in the database or config service (`primary`, `logoUrl`, `fontFamily`).
- Build step or runtime injection generates a tenant-specific `_variables.scss` fragment, or sets CSS variables on `:root[data-tenant="acme"]`.
- Never fork component code per client — only token values change.
- Use Bootstrap’s `data-bs-theme` where dark/light variants are required.

Example runtime override:

```scss
:root[data-tenant="partner-a"] {
  --bs-primary: #0c2340;
}
```

All 47+ components that rely on `btn-primary` automatically pick up the tenant brand without code changes.

## Import discipline

- **One global import** in `main.tsx`.
- No per-component `@import 'bootstrap/...'` — avoids duplicate CSS and bundle bloat.
- Vite compiles Sass; production build minifies and hashes assets for CDN caching on AWS.

This approach keeps the Figma → production pipeline a single-variable change (as in Written Question 1) while supporting multi-tenant branding at scale.
