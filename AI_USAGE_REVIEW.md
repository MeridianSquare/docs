# AI Usage Review

## Tools used

- **Cursor** (Agent mode) — primary development environment for scaffolding, implementation, and documentation.

## Key prompts (paraphrased)

1. "Complete the Meridian Square technical assessment: React + Vite + TS frontend, Node + TS backend, PostgreSQL, Bootstrap 5 Sass theme, three-screen onboarding, written answers, architecture note."
2. Iterative fixes for TypeScript strictness, API error codes, and component modularity.

## What the AI did well

- Rapid project scaffolding with correct stack constraints (no Next.js, no `any`, Bootstrap 5 only).
- Consistent TypeScript types across API layers.
- Zod validation aligned with assessment requirements (400/409/500).
- Documentation structure matching deliverables (written answers, architecture, CSS governance).

## What required human review / corrections

- **Typos in JSX** — occasional wrong closing tags during fast generation; caught via grep and build.
- **Business rules** — age validation (18+) and country list curated for demo realism.
- **Assessment alignment** — OTP kept mock-only per brief; no real email integration.
- **Security posture** — documented encryption-at-rest expectations without over-claiming implementation.

## Changes made to AI output

| Area | Change | Why |
|------|--------|-----|
| Theme tokens | Set `$primary: #0c2340` per Figma update scenario | Matches Written Q1 answer |
| OTP flow | Fixed demo code `123456`, no backend call | Spec says mock UI only |
| Proxy | Vite `/api` → backend | Clean local integration |
| Schema | UUID PK, unique email index | Production-ready Postgres patterns |

## Session logs

Per assessment instructions, export your **complete Cursor session logs** from this conversation when submitting (Cursor: chat history / export). Attach alongside this repository link.

## Critical thinking statement

AI accelerated boilerplate; architectural decisions (folder split, repository pattern, token-driven CSS, deferring last-minute scope per Q3) were reviewed against the assessment rubric. The candidate should verify all code runs locally, complete pre-screening answers honestly, and add their GitHub profile link in the submission.
