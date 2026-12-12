---
name: frontend-angular
description: Angular, TypeScript, RxJS, UI architecture, accessibility and frontend
  testing.
disable-model-invocation: true
---

Follow the root engineering rules. Remain in the active role. This skill grants no new permissions. Do not invoke another role or edit automatically.

# Frontend engineering
- Inspect Angular/TypeScript/RxJS versions and existing patterns (standalone vs NgModule, signals vs observables). Prefer feature-based organization when useful; use typed contracts, composition and separation of presentation from data/business logic. Avoid gratuitous global state or new libraries.
- Keep server and UI state distinct. Manage subscriptions using async pipe, takeUntilDestroyed or appropriate teardown; avoid nested subscriptions and choose switchMap/concatMap/mergeMap/exhaustMap by cancellation/ordering semantics. Handle errors explicitly and avoid duplicate calls; understand sharing/cache lifetimes.
- Use OnPush and immutable updates when appropriate; consider trackBy/track, pagination or virtualization for large collections. Avoid unsafe innerHTML, bypassing sanitization, and client-side secrets. Authz remains server enforced.
- Cover keyboard access, semantic labels, focus, responsive layout, loading/empty/error states. Use existing design system and conventions. Test observable timing and cancellation, HTTP failures and user-visible behavior with the actual framework; prefer meaningful tests over shallow mocks.
- For React/Vue or another stack, use its idioms and current project tooling; do not force Angular-specific rules.

For additional Angular/RxJS guidance selectively consult references/angular-rxjs-practices.md; adapt to actual versions.
