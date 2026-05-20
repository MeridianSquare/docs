# Architecture Note

## Overview

This submission implements Phase 1 investor onboarding as a small full-stack system: a React + Vite frontend, an Express + TypeScript API, and PostgreSQL for persistence. The goal is end-to-end ownership — UI, API contract, validation, and schema — with clear boundaries so the codebase can grow into a regulated multi-tenant platform.

## Structure and reasoning

The repository is split into `frontend/` and `backend/`. The frontend uses a component-driven layout: reusable UI primitives (`FormField`, `PrimaryButton`, `StepIndicator`), a shared `OnboardingLayout`, and route-level screens for sign-up, OTP verification (mock), and confirmation. Onboarding state is held in React context so the three screens share draft and created investor data without prop drilling.

The backend follows a thin route → validation → repository pattern. HTTP concerns live in `routes/`, Zod schemas in `validation/`, and SQL in `repositories/`. This keeps handlers testable and mirrors how a larger service would separate transport from domain logic.

TypeScript is strict on both sides with no `any`. Shared concepts (investor shape, API errors) are typed independently per layer; in production I would extract a shared package or OpenAPI-generated types.

## Trade-offs (timebox)

- **OTP is mock-only** — no email provider; verification accepts a fixed demo code. Real platform would integrate SES/SendGrid and store hashed OTP + expiry server-side.
- **No auth middleware** — assessment scope is onboarding only; production would add session/JWT after verification.
- **Single Postgres instance via Docker** — no AWS, KMS, or field-level encryption in this repo; schema comments document where encryption belongs.
- **Vite dev proxy** — `/api` proxies to the backend for local DX; production would use API Gateway or ALB + CloudFront.

## Scaling to a full platform

**Frontend:** Feature folders per domain (onboarding, portfolio, KYC embed), lazy-loaded routes, and a design-system package publishing Bootstrap Sass tokens and React components.

**Backend:** Service modules per bounded context (investors, assets, compliance), migration tool (Flyway/Liquibase), idempotent APIs, and structured logging with correlation IDs.

**Data:** Row-level security for multi-tenant white-label clients, read replicas for reporting, and audit tables for regulated changes.

**CSS:** Central `_variables.scss` and lint rules blocking raw hex in components — see `docs/CSS_GOVERNANCE.md`.

This structure demonstrates the patterns (separation, typed contracts, token-driven styling) without over-building infrastructure not required for the assessment.
