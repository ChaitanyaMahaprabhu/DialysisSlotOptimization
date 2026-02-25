# Angular UI Production Folder Structure

This structure is designed for a **scalable, production-grade Angular application** with clear boundaries between platform concerns, reusable UI building blocks, and domain features.

## Top-level

- `src/app/core/` — singleton services, app-wide configuration, and cross-cutting concerns.
- `src/app/shared/` — reusable, stateless building blocks shared across features.
- `src/app/features/` — domain-driven feature modules containing end-to-end vertical slices.
- `src/app/shell/` — app chrome/layout composition (header, side nav, top nav, shell containers).
- `src/assets/` — static files and UI assets.
- `src/environments/` — environment-specific app configuration.
- `src/styles/` — global design system styles and SCSS architecture.

## Core (`src/app/core`)

Use `core` for **app-wide singletons** only:

- `auth/` — authentication adapters, session handling.
- `guards/` — route guards shared globally.
- `http/interceptors/` — HTTP interceptors (auth token, error handling, telemetry).
- `http/models/` — transport-level API response/request contracts.
- `layout/` — global layout services and shell orchestration.
- `services/` — singleton orchestration/services (feature-agnostic).
- `state/` — root-level state slices (if using NgRx).
- `tokens/` — injection tokens and provider contracts.

## Shared (`src/app/shared`)

Use `shared` for **reusable primitives**:

- `components/` — reusable presentation components.
- `directives/` — reusable directives.
- `pipes/` — formatting/transform pipes.
- `models/` — UI-level shared interfaces.
- `constants/` and `enums/` — shared static definitions.
- `types/` — TS utility and union types.
- `validators/` — reusable form validators.
- `utils/` — pure helpers.

## Features (`src/app/features`)

Each feature has the same internal structure for consistency and ownership:

- `pages/` — route-level containers / smart components.
- `components/` — feature-local reusable components.
- `services/` — feature data-access + orchestration services.
- `models/` — feature-specific domain types.
- `store/` — feature-level NgRx store (`actions`, `effects`, `reducers`, `selectors`).
- `facades/` — façade layer to isolate components from state implementation details.
- `routes/` — route declarations and lazy-loading setup.
- `resolvers/` and `guards/` — feature-level route concerns.
- `utils/` — feature-scoped helper functions.

Included feature folders:

- `dashboard`
- `appointments`
- `patients`
- `slots`
- `units`
- `scheduling`
- `reports`
- `settings`

## Shell (`src/app/shell`)

- `layouts/` — shell layouts (authenticated, public, admin).
- `components/` — shell-only components (header/footer containers).
- `navigation/` — nav menu configuration + builders.

## Assets and Styling

- `assets/i18n/` — translation JSON files.
- `assets/mocks/` — local mock payloads for UI development.
- `assets/scss/` — theme variables/mixins used by global style entry points.
- `styles/abstracts/` — design tokens, mixins, functions.
- `styles/base/` — resets and global base styles.
- `styles/components/` — global component overrides.
- `styles/layout/` — global layout utility classes.
- `styles/pages/` — page-level global styles (when unavoidable).
- `styles/themes/` — light/dark or tenant themes.
- `styles/vendors/` — third-party style overrides.

## Suggested conventions

1. Keep dependencies flowing `core -> shared -> features` (never reverse).
2. Keep feature code private to the feature unless it is truly generic; then move to `shared`.
3. Prefer lazy-loaded feature routes for scalability.
4. Keep state local to features and expose through facades.
5. Keep shared components dumb/presentational and feature pages smart/containerized.
