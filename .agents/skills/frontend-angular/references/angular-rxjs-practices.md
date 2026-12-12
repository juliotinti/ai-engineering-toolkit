# Optional Angular reference
Apply only to the actual framework version and testing stack.

# Angular / RxJs Practices
 
Consult this whenever writing, reviewing, or reasoning about code in this stack — not only when explicitly asked for "best practices."
 
## Angular fundamentals
 
- Follow the Angular style guide's naming and file organization conventions (feature folders, consistent suffixes) rather than ad hoc structure.
- Prefer standalone components/signals-based patterns for new code if the project's Angular version supports them; for older codebases, stay consistent with the existing NgModule structure rather than mixing paradigms mid-project.
- Keep components focused on presentation; push data-fetching and business logic into services.
- Use `OnPush` change detection by default for components that don't need default checking — it's a meaningful performance win and forces cleaner, more predictable data flow (inputs and observables, not mutated state).
## RxJs
 
- **Always manage subscriptions.** Every manual `.subscribe()` needs a corresponding teardown (`takeUntil` with a destroy subject, `takeUntilDestroyed()` in newer Angular, or the `async` pipe in templates, which handles it automatically). An unsubscribed subscription is a memory leak and a source of bugs from code running after a component is gone.
- **Prefer the `async` pipe in templates** over manually subscribing in the component class — it ties the subscription lifecycle to the template automatically.
- **Avoid nested subscriptions.** Chaining dependent async calls with `switchMap`/`mergeMap`/`concatMap` (pick based on whether new work should cancel, run in parallel, or queue) instead of subscribing inside a subscribe callback.
- **`distinctUntilChanged`** on streams that might emit the same value repeatedly, to avoid redundant downstream work (re-renders, re-fetches).
- **Error handling on every stream that can fail.** An uncaught error in an RxJs stream terminates it — use `catchError` to handle it explicitly rather than letting the whole stream die silently.
- **Cold vs hot observables**: be deliberate about `shareReplay`/`share` when multiple subscribers should get the same underlying execution (e.g. an HTTP call) rather than triggering it once per subscriber.
## Testing (Jasmine + Karma)
 
- Test components and services in isolation, mocking HTTP calls (`HttpClientTestingModule`) and dependencies.
- For RxJs-heavy code, use `fakeAsync`/`tick()` or marble testing to assert on timing and emission order, not just the final value — timing bugs are exactly what unmanaged RxJs code produces.
- Cover the unhappy path: what the component/service does when an observable errors, not just when it succeeds.
## Code review checklist additions for this stack
 
- Every `.subscribe()` has a clear teardown, or uses the `async` pipe instead.
- No nested/manual subscriptions where a flattening operator (`switchMap` etc.) would be clearer and safer.
- Change detection strategy (`OnPush` where applicable) is used and not fighting against mutated inputs.
- Streams that can error have explicit `catchError` handling, with sensible user-facing fallback.
- Template complexity: heavy logic pushed into the component/service rather than embedded in the template.
